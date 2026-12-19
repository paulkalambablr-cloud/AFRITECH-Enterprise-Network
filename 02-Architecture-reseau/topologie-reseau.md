# AFRITECH – Topologie du réseau d'entreprise multisite

## 1. Présentation générale

Le projet AFRITECH consiste à concevoir et à mettre en œuvre une infrastructure réseau d'entreprise multisite dans un environnement de simulation Cisco Packet Tracer.

L'architecture repose sur trois sites géographiques interconnectés :

- **Kinshasa** : siège central.
- **Lubumbashi** : site distant.
- **Goma** : site distant.

Le site de Kinshasa constitue le point central de l'infrastructure. Il héberge les principaux services réseau et assure l'interconnexion avec les deux sites distants.

## 2. Architecture géographique et adressage

| Site | Rôle | Réseau IPv4 principal | Préfixe IPv6 |
|---|---|---|---|
| Kinshasa | Siège central | `10.10.0.0/16` | `2001:DB8:10::/48` |
| Lubumbashi | Site distant | `10.20.0.0/16` | `2001:DB8:20::/48` |
| Goma | Site distant | `10.30.0.0/16` | `2001:DB8:30::/48` |

Chaque site dispose de plages d'adressage distinctes afin de faciliter la segmentation, le routage et l'administration.

## 3. Équipements réseau

L'environnement de simulation comprend les équipements suivants :

| Équipement | Fonction |
|---|---|
| R-KINSHASA | Routage du site central et interconnexion WAN |
| R-LUBUMBASHI | Routage du site distant de Lubumbashi |
| R-GOMA | Routage du site distant de Goma |
| R-ISP | Simulation du réseau externe |
| Commutateurs Cisco | Distribution et accès aux VLAN |
| Serveurs | Hébergement des services réseau |
| Postes clients | Tests de connectivité et de communication |

Les routeurs assurent le routage entre les réseaux locaux et les liaisons WAN.

Les commutateurs permettent la segmentation logique des équipements au moyen des VLAN.

## 4. Interconnexion WAN

Les trois sites sont interconnectés au moyen de liaisons série simulées dans Cisco Packet Tracer.

L'architecture utilise deux liaisons point à point :

| Liaison | Réseau IPv4 | Extrémité Kinshasa | Extrémité distante |
|---|---|---|---|
| Kinshasa – Lubumbashi | `10.255.0.0/30` | `10.255.0.1` | `10.255.0.2` |
| Kinshasa – Goma | `10.255.0.4/30` | `10.255.0.5` | `10.255.0.6` |

Le routeur R-KINSHASA assure l'interconnexion avec les deux sites distants.

Un routeur supplémentaire, R-ISP, représente un réseau externe simulé permettant de tester notamment le fonctionnement du NAT/PAT.

## 5. Architecture du site central – Kinshasa

Le site central comprend :

- Un routeur principal assurant le routage local et WAN.
- Des commutateurs assurant la distribution et l'accès aux différents VLAN.
- Des postes administratifs et utilisateurs.
- Un réseau dédié aux serveurs.
- Des réseaux dédiés à la gestion des équipements, aux imprimantes et aux invités.

Les principaux services centralisés sont hébergés dans le VLAN 30 – SERVERS :

| Service | Adresse IPv4 |
|---|---|
| DNS | `10.10.30.11` |
| DHCP | `10.10.30.13` |
| TFTP | `10.10.30.14` |

Le site central assure également la collecte des journaux Syslog et la référence temporelle NTP pour les équipements configurés.

## 6. Architecture des sites distants

### 6.1 Lubumbashi

Le site de Lubumbashi dispose de son propre routeur et de ses commutateurs.

Il utilise le réseau IPv4 `10.20.0.0/16` et le préfixe IPv6 `2001:DB8:20::/48`.

Il communique avec le site central à travers la liaison WAN dédiée.

### 6.2 Goma

Le site de Goma dispose également de ses équipements de routage et de commutation.

Il utilise le réseau IPv4 `10.30.0.0/16` et le préfixe IPv6 `2001:DB8:30::/48`.

Il accède aux ressources centralisées de Kinshasa à travers l'infrastructure WAN.

## 7. Segmentation logique du réseau

L'infrastructure utilise six VLAN pour séparer les catégories de trafic.

| VLAN | Nom | Fonction |
|---|---|---|
| 10 | ADMIN | Administration |
| 30 | SERVERS | Serveurs |
| 60 | USERS | Utilisateurs |
| 90 | MANAGEMENT | Gestion des équipements |
| 110 | PRINTERS | Imprimantes |
| 120 | WIFI-GUEST | Accès visiteurs |

Les liaisons entre commutateurs utilisent le trunk 802.1Q pour transporter les VLAN nécessaires.

Le routage inter-VLAN permet les communications entre les réseaux locaux selon les règles de filtrage appliquées.

## 8. Technologies et protocoles utilisés

| Technologie | Rôle dans le projet |
|---|---|
| IPv4 et IPv6 | Adressage des équipements |
| VLAN | Segmentation logique |
| 802.1Q | Transport des VLAN sur les trunks |
| Routage inter-VLAN | Communication entre réseaux locaux |
| OSPFv2 | Routage dynamique IPv4 |
| OSPFv3 | Routage dynamique IPv6 |
| DHCP et relais DHCP | Attribution des paramètres réseau |
| ACL IPv4 et IPv6 | Contrôle des communications |
| NAT/PAT | Traduction des adresses IPv4 |
| NTP | Synchronisation temporelle |
| Syslog | Centralisation des journaux |
| SNMPv2c | Configuration de la gestion et du suivi réseau |
| TFTP | Sauvegarde et restauration des configurations |

## 9. Validation de l'architecture

Les vérifications réalisées dans Cisco Packet Tracer couvrent notamment :

- L'établissement des voisinages OSPFv2 et OSPFv3.
- L'apprentissage des routes distantes IPv4 et IPv6.
- Les tests de connectivité entre certaines interfaces des trois sites.
- Le routage inter-VLAN.
- Les tests NAT/PAT depuis dix équipements clients.
- L'isolation du réseau WIFI-GUEST par ACL.
- La synchronisation NTP sur les sites distants.
- La réception des journaux Syslog des trois routeurs.
- La sauvegarde TFTP des configurations des trois routeurs.
- Un test de restauration de configuration sur R-KINSHASA.

Le réseau externe `203.0.113.0/24` est simulé dans Packet Tracer. Les tests réalisés ne constituent donc pas une validation d'accès à Internet réel.

Les résultats détaillés et les preuves visuelles sont disponibles dans :

- `06-Tests-validation/bilan-des-tests.md`
- `07-Captures/README.md`

## 10. Environnement de simulation

Le projet est réalisé dans Cisco Packet Tracer.

Cet environnement permet de concevoir la topologie, de configurer les équipements Cisco, de simuler les échanges réseau et de vérifier les mécanismes de routage, de segmentation et de sécurité.

## 11. Conclusion

L'infrastructure AFRITECH représente une architecture réseau d'entreprise multisite intégrant des mécanismes de segmentation, de routage dynamique, de sécurité et d'administration.

La conception met en pratique plusieurs technologies fondamentales des réseaux d'entreprise, dans un environnement de laboratoire documenté et vérifiable.

**Projet :** AFRITECH – Enterprise Network  
**Environnement :** Cisco Packet Tracer  
**Auteur :** Paul Kalamba  
**Périmètre :** Réseaux IPv4/IPv6, VLAN, routage, sécurité et services réseau.
