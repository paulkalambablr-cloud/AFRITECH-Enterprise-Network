# AFRITECH – Topologie du réseau multisite

## 1. Présentation générale

L'infrastructure AFRITECH est conçue autour de trois sites géographiques interconnectés :

- Kinshasa : siège central.
- Lubumbashi : site distant.
- Goma : site distant.

Le site de Kinshasa centralise les principaux services réseau et assure l'interconnexion avec les deux sites distants.

## 2. Architecture géographique

| Site | Rôle | Réseau IPv4 |
|---|---|---|
| Kinshasa | Siège central | 10.10.0.0/16 |
| Lubumbashi | Site distant | 10.20.0.0/16 |
| Goma | Site distant | 10.30.0.0/16 |

## 3. Équipements réseau

L'environnement de simulation comprend notamment :

- Routeurs Cisco pour l'interconnexion des sites.
- Commutateurs Cisco pour la distribution et l'accès.
- Serveurs pour les services réseau centralisés.
- Postes clients pour les tests de communication.

## 4. Interconnexion des sites

Les trois sites sont interconnectés à travers des liaisons WAN série simulées dans Cisco Packet Tracer.

Le routage dynamique OSPFv2 et OSPFv3 permet l'échange des informations de routage IPv4 et IPv6 entre les équipements.

## 5. Architecture du site central

Le site de Kinshasa comprend :

- Un routeur central.
- Des commutateurs pour la distribution des VLAN.
- Des réseaux dédiés aux utilisateurs, à l'administration, aux serveurs, aux imprimantes et aux invités.
- Des serveurs centralisant les services DNS, DHCP et TFTP.

## 6. Architecture des sites distants

Les sites de Lubumbashi et de Goma disposent de leurs propres équipements de routage et de commutation.

Ils accèdent aux ressources centralisées de Kinshasa à travers l'infrastructure WAN.

## 7. Technologies utilisées

- VLAN et trunk 802.1Q.
- Routage inter-VLAN.
- OSPFv2 et OSPFv3.
- IPv4 et IPv6.
- DHCP et relais DHCP.
- ACL IPv4 et IPv6.
- NAT.
- NTP et Syslog.
- SNMPv2c.
- TFTP.

## 8. Environnement de simulation

La topologie est réalisée et testée dans Cisco Packet Tracer.

Les configurations, les résultats des tests et les captures d'écran seront ajoutés progressivement à ce dépôt.

## 9. Statut

Cette documentation décrit l'architecture générale du projet. Les détails des interfaces, des liaisons WAN et des équipements seront présentés dans les documents techniques correspondants.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
