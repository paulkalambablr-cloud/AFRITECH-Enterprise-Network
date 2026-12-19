# AFRITECH – Infrastructure réseau d'entreprise multisite

## 1. Présentation du projet

AFRITECH est un projet pratique de conception, de configuration et de validation d'une infrastructure réseau d'entreprise reliant trois sites géographiques :

- Kinshasa – site central
- Lubumbashi – site distant
- Goma – site distant

L'objectif est de mettre en œuvre une architecture réseau structurée, évolutive et sécurisée, intégrant les principaux mécanismes étudiés dans le cadre de la préparation pratique au CCNA.

## 2. Architecture technique

Le projet comprend notamment :

- Routage inter-VLAN (Router-on-a-Stick).
- Routage dynamique OSPFv2 et OSPFv3.
- Segmentation du réseau avec les VLAN.
- Adressage IPv4 et IPv6.
- Relais DHCP IPv4.
- NAT.
- Listes de contrôle d'accès (ACL).
- Services DNS et DHCP centralisés.
- Synchronisation horaire NTP.
- Centralisation des journaux Syslog.
- Configuration SNMPv2c.
- Sauvegarde des configurations via TFTP.

## 3. Segmentation réseau

| VLAN | Fonction |
|---|---|
| 10 | ADMIN |
| 30 | SERVERS |
| 60 | USERS |
| 90 | MANAGEMENT |
| 110 | PRINTERS |
| 120 | WIFI-GUEST |

## 4. Services et sécurité

Les services réseau sont centralisés au site de Kinshasa. Des mécanismes de contrôle d'accès sont configurés pour limiter les communications du réseau invité.

Les configurations et les tests sont documentés progressivement afin de distinguer les fonctionnalités configurées de celles effectivement validées.

- Configuration et validation du NAT/PAT centralisé (overload) sur R-KINSHASA, avec tests depuis un poste ADMIN de chacun des trois sites et vérification des traductions dynamiques.

## 5. Environnement de travail

- Cisco Packet Tracer
- Équipements Cisco simulés
- Architecture IPv4/IPv6
- Laboratoires pratiques de configuration et de dépannage

## 6. Objectifs pédagogiques et professionnels

- Développer des compétences pratiques en réseaux informatiques.
- Approfondir le routage, la commutation et les services réseau.
- Appliquer les mécanismes de sécurité réseau.
- Documenter une infrastructure informatique d'entreprise.
- Constituer un portfolio technique professionnel.

## 7. Statut du projet

Projet pratique en cours de documentation et de valorisation technique.

---

**Auteur :** Paul Kalamba  
**Projet :** AFRITECH – Enterprise Network

## Documentation technique

La documentation du projet est organisée par domaine :

| Dossier | Contenu |
|---|---|
| `01-Aperçu-du-projet/` | Description et objectifs du projet |
| `02-Architecture-reseau/` | Topologie, plan d'adressage et VLAN |
| `03-Configurations/` | Routage OSPF et routage inter-VLAN |
| `04-Services-reseau/` | DNS, DHCP, administration et supervision |
| `05-Securite/` | NAT et listes de contrôle d'accès (ACL) |
| `06-Tests-validation/` | Bilan des tests et validations |

Consultez ces dossiers pour découvrir les choix techniques, les configurations et les résultats des tests.

## Aperçu visuel de l'infrastructure

### Topologie logique

Vue d'ensemble de l'architecture réseau multisite AFRITECH : Kinshasa, Lubumbashi et Goma.

![Topologie logique AFRITECH](07-Captures/AFRITECH-topologie-logique.png)

### Architecture physique

Organisation physique des équipements dans Packet Tracer : rack, serveurs, routeurs, commutateurs et câblage.

![Topologie physique AFRITECH](07-Captures/AFRITECH-topologie-physique.png)
