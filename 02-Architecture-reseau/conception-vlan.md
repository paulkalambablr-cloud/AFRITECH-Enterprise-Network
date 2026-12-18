# AFRITECH – Conception et segmentation VLAN

## 1. Objectif

La segmentation VLAN permet de diviser le réseau AFRITECH en plusieurs domaines logiques afin d'améliorer l'organisation, la sécurité et l'administration de l'infrastructure.

## 2. Plan des VLAN

| VLAN | Nom | Fonction |
|---|---|---|
| 10 | ADMIN | Postes du personnel administratif |
| 30 | SERVERS | Serveurs et services centralisés |
| 60 | USERS | Postes des utilisateurs |
| 90 | MANAGEMENT | Administration des équipements réseau |
| 110 | PRINTERS | Imprimantes réseau |
| 120 | WIFI-GUEST | Accès des visiteurs |

## 3. Rôle des VLAN

### VLAN 10 – ADMIN
Réservé aux postes et ressources du service administratif.

### VLAN 30 – SERVERS
Regroupe les serveurs hébergeant les services réseau centralisés.

### VLAN 60 – USERS
Accueille les postes de travail des utilisateurs de l'entreprise.

### VLAN 90 – MANAGEMENT
Dédié à l'administration des équipements réseau, notamment les commutateurs.

### VLAN 110 – PRINTERS
Regroupe les imprimantes réseau afin de séparer leur trafic de celui des postes utilisateurs.

### VLAN 120 – WIFI-GUEST
Fournit un accès réseau distinct aux visiteurs. Des règles ACL limitent les communications de ce VLAN avec les ressources internes.

## 4. Principes de configuration

- Création des VLAN sur les commutateurs.
- Affectation des ports utilisateurs en mode access.
- Configuration des liaisons intercommutateurs en mode trunk 802.1Q.
- Transport des VLAN nécessaires sur les liaisons trunk.
- Mise en œuvre du routage inter-VLAN.
- Application de règles de filtrage pour contrôler les communications.

## 5. Sécurité et isolation

La segmentation permet de séparer les différents types de trafic.

Le VLAN WIFI-GUEST fait l'objet de restrictions par ACL afin de limiter l'accès aux ressources internes de l'entreprise.

## 6. Vérifications techniques

Les commandes suivantes permettent de contrôler la configuration :

| Commande | Utilité |
|---|---|
| `show vlan brief` | Vérifier les VLAN créés |
| `show interfaces trunk` | Vérifier les liaisons trunk |
| `show interfaces status` | Contrôler l'état des ports |
| `show ip interface brief` | Vérifier les interfaces et leurs adresses |

## 7. Validation

La configuration des VLAN et des liaisons trunk est vérifiée dans les laboratoires Packet Tracer.

Les tests de communication et d'isolation permettent de contrôler le comportement de la segmentation réseau.
