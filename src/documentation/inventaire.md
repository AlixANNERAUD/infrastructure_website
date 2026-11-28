# 🗂️ Inventaire

Cette page liste le matériel : serveurs, équipements réseau, périphériques et postes de travail. La répartition des services entre les serveurs est décrite dans la page [Architecture](architecture.md#hotes), les réseaux dans la page [Réseau](reseau.md).

## 🏷️ Nomenclature {#nomenclature}

Chaque appareil porte le nom d’une capitale européenne :

- **Sans rapport avec l’appareil :** le nom ne dit ni son rôle ni son emplacement réel ; c’est cette page qui fait le lien.
- **Un nom technique sans accent :** le nom s’écrit en français dans la documentation (Athènes) et, pour l’hôte, le DNS et NetBird, en minuscules, sans accent ni espace (`athenes`).
- **Jamais réutilisé :** le nom d’un appareil retiré n’est pas réattribué, pour qu’une ancienne clé SSH ou entrée DNS ne désigne jamais une autre machine.
- **Un nom par appareil :** serveurs, équipements réseau, périphériques et postes partagent la même liste, celle de cette page.

## 🖥️ Serveurs

### Bruxelles

Ce serveur, installé sur le site principal, héberge la majorité des services. TrueNAS Apps et Ansible sont utilisés pour le déploiement et la gestion. Il a été conçu dans une logique d’efficacité énergétique (~20 W au repos) et de fiabilité.

Home Assistant y fonctionne dans un conteneur Docker (<RepositoryReference path="services/maison" />, avec sa base de données et HA-Linky), joint par Traefik sur son réseau proxy et doté de sa propre adresse sur le réseau local (macvlan) pour découvrir les appareils. Sa base de données est réglée dans le paquet `packages/infrastructure.yaml` de sa configuration, écrit par le déploiement ; ses réglages HTTP (port 8080, sous-réseau de `proxy-maison` comme proxy de confiance) se font dans son interface, Paramètres → Système → Réseau. Les intégrations personnalisées s’installent par le Marketplace intégré à Home Assistant, qui remplace HACS depuis la version 2026.11 et supprime son ancien dossier ; seule l’intégration OpenID Connect, qui branche la connexion sur [Zitadel](authentification.md#services), est installée et mise à jour par le déploiement, à la version épinglée dans son playbook. La connexion propre à Home Assistant reste disponible en secours. Une première connexion par Zitadel crée un nouveau compte ; pour la rattacher à un compte existant, on renomme ce compte avec l’identifiant Zitadel de la personne (`prenom@anneraud.fr`), puis on déploie une fois avec `-e maison_oidc_link_users=true` le temps que chacun se connecte. Ce rattachement contourne la double authentification du compte : on redéploie ensuite sans l’option.

- Système d’exploitation : [TrueNAS Community Edition](https://www.truenas.com/truenas-community-edition/) (basé sur Debian)
- Carte mère : ASRock B550M-ITX/ac (format Mini-ITX, socket AM4)
- Processeur : AMD Ryzen 3 PRO 4350G avec Radeon Graphics (4 cœurs, 8 threads, fréquence maximale de 4,1 GHz)
- Refroidissement : AMD Wraith Spire (ventirad d’origine du processeur, suffisant pour le TDP de 65 W)
- Mémoire : 32 Go DDR4 ECC Samsung (1 × 32 Go, 2667 MT/s, un emplacement libre)
- Alimentation : Cooler Master MWE 600 White 230V (alimentation avec un excellent rendement à très faible charge pour un prix abordable)
- Boîtier : MSI Pro Shield M100P (petit format, peu coûteux, avec une bonne ventilation)
- Stockage :
  - Pool ZFS RAIDZ1 (Donnees - 4,53 To) :
    - WD_BLACK SN750 (SSD - 2 To - NVMe - Pool de données ZFS)
    - WD_BLACK SN770 (SSD - 2 To - NVMe - Pool de données ZFS)
    - WD_BLACK SN7100 (SSD - 2 To - NVMe - Pool de données ZFS)
    - Micron 5200 PRO (MTFDDAK1T9TDD - SSD - 1,9 To - SATA - Pool de données ZFS)
  - Western Digital WD Green (WDS120G2G0A-00JH30 - SSD - 120 Go - SATA - Système TrueNAS)

### Luxembourg

Ce serveur est hébergé sur Oracle Cloud Infrastructure (OCI) et sert aux services nécessitant une haute disponibilité et un accès externe.

- Système d’exploitation : Ubuntu 24.04 LTS
- Modèle : Instance Oracle Cloud
- Processeur : ARM Ampere A1 (4 cœurs)
- Mémoire : 24 Go
- Stockage : 200 Go

### Pristina

Serveur Debian de sauvegarde virtualisé sur l’ordinateur [Athènes](#athenes), dans le bâtiment annexe du site principal. Il reçoit une réplication des données de Bruxelles ; son emplacement dans un bâtiment distinct ne le protège pas d’un sinistre touchant tout le site.

## 🌐 Réseau

### Berlin

Routeur fibre du site principal (FTTH, 1 Gbit/s symétrique) ; sert le DHCP du site.

### Minsk

Routeur du site secondaire ; sert le DHCP du site.

### Budapest

Routeur Wi-Fi du bâtiment annexe, en pont : il relie au réseau local les équipements de l’annexe.

### Sofia

Switch (L2) qui relie le bâtiment annexe au routeur [Berlin](#berlin).

## 📷 Caméras {#cameras}

Des caméras de surveillance extérieures sont reliées au réseau local du site principal.

## 🖨️ Imprimantes

Les imprimantes sont partagées par [Impression](services.md#quotidien), recto sur Bruxelles (<RepositoryReference path="services/impression" />) : on imprime et numérise depuis le navigateur, et les ordinateurs et téléphones du réseau local la trouvent d’eux-mêmes (AirPrint, Mopria), sans pilote. CUPS, derrière recto, détient les pilotes ; les imprimantes s’ajoutent depuis la page Imprimantes de recto. La connexion passe par [Zitadel](authentification.md#services).

Les scanners ne se découvrent pas depuis le conteneur de recto : sane-airscan cherche les scanners eSCL avec un démon Avahi, que le conteneur n’a pas, et sa découverte WS-Discovery n’a pas trouvé le scanner WSD de Madrid. Ils sont donc listés par adresse dans `impression_scanners` (`vault/impression/vault.yml`, pour garder leurs adresses hors du dépôt public), et le déploiement les écrit dans le `airscan.conf` de recto :

```yaml
impression_scanners:
  - name: Madrid # le nom affiché sur la page Numériser
    address: http://<adresse>:80/WDP/SCAN
    protocol: WSD # ou eSCL
```

Pour un scanner eSCL, l’adresse est en général `http://<adresse>/eSCL` : `curl http://<adresse>/eSCL/ScannerCapabilities` renvoie alors du XML. Pour un scanner WSD, ce n’est pas l’adresse de l’appareil (`/WSD/DEVICE`), mais celle de son service de numérisation, que l’appareil donne dans sa description :

::: details Lire l’adresse du service de numérisation WSD

Sur Bruxelles, demander la description de l’appareil, puis garder le service de type `wscn:ScannerServiceType` :

```bash
curl -s -H 'Content-Type: application/soap+xml' --data-binary @- http://<adresse>:80/WSD/DEVICE <<'EOF' | grep -o '<wsdp:Hosted>.*</wsdp:Hosted>' | sed 's#</wsdp:Hosted>#&\n#g'
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope" xmlns:wsa="http://schemas.xmlsoap.org/ws/2004/08/addressing">
<soap:Header>
<wsa:To>urn:uuid:<identifiant de l’appareil></wsa:To>
<wsa:Action>http://schemas.xmlsoap.org/ws/2004/09/transfer/Get</wsa:Action>
<wsa:MessageID>urn:uuid:0f6a3c2e-5b1d-4c47-9a51-2f7e8d4b6a10</wsa:MessageID>
<wsa:ReplyTo><wsa:Address>http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous</wsa:Address></wsa:ReplyTo>
</soap:Header>
<soap:Body/>
</soap:Envelope>
EOF
```

L’adresse de l’appareil (`/WSD/DEVICE`) et son identifiant (`urn:uuid:…`) viennent de sa réponse WS-Discovery, une sonde `Probe` envoyée en UDP sur son port 3702.

:::

Avant de déployer, on vérifie un scanner depuis le dossier `Impression` de Bruxelles, dans un conteneur jetable de l’image de recto, avec un `airscan.conf` de test : `scanimage -d 'airscan:w0:<nom>' -A` doit lister ses options (résolution, mode, source). `scanimage -L` ne suffit pas : il liste les scanners du fichier sans les contacter. Après le déploiement, `docker compose exec recto scanimage -L` les liste.

### Madrid

Imprimante à jet d’encre pour les impressions occasionnelles.

### Kiev

Imprimante laser du bâtiment annexe, pour les impressions plus fréquentes.

## 💻 Ordinateurs

### Paris

Ordinateur de bureau du site secondaire, utilisé pour les tâches quotidiennes et le développement. Il reçoit aussi une copie des données de Bruxelles sur un pool ZFS en miroir (voir [sauvegardes](./sauvegardes.md)).

### Belgrade

Ordinateur portable.

### Londres

Ordinateur portable utilisé pour les déplacements, le développement et la bureautique.

### Athènes

Ordinateur fixe du bâtiment annexe ; il héberge la machine virtuelle [Pristina](#pristina).

### Rome

Ordinateur portable.

## ➕ Autres équipements

### 📺 Bucarest

Boîtier TV.

### 📺 Berne

Boîtier TV.

### 🌞 Bratislava

Module de collecte des données de production d’énergie solaire.
