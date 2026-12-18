# AFRITECH – Plan d'adressage IP

## 1. Présentation

Ce document décrit le plan d'adressage IPv4 et IPv6 de l'infrastructure réseau multisite AFRITECH.

L'architecture comprend trois sites :
- Kinshasa : site central
- Lubumbashi : site distant
- Goma : site distant

## 2. Plan d'adressage IPv4 par site

| Site | Réseau principal | Masque |
|---|---|---|
| Kinshasa | 10.10.0.0/16 | 255.255.0.0 |
| Lubumbashi | 10.20.0.0/16 | 255.255.0.0 |
| Goma | 10.30.0.0/16 | 255.255.0.0 |

## 3. Plan d'adressage IPv6 par site

| Site | Préfixe IPv6 |
|---|---|
| Kinshasa | 2001:DB8:10::/48 |
| Lubumbashi | 2001:DB8:20::/48 |
| Goma | 2001:DB8:30::/48 |

## 4. Segmentation VLAN

| VLAN | Nom | Fonction |
|---|---|---|
| 10 | ADMIN | Administration |
| 30 | SERVERS | Serveurs |
| 60 | USERS | Utilisateurs |
| 90 | MANAGEMENT | Gestion des équipements |
| 110 | PRINTERS | Imprimantes |
| 120 | WIFI-GUEST | Accès Wi-Fi invités |

## 5. Services réseau centralisés

Les principaux services réseau sont hébergés au site central de Kinshasa.

| Service | Adresse IPv4 |
|---|---|
| DNS | 10.10.30.11 |
| DHCP | 10.10.30.13 |
| TFTP | 10.10.30.14 |

## 6. Principes de conception

- Utilisation de plages IPv4 distinctes pour chaque site.
- Attribution de préfixes IPv6 distincts par site.
- Segmentation logique à l'aide des VLAN.
- Centralisation des services réseau à Kinshasa.
- Utilisation du routage pour assurer la communication intersites.

## 7. Validation

Le plan d'adressage sert de référence pour la configuration des équipements et la documentation des tests de connectivité IPv4 et IPv6.

Les détails des sous-réseaux, passerelles et interfaces seront documentés dans les sections techniques correspondantes.
