# 🛡️ Sauvegardes et continuité

Cette page décrit où sont copiées les données, à quelle fréquence, comment leur intégrité est vérifiée et comment les restaurer.

## ⏱️ Rétention et historique {#retention}

| Cible                           | Fréquence   | Rétention                    | Méthode            |
| ------------------------------- | ----------- | ---------------------------- | ------------------ |
| Bruxelles - `Donnees`           | Quotidienne | 15 jours                     | Snapshots ZFS      |
| Luxembourg - boutique           | Quotidienne | Tout l’historique            | Instantanés restic |
| Luxembourg - autres services    | -           | Aucune sauvegarde            | -                  |
| Hetzner storage box - `Donnees` | Quotidienne | 10 jours                     | Snapshots          |
| Pristina - `Donnees`            | Quotidienne | 15 jours                     | Snapshots ZFS      |
| Paris - `Donnees`               | Quotidienne | 15 jours                     | Snapshots ZFS      |
| Google Drive (jeux choisis)     | Quotidienne | 7 jours, 4 semaines, 12 mois | Instantanés restic |

## 🧬 Redondance du stockage {#redondance}

| Cible                 | Configuration matérielle      | Méthode / Technologie             |
| --------------------- | ----------------------------- | --------------------------------- |
| Bruxelles - `Donnees` | RAIDZ1 (4×2 To NVMe)          | ZFS                               |
| Luxembourg            | Redondance Cloud (OCI)        | OCI Block Storage                 |
| Paris - `Donnees`     | Mirror (2×2 To)               | ZFS                               |
| Pristina - `Donnees`  | Stripe (capacité à confirmer) | ZFS _(sans tolérance aux pannes)_ |
| Hetzner Storage Box   | Redondance Hetzner            | RAID géré par l’hébergeur         |

> ⚠️ **Note de sécurité :** La cible `Pristina` est configurée en _Stripe_ (RAID 0). Elle ne présente aucune tolérance à la panne matérielle d’un disque.

## 🌍 Répartition géographique {#repartition}

| Copie / serveur     | Emplacement                       | Séparation et limites                                                                 |
| ------------------- | --------------------------------- | ------------------------------------------------------------------------------------- |
| Bruxelles           | Site principal                    | Site principal                                                                        |
| Pristina            | Bâtiment annexe du site principal | Bâtiment distinct, mais même site : exposé aux mêmes risques locaux que Bruxelles     |
| Paris               | Site secondaire                   | Site distinct, mais proche du site principal : pas de séparation régionale à lui seul |
| Hetzner Storage Box | Centre de données de l’hébergeur  | Copie distante chez un hébergeur, dans une autre région et un autre pays              |
| Google Drive        | Centres de données de Google      | Copie distante chiffrée, hors des sites et chez un autre fournisseur que Hetzner      |

Les copies sont donc réparties entre le site principal, le site secondaire et un hébergeur distant. Un incident limité au bâtiment principal ou à l’annexe ne devrait pas toucher les autres copies, et une copie distante existe hors du pays. Les deux sites restent toutefois proches ; la Storage Box Hetzner est la principale protection documentée contre un sinistre régional.

Cette répartition améliore la reprise après sinistre, mais ne garantit pas la haute disponibilité des services. La récupération dépend de la fraîcheur des copies et de leur possibilité de restauration ; des tests de restauration restent nécessaires.

## 🔄 Réplication et flux {#replication}

| Source                   | Cible                 | Méthode / Protocole                     |
| ------------------------ | --------------------- | --------------------------------------- |
| Bruxelles - `Donnees`    | Paris - `Donnees`     | ZFS send/receive (incrémental) via SSH  |
| Bruxelles - `Donnees`    | Pristina - `Donnees`  | ZFS send/receive (incrémental) via SSH  |
| Bruxelles - `Donnees`    | Hetzner storage box   | rclone (chiffrement côté client)        |
| Luxembourg - boutique    | Bruxelles - `Donnees` | restic, en ajout seul, par le VPN       |
| Bruxelles - jeux choisis | Google Drive          | restic par rclone (chiffré, dédupliqué) |
| Clients (Nextcloud)      | Bruxelles - `Donnees` | WebDAV                                  |

