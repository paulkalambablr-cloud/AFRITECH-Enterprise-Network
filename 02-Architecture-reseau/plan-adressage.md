# AFRITECH – Plan d'adressage IPv4 et IPv6

## 1. Présentation

Ce document décrit le plan d'adressage IPv4 et IPv6 de l'infrastructure réseau multisite AFRITECH.

L'architecture comprend trois sites interconnectés :

- **Kinshasa** : site central.
- **Lubumbashi** : site distant.
- **Goma** : site distant.

Le plan d'adressage repose sur des plages distinctes par site et une segmentation logique utilisant des VLAN.

## 2. Plan d'adressage IPv4 par site

| Site | Réseau principal | Masque |
|---|---|---|
| Kinshasa | `10.10.0.0/16` | `255.255.0.0` |
| Lubumbashi | `10.20.0.0/16` | `255.255.0.0` |
| Goma | `10.30.0.0/16` | `255.255.0.0` |

Chaque site utilise une plage IPv4 distincte afin de faciliter le routage et l'administration du réseau.

## 3. Plan d'adressage IPv4 par VLAN

Les sous-réseaux suivants sont utilisés pour la segmentation des réseaux locaux.

| VLAN | Nom | Kinshasa | Lubumbashi | Goma |
|---|---|---|---|---|
| 10 | ADMIN | `10.10.10.0/24` | `10.20.10.0/24` | `10.30.10.0/24` |
| 30 | SERVERS | `10.10.30.0/24` | `10.20.30.0/24` | `10.30.30.0/24` |
| 60 | USERS | `10.10.60.0/24` | `10.20.60.0/24` | `10.30.60.0/24` |
| 90 | MANAGEMENT | `10.10.90.0/24` | `10.20.90.0/24` | `10.30.90.0/24` |
| 110 | PRINTERS | `10.10.110.0/24` | `10.20.110.0/24` | `10.30.110.0/24` |
| 120 | WIFI-GUEST | `10.10.120.0/24` | `10.20.120.0/24` | `10.30.120.0/24` |

**Remarque :** les sous-réseaux du tableau représentent le plan logique d'adressage. La présence d'un sous-réseau dans le plan ne signifie pas qu'un poste ou un équipement y a nécessairement été installé et testé.

## 4. Plan d'adressage IPv6 par site

| Site | Préfixe IPv6 |
|---|---|
| Kinshasa | `2001:DB8:10::/48` |
| Lubumbashi | `2001:DB8:20::/48` |
| Goma | `2001:DB8:30::/48` |

Ces préfixes permettent de distinguer les réseaux IPv6 de chaque site.

Les sous-réseaux IPv6 sont organisés par VLAN avec des préfixes `/64`.

## 5. Segmentation VLAN

| VLAN | Nom | Fonction |
|---|---|---|
| 10 | ADMIN | Postes administratifs |
| 30 | SERVERS | Serveurs et services centralisés |
| 60 | USERS | Postes utilisateurs |
| 90 | MANAGEMENT | Administration des équipements réseau |
| 110 | PRINTERS | Imprimantes réseau |
| 120 | WIFI-GUEST | Accès des visiteurs |

Cette segmentation permet de séparer les différents types de trafic et de faciliter l'application des politiques de sécurité.

## 6. Services réseau centralisés

Les principaux services réseau sont hébergés au site central de Kinshasa, dans le VLAN 30 – SERVERS.

| Service | Adresse IPv4 |
|---|---|
| DNS | `10.10.30.11` |
| DHCP | `10.10.30.13` |
| TFTP | `10.10.30.14` |

Ces services assurent respectivement la résolution de noms, l'attribution des paramètres réseau et la sauvegarde ou la restauration des configurations des équipements.

## 7. Plan d'adressage WAN IPv4

Les liaisons intersites utilisent des sous-réseaux IPv4 dédiés.

| Liaison | Réseau | Adresse côté Kinshasa | Adresse côté distant |
|---|---|---|---|
| Kinshasa – Lubumbashi | `10.255.0.0/30` | `10.255.0.1` | `10.255.0.2` |
| Kinshasa – Goma | `10.255.0.4/30` | `10.255.0.5` | `10.255.0.6` |

Le réseau externe simulé utilise :

| Élément | Adresse |
|---|---|
| Interface WAN de R-KINSHASA | `200.10.10.1/30` |
| Interface de R-ISP | `200.10.10.2/30` |
| Réseau externe simulé | `203.0.113.0/24` |
| Équipement externe de test | `203.0.113.1` |

**Important :** le réseau `203.0.113.0/24` représente un environnement externe simulé dans Packet Tracer. Il ne constitue pas une connexion Internet réelle.

## 8. Principes de conception

Le plan d'adressage repose sur les principes suivants :

- Utilisation de plages IPv4 distinctes pour chaque site.
- Attribution de préfixes IPv6 distincts par site.
- Utilisation de sous-réseaux dédiés aux différents VLAN.
- Segmentation logique des équipements et des utilisateurs.
- Centralisation des principaux services réseau à Kinshasa.
- Utilisation du routage dynamique pour assurer la communication intersites.
- Séparation des réseaux locaux et des liaisons WAN.

## 9. Validation technique

Le plan d'adressage sert de référence pour la configuration des équipements et la documentation des tests.

Les vérifications sont notamment réalisées à l'aide des commandes suivantes :

| Commande | Utilité |
|---|---|
| `show ip interface brief` | Vérifier les interfaces IPv4 |
| `show ipv6 interface brief` | Vérifier les interfaces IPv6 |
| `show ip route` | Examiner la table de routage IPv4 |
| `show ipv6 route` | Examiner la table de routage IPv6 |
| `show ip ospf neighbor` | Vérifier les voisinages OSPFv2 |
| `show ipv6 ospf neighbor` | Vérifier les voisinages OSPFv3 |

Les tests de connectivité IPv4 et IPv6 permettent de vérifier la communication entre les sites et les équipements concernés.

## 10. Conclusion

Ce plan d'adressage constitue une référence pour l'organisation logique de l'infrastructure AFRITECH.

Il facilite la configuration, le routage, la segmentation et l'administration d'un réseau d'entreprise multisite comprenant trois sites interconnectés.

**Projet :** AFRITECH – Infrastructure réseau d'entreprise multisite  
**Environnement :** Cisco Packet Tracer  
**Périmètre :** IPv4, IPv6, VLAN, routage intersites et services réseau.
