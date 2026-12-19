# AFRITECH – Enterprise Network

## Infrastructure réseau d'entreprise multisite

AFRITECH est un projet pratique de conception, de configuration, de sécurisation et de validation d'une infrastructure réseau d'entreprise répartie sur trois sites : Kinshasa, Lubumbashi et Goma.

Ce projet est réalisé dans un environnement de simulation avec Cisco Packet Tracer. Il met en œuvre des technologies et des mécanismes fondamentaux des réseaux d'entreprise, dans le cadre de ma préparation pratique au CCNA.

---

## 1. Objectifs du projet

- Concevoir une architecture réseau multisite.
- Segmenter le réseau à l'aide des VLAN.
- Mettre en œuvre le routage inter-VLAN.
- Configurer le routage dynamique IPv4 et IPv6.
- Centraliser l'accès aux réseaux externes simulés avec NAT/PAT.
- Contrôler les communications à l'aide des ACL.
- Mettre en place des services d'administration réseau.
- Vérifier la connectivité et documenter les résultats.

## 2. Architecture de l'infrastructure

L'infrastructure comprend trois sites interconnectés :

| Site | Réseau principal |
|---|---|
| Kinshasa | 10.10.0.0/16 |
| Lubumbashi | 10.20.0.0/16 |
| Goma | 10.30.0.0/16 |

### Aperçu visuel de l'infrastructure

Les captures de la topologie logique et physique sont disponibles dans le dossier `07-Captures`.

![Topologie logique AFRITECH](07-Captures/AFRITECH-topologie-logique.png)

![Topologie physique AFRITECH](07-Captures/AFRITECH-topologie-physique.png)

## 3. Technologies et fonctionnalités mises en œuvre

### Architecture et segmentation
- Architecture réseau multisite.
- Création et configuration des VLAN.
- Segmentation des réseaux ADMIN, SERVERS, USERS, MANAGEMENT, PRINTERS et WIFI-GUEST.
- Configuration des ports Access et Trunk.
- Routage inter-VLAN.

### Routage IPv4 et IPv6
- Routage dynamique OSPFv2.
- Routage dynamique OSPFv3.
- Établissement et vérification des voisinages entre les routeurs.
- Apprentissage des réseaux distants.
- Vérification de la connectivité intersites.

### Sécurité réseau
- Configuration du NAT/PAT centralisé avec surcharge (overload) sur R-KINSHASA.
- Tests NAT/PAT réalisés depuis dix équipements répartis sur les trois sites : VLAN ADMIN, USERS et WIFI-GUEST des trois sites, ainsi que SERVERS à Kinshasa.
- Vérification des traductions dynamiques sur le routeur central.
- Configuration et validation des ACL du réseau WIFI-GUEST sur les trois sites.
- Vérification de l'isolation des ressources internes pour les clients invités.

### Services et administration réseau
- Configuration des services DHCP et relais DHCP.
- Mise en œuvre du service NTP.
- Centralisation des journaux Syslog.
- Configuration de SNMPv2c en lecture seule.
- Sauvegarde des configurations des routeurs sur un serveur TFTP.
- Vérification du chargement d'une configuration depuis le serveur TFTP.

## 4. Tests et validations

Plusieurs tests ont été effectués pour vérifier le fonctionnement de l'infrastructure :

- Voisinages OSPFv2 et OSPFv3.
- Présence des routes distantes IPv4 et IPv6.
- Connectivité vers des interfaces distantes des trois sites.
- Traductions NAT/PAT depuis dix équipements.
- Isolation du réseau WIFI-GUEST par les ACL.
- Synchronisation horaire des routeurs.
- Centralisation des journaux Syslog.
- Sauvegarde et chargement des configurations via TFTP.

Les tests NAT/PAT utilisent `203.0.113.1` comme destination externe simulée dans Packet Tracer. Ils ne représentent pas une connexion à Internet réel.

## 5. Documentation technique

| Dossier | Contenu |
|---|---|
| `01-Aperçu-du-projet` | Présentation et objectifs |
| `02-Architecture-reseau` | Topologie, plan d'adressage et VLAN |
| `03-Configurations` | Routage OSPF et routage inter-VLAN |
| `04-Services-reseau` | DNS, DHCP, administration et supervision |
| `05-Securite` | NAT/PAT et ACL |
| `06-Tests-validation` | Résultats des tests et validations |
| `07-Captures` | Captures d'écran et preuves techniques |

## 6. Améliorations à poursuivre

Certains travaux restent à approfondir :

- Compléter les tests de résolution DNS, notamment pour le réseau invité.
- Approfondir la validation du DHCPv6.
- Intégrer SNMP à une station de supervision.
- Effectuer un test complet de reprise après perte de configuration.
- Compléter les tests détaillés de routage sur les équipements terminaux.
- Étendre les validations et les preuves techniques.

## 7. Environnement de réalisation

- **Logiciel de simulation :** Cisco Packet Tracer 8.2
- **Équipements simulés :** routeurs Cisco 2911 et commutateurs Cisco 2960
- **Protocoles :** IPv4, IPv6, OSPFv2, OSPFv3
- **Services :** DHCP, NTP, Syslog, SNMPv2c et TFTP

## 8. Présentation de l'auteur

**Paul Kalamba**

Orientation professionnelle : Réseaux, systèmes et cybersécurité.

Ce projet constitue une réalisation pratique de mon parcours d'apprentissage et de préparation aux compétences CCNA. Il vise à démontrer ma capacité à concevoir, configurer, tester et documenter une infrastructure réseau multisite.

---