## ☁️ Copie chiffrée vers Google Drive {#google-drive}

Chaque nuit, Bruxelles envoie une copie chiffrée des jeux de données choisis vers Google Drive, avec [restic](https://restic.net/) (<RepositoryReference path="services/sauvegarde" />). La synchronisation intégrée de TrueNAS envoie les fichiers un par un, alors que Google Drive n’accepte que quelques nouveaux fichiers par seconde ; restic les regroupe en paquets de 64 Mio, déduplique, compresse et n’envoie que ce qui a changé. Tout est chiffré avant de quitter Bruxelles : Google ne voit que des paquets illisibles.

- **Ce qui est copié :** les jeux de données de <RepositoryReference path="inventory/host_vars/bruxelles/sauvegarde.yml" /> (motifs, enfants compris) : applications, applications chiffrées, sauvegardes, utilisateurs, musique, vidéos personnelles, réglages et volumes des applications TrueNAS, et les sauvegardes de configuration de TrueNAS. La médiathèque (que Radarr et Sonarr retéléchargent), les images Docker et les enregistrements des caméras n’en font pas partie.
- **Déroulement :** à 1 h 30, une tâche cron de TrueNAS (créée par le playbook, **System → Advanced → Cron Jobs**) lance `sauvegarde.sh` dans le dossier du service. Il prend un instantané ZFS atomique de tous les jeux, le monte en lecture seule sous `/run/sauvegarde` (les mêmes chemins chaque nuit) et lance restic dessus depuis la stack, puis supprime l’instantané. Rien n’est installé sur TrueNAS : restic et rclone tournent dans des conteneurs.
- **Envoi :** restic écrit son dépôt par rclone (`rclone serve restic`), dans `Sauvegardes/Bruxelles` du Drive, avec le droit `drive.file` : le jeton ne voit que les fichiers qu’il a créés. Le débit est limité à 8 Mio/s, Google refusant plus de 750 Go envoyés par jour : le premier envoi (environ 1,2 To) prend deux jours, et les nuits suivantes le laissent finir.
- **Historique et vérification :** le dimanche, restic oublie les vieux instantanés (7 quotidiens, 4 hebdomadaires, 12 mensuels) et relit 2 % du dépôt.
- **Supervision :** chaque passage écrit son résultat pour `node_exporter` (son collecteur _textfile_, dans <RepositoryReference path="services/metriques" />), et chaque dimanche la taille du dépôt sur le Drive et son nombre d’instantanés. Le tableau de bord **Backups** de Vigie les affiche avec le débit d’envoi ; Vigie alerte quand un passage échoue et quand la dernière réussite date de plus de 36 heures (voir [Supervision](supervision.md#alertes)). Les journaux sont dans `logs/` du dossier du service.

### Mise en place {#google-drive-mise-en-place}

Une fois :

1. **Console Google Cloud**, avec le compte du Drive : créer un projet, activer **Google Drive API** (**API et services → Bibliothèque**), configurer l’écran de consentement (**Google Auth Platform**, audience **Externe**) et le **publier** (**Audience → Publier l’application**, statut **En production** : tant qu’il est **En test**, Google révoque le jeton au bout de 7 jours), puis créer un **ID client OAuth** de type **Application de bureau**. Le droit `drive.file` n’étant pas sensible, Google ne demande pas de validation.
2. **Jeton**, sur un poste avec un navigateur : `mise exec rclone@1.75.2 -- rclone config create sauvegarde drive client_id <id> client_secret <secret> scope drive.file`, se connecter (l’avertissement « Google n’a pas validé cette application » est attendu : **Paramètres avancés → Accéder à…**), puis copier le JSON de la ligne `token` de `rclone config show sauvegarde`.
3. **Coffre** : `mise vault:create vault/sauvegarde/vault.yml` avec `sauvegarde_drive_client_id`, `sauvegarde_drive_client_secret`, `sauvegarde_drive_token` (le JSON, sur une ligne) et `sauvegarde_restic_password` (`openssl rand -hex 32`). **Garder une copie du mot de passe de restic hors de Bruxelles**, sur papier aussi : sans lui, la sauvegarde est illisible.
4. **Déploiement**, dans l’ordre : `mise deploy services/metriques/deploy.yml` (collecteur _textfile_), `mise deploy services/sauvegarde/deploy.yml` (crée le dépôt restic au premier passage, puis la tâche cron) et `mise deploy services/vigie/deploy.yml` (alertes).

### Exploitation {#google-drive-exploitation}

Sur Bruxelles, pour lancer un passage sans attendre la nuit (ou **Run Now** sur la tâche cron), puis le suivre :

```bash
sudo bash /mnt/Donnees/Applications_chiffrees/Sauvegarde/sauvegarde.sh &
sudo tail -f /mnt/Donnees/Applications_chiffrees/Sauvegarde/logs/*.log
```

Pour lister ou restaurer, depuis le dossier du service (restic y lit son mot de passe et son dépôt) :

```bash
cd /mnt/Donnees/Applications_chiffrees/Sauvegarde
sudo docker compose run --rm restic snapshots
sudo docker compose run --rm restic ls latest /source/Applications_chiffrees/Vaultwarden
sudo docker compose run --rm --cap-add CHOWN --cap-add FOWNER -v /mnt/Donnees/Temporaire:/restore \
  restic restore latest --include /source/Applications_chiffrees/Vaultwarden --target /restore
```

Dans le dépôt, les chemins sont `/source/<jeu de données sans Donnees/>`. Sans Bruxelles, restic et rclone lisent le même dépôt depuis n’importe quel poste, avec le même client OAuth, le même jeton et le même mot de passe (`restic -r rclone:sauvegarde:Sauvegardes/Bruxelles`).

## 🚂 Boutique de Luxembourg vers Bruxelles {#boutique}

Luxembourg ne sauvegarde que la boutique Mini Train Store (<RepositoryReference path="services/boutique" />). Chaque nuit, il envoie sa base et ses fichiers à Bruxelles, dans un dépôt [restic](https://restic.net/) que Luxembourg peut compléter mais jamais effacer (<RepositoryReference path="services/depot_sauvegardes" />). Un attaquant qui prendrait la main sur Luxembourg, joignable depuis Internet, ne pourrait donc pas détruire les sauvegardes.

- **Ce qui est copié :** la base PostgreSQL de la boutique, exportée en SQL par `pg_dump`, et ses fichiers : photos (`Assets`), originaux des photos (`Assets_originals`), factures (`Invoices`) et étiquettes d’expédition (`Labels`). Le reste de `/opt/boutique` se recrée par un déploiement.
- **Déroulement :** à 22 h 30 UTC, un minuteur systemd de Luxembourg (`boutique-sauvegarde.timer`) lance `sauvegarde.sh` dans le dossier de la boutique. Il exporte la base dans `Sauvegarde/Base`, puis lance le conteneur `restic` de la pile, qui lit l’export et les fichiers en lecture seule. Un export raté ne remplace jamais le précédent. L’heure laisse la copie finir avant l’instantané de Bruxelles vers Google Drive (1 h 30, heure de Paris), en hiver comme en été.
- **Envoi :** restic chiffre les données sur Luxembourg avec son propre mot de passe, puis les envoie à `https://sauvegardes.bruxelles.anneraud.fr/luxembourg/boutique/`, par le VPN. Sur Bruxelles, rclone (`rclone serve restic --append-only --private-repos`) refuse toute suppression, sauf les verrous d’une exécution interrompue, et ne montre à Luxembourg que les dépôts sous `/luxembourg/`. La route n’accepte que le réseau local et le VPN.
- **Copies suivantes :** le dépôt est dans `Applications_chiffrees/Depot_sauvegardes` sur Bruxelles, un jeu de données enfant d’`Applications_chiffrees` avec son propre quota. La copie chiffrée vers Google Drive prend les enfants avec leur parent. Les instantanés ZFS et les réplications vers Paris et Pristina le prennent si leurs tâches TrueNAS sont récursives.
- **Taille :** Luxembourg ne peut rien effacer, mais peut remplir le dépôt. Le quota du jeu de données est la seule limite : sans lui, un client compromis pourrait remplir le pool.
- **Historique :** Luxembourg ne peut pas oublier d’anciens instantanés, donc le dépôt garde tout l’historique. Les exports SQL se dédupliquent d’une nuit à l’autre ; le dépôt ne grossit que des nouvelles données. Le tri des anciens instantanés, s’il devient utile, se fait à la main depuis Bruxelles (voir ci-dessous).
- **Vérification et supervision :** le dimanche, restic relit 5 % du dépôt. Chaque passage écrit son résultat pour `node_exporter`, avec l’étiquette `sauvegarde="boutique"`. Les alertes de Vigie « Backup failed » et « Backup stale » (plus de 36 heures) s’appliquent à cette sauvegarde comme à celle de Google Drive (voir [Supervision](supervision.md#alertes)). Les journaux sont dans `Sauvegarde/logs/` du dossier de la boutique.

### Mise en place {#boutique-mise-en-place}

Une fois :

1. **Coffres :** `depot_sauvegardes_password` dans `vault/depot_sauvegardes/vault.yml` (`openssl rand -hex 32`, lettres et chiffres seulement), lu par les deux playbooks, et `boutique_restic_password` dans `vault/boutique/vault.yml` (`openssl rand -base64 32`). **Garder une copie de `boutique_restic_password` hors de Luxembourg et de Bruxelles** : sans lui, le dépôt est illisible.
2. **Jeu de données avec quota**, à la main, avant le premier déploiement (le dépôt Infrastructure ne gère aucun jeu de données) : dans TrueNAS, **Datasets**, choisir `Donnees/Applications_chiffrees`, **Add Dataset**, nom `Depot_sauvegardes`, préréglage **Generic**, chiffrement hérité, et un quota pour ce jeu de données (par exemple 50 Gio, à ajuster à la taille de la boutique). Vérifier que les tâches d’instantanés et de réplication d’`Applications_chiffrees` sont récursives.
3. **Déploiement**, dans l’ordre : `mise deploy services/depot_sauvegardes/deploy.yml` (Bruxelles), `mise deploy services/boutique/deploy.yml` (Luxembourg, crée le minuteur), `mise deploy services/vigie/deploy.yml` (alertes) et `mise deploy services/deploiement/configuration.yml` (ajoute le nouveau playbook à [Semaphore](deploiement.md#semaphore)). Le premier passage crée le dépôt.

### Exploitation {#boutique-exploitation}

Sur Luxembourg, pour lancer un passage sans attendre la nuit, puis le suivre :

```bash
sudo systemctl start boutique-sauvegarde.service
sudo sh -c 'tail -n 20 /opt/boutique/Sauvegarde/logs/*.log'
```

Pour lister ou restaurer depuis Luxembourg (le conteneur `restic` lit son dépôt et ses mots de passe dans le `.env` de la pile) :

```bash
sudo docker compose -f /opt/boutique/compose.yml run --rm restic snapshots
sudo docker compose -f /opt/boutique/compose.yml run --rm -v /opt/boutique/Restauration:/restore \
  restic restore latest --include /source/Base --target /restore
```

Dans le dépôt, les chemins sont `/source/Base/boutique.sql`, `/source/Assets`, `/source/Assets_originals`, `/source/Invoices` et `/source/Labels`.

#### Restaurer la base {#boutique-restaurer-base}

La commande ci-dessus place l’export dans `/opt/boutique/Restauration/source/Base/boutique.sql`. Elle remplace ensuite toute la base par cet export :

```bash
sudo docker compose -f /opt/boutique/compose.yml stop server worker storefront
sudo docker compose -f /opt/boutique/compose.yml exec -T postgres dropdb -U boutique --if-exists --force boutique
sudo docker compose -f /opt/boutique/compose.yml exec -T postgres createdb -U boutique boutique
# Le fichier n’est lisible que par root : la redirection doit se faire sous sudo
sudo sh -c 'docker compose -f /opt/boutique/compose.yml exec -T postgres psql -v ON_ERROR_STOP=1 -q -U boutique -d boutique < /opt/boutique/Restauration/source/Base/boutique.sql'
sudo docker compose -f /opt/boutique/compose.yml up -d
```

#### Restaurer les fichiers {#boutique-restaurer-fichiers}

Les fichiers appartiennent à l’utilisateur `1000`, et le conteneur `restic` n’a aucune capacité pour changer un propriétaire : sans `CHOWN` et `FOWNER`, la restauration échoue avec `lchown: operation not permitted`. Les commandes de cette section n’ont pas été testées sur l’hôte.

Pour extraire les fichiers dans `/opt/boutique/Restauration`, un dossier vide :

```bash
sudo docker compose -f /opt/boutique/compose.yml run --rm --cap-add CHOWN --cap-add FOWNER \
  -v /opt/boutique/Restauration:/restore \
  restic restore latest --include /source/Assets --include /source/Assets_originals \
  --include /source/Invoices --include /source/Labels --target /restore
```

Pour restaurer par-dessus un dossier existant, par exemple `Assets`, ajouter `DAC_OVERRIDE`, qui permet d’écrire dans les dossiers de l’utilisateur `1000`. Les fichiers présents dans le dossier mais absents de la sauvegarde restent en place :

```bash
sudo docker compose -f /opt/boutique/compose.yml stop server worker storefront
sudo docker compose -f /opt/boutique/compose.yml run --rm --cap-add CHOWN --cap-add FOWNER --cap-add DAC_OVERRIDE \
  -v /opt/boutique/Assets:/restore \
  restic restore latest:/source/Assets --target /restore
sudo docker compose -f /opt/boutique/compose.yml up -d
```

Après la restauration, supprimer la copie de travail : `sudo rm -r /opt/boutique/Restauration`.

#### Depuis Bruxelles {#boutique-bruxelles}

Sans Luxembourg, restic lit le même dépôt directement sur Bruxelles, avec `boutique_restic_password`. C’est aussi depuis Bruxelles que l’on trie l’historique (`forget --prune`), avec le dépôt monté en écriture.

::: warning Toujours sous l’utilisateur de rclone
Ajouter `--user 65534:65534` à `docker run` et `--no-cache` à restic, pour toute commande. Lancé en root, restic écrit des fichiers `root:root` en mode `440`, que rclone ne peut pas lire : le `restic check` suivant de Luxembourg signale alors un index endommagé. Pour réparer : `sudo chown -R 65534:65534 /mnt/Donnees/Applications_chiffrees/Depot_sauvegardes/Depots`.
:::

```bash
DEPOT=/mnt/Donnees/Applications_chiffrees/Depot_sauvegardes/Depots/luxembourg/boutique
sudo docker run --rm -it --user 65534:65534 -v "$DEPOT:/depot" restic/restic:0.20.0 -r /depot --no-cache snapshots
```

Avant tout tri, lire la liste des instantanés. Un Luxembourg compromis ne peut rien effacer, mais peut ajouter des instantanés, datés comme il veut, y compris dans le futur. Une règle qui compte les instantanés (`--keep-last`, `--keep-daily`…) garderait alors les faux et supprimerait les vrais. Utiliser seulement les règles de durée `--keep-within*`, qui ignorent les instantanés datés dans le futur. Leur durée se compte à partir de l’instantané le plus récent : des instantanés suspects se traitent avant le tri. Par exemple :

```bash
sudo docker run --rm -it --user 65534:65534 -v "$DEPOT:/depot" restic/restic:0.20.0 -r /depot --no-cache \
  forget --keep-within-daily 30d --keep-within-weekly 3m --keep-within-monthly 2y --prune
```

## ♻️ Reprise et restauration {#restauration}

Les réplications de Bruxelles vers Paris et Pristina sont déclenchées par des tâches de réplication TrueNAS. Un minuteur systemd les déclenche sur les deux hôtes toutes les 12 heures. Cette automatisation déclenche la réplication ; elle ne remplace pas une procédure de restauration testée.

<RepositoryReference path="hosts/replication.yml" /> donne à chaque client du groupe `replication` un compte `replication` et sa clé, et installe sur Bruxelles une commande forcée qui ne lance que la tâche de réplication de ce client : la clé d’API de TrueNAS ne quitte jamais Bruxelles. Mise en place, une fois :

1. `mise deploy hosts/replication.yml` : tant que l’utilisateur `replication` n’existe pas dans TrueNAS, le playbook explique comment le créer.
2. Coller les lignes `command="…",restrict ssh-ed25519 …` qu’il affiche dans les clés autorisées de cet utilisateur ; il ne les affiche que tant qu’elles manquent.

En cas de perte de données ou d’un serveur :

1. Identifier le jeu de données et la date de restauration souhaitée, puis vérifier sur la destination que le snapshot correspondant est présent et exploitable.
2. Ne pas restaurer par-dessus les données d’origine avant d’avoir évalué l’incident. Si possible, restaurer vers un nouvel emplacement afin de vérifier le contenu sans écraser la source.
3. Utiliser les snapshots/réplications ZFS disponibles sur la destination de sauvegarde. La commande et les options exactes dépendent du jeu de données et ne sont pas définies dans ce dépôt ; vérifier la configuration TrueNAS avant toute restauration.
4. Contrôler les données restaurées et le fonctionnement du service avant de remettre la copie en production.
5. Après l’incident, noter la date du dernier snapshot restaurable, les données récupérées et les éventuelles pertes.

Les restaurations doivent être testées périodiquement. Ce dépôt ne consigne actuellement ni résultats de tests de restauration ni procédure détaillée propre à chaque service.

## 🔍 Intégrité et vérification {#integrite}

| Cible                 | Fréquence de test     | Méthode de vérification                      |
| --------------------- | --------------------- | -------------------------------------------- |
| Bruxelles - `Donnees` | Toutes les 2 semaines | Scrub ZFS et sommes de contrôle à la lecture |
| Paris - `Donnees`     | Toutes les 2 semaines | Scrub ZFS et sommes de contrôle à la lecture |
| Pristina - `Donnees`  | Toutes les 2 semaines | Scrub ZFS et sommes de contrôle à la lecture |
| Luxembourg            | Automatique           | Géré par l’infrastructure OCI                |
| Hetzner storage box   | Automatique           | Géré par l’infrastructure Hetzner            |
| Google Drive          | Chaque semaine        | `restic check` : relecture de 2 % du dépôt   |
| Dépôt de la boutique  | Chaque semaine        | `restic check` : relecture de 5 % du dépôt   |

---

## 📝 Résumé des garanties

- **Copies de données** : réplication entre Bruxelles, Paris et Pristina, avec une copie supplémentaire sur la Storage Box Hetzner.
- **Résilience géographique** : copies réparties entre le site principal, le site secondaire et un hébergeur distant dans un autre pays ; les deux sites restent proches.
- **Redondance du stockage** : RAIDZ1 sur Bruxelles, stockage redondé de l’hébergeur pour Luxembourg et la Storage Box.
- **Intégrité des données** : sommes de contrôle vérifiées à chaque lecture, et vérification complète du stockage automatisée au moins **toutes les 2 semaines**.
