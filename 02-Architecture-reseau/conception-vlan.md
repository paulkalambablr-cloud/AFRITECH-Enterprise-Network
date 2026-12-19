# AFRITECH – Conception et segmentation VLAN

## 1. Objectif

La segmentation VLAN permet de diviser l'infrastructure réseau AFRITECH en plusieurs domaines logiques indépendants.

Elle contribue à :

- Améliorer l'organisation du réseau.
- Séparer les catégories d'équipements et d'utilisateurs.
- Faciliter l'administration de l'infrastructure.
- Réduire les domaines de broadcast.
- Renforcer la sécurité grâce aux politiques de filtrage.

L'architecture applique cette segmentation aux trois sites : Kinshasa, Lubumbashi et Goma.

## 2. Plan des VLAN

Les mêmes identifiants VLAN sont utilisés sur les trois sites afin de conserver une organisation réseau cohérente.

| VLAN | Nom | Fonction |
|---|---|---|
| 10 | ADMIN | Postes du personnel administratif |
| 30 | SERVERS | Serveurs et services réseau |
| 60 | USERS | Postes de travail des utilisateurs |
| 90 | MANAGEMENT | Administration des équipements réseau |
| 110 | PRINTERS | Imprimantes réseau |
| 120 | WIFI-GUEST | Accès réseau des visiteurs |

## 3. Rôle des différents VLAN

### VLAN 10 – ADMIN

Réservé aux postes et ressources du personnel administratif.

Il permet de séparer le trafic administratif de celui des autres utilisateurs.

### VLAN 30 – SERVERS

Regroupe les serveurs et les services réseau de l'entreprise.

Au site central de Kinshasa, ce VLAN héberge notamment :

- DNS : `10.10.30.11`
- DHCP : `10.10.30.13`
- TFTP : `10.10.30.14`

### VLAN 60 – USERS

Accueille les postes de travail des utilisateurs de l'entreprise.

Il constitue le réseau principal d'accès aux ressources internes pour les utilisateurs.

### VLAN 90 – MANAGEMENT

Dédié à l'administration des équipements réseau, notamment les commutateurs.

Il permet de séparer le trafic de gestion des équipements du trafic utilisateur.

### VLAN 110 – PRINTERS

Prévu pour regrouper les imprimantes réseau.

Cette séparation permet de distinguer le trafic d'impression de celui des postes de travail.

### VLAN 120 – WIFI-GUEST

Fournit un accès réseau distinct aux visiteurs.

Des listes de contrôle d'accès (ACL) sont appliquées afin de limiter les communications entre ce VLAN et les ressources internes de l'entreprise.

## 4. Principes de configuration

La mise en œuvre de la segmentation repose sur les opérations suivantes :

1. Création des VLAN sur les commutateurs.
2. Affectation des ports destinés aux équipements en mode access.
3. Configuration des liaisons intercommutateurs en mode trunk 802.1Q.
4. Autorisation des VLAN nécessaires sur les liaisons trunk.
5. Configuration du routage inter-VLAN sur les équipements de couche 3.
6. Application de règles ACL pour contrôler les communications entre les réseaux.

## 5. Routage inter-VLAN

Le routage inter-VLAN permet aux différents réseaux logiques de communiquer lorsque les politiques de sécurité l'autorisent.

Dans l'architecture AFRITECH, les passerelles des VLAN sont configurées sur les sous-interfaces des routeurs.

Cette architecture permet notamment :

- Le routage entre les VLAN d'un même site.
- L'accès contrôlé aux services réseau.
- La communication entre les sites grâce au routage intersites.

## 6. Sécurité et isolation

La segmentation VLAN est complétée par des règles de filtrage ACL.

Une attention particulière est accordée au VLAN 120 – WIFI-GUEST.

Les tests réalisés dans Packet Tracer ont permis de vérifier :

- Le blocage de l'accès des invités à certaines ressources internes.
- Le maintien de l'isolation du réseau invité sur les trois sites.
- La possibilité d'atteindre l'équipement externe simulé `203.0.113.1` depuis les postes invités testés.

Ces résultats démontrent le fonctionnement des règles de filtrage dans les scénarios testés. Ils ne constituent pas un audit exhaustif de sécurité.

## 7. Vérifications techniques

Les commandes suivantes permettent de contrôler la configuration :

| Commande | Utilité |
|---|---|
| `show vlan brief` | Vérifier les VLAN créés |
| `show interfaces trunk` | Vérifier les liaisons trunk |
| `show interfaces status` | Contrôler l'état des ports |
| `show ip interface brief` | Vérifier les interfaces IPv4 |
| `show running-config` | Examiner la configuration active |
| `show access-lists` | Vérifier les ACL configurées |

Les tests de connectivité permettent ensuite de contrôler le routage et l'isolation entre les réseaux.

## 8. Validation

La segmentation VLAN a été mise en œuvre dans l'environnement Cisco Packet Tracer.

Les configurations et les tests réalisés couvrent notamment :

- La création des six VLAN.
- La configuration des ports access et des trunks.
- Le routage inter-VLAN.
- L'utilisation des VLAN sur les trois sites.
- Le filtrage du trafic du réseau WIFI-GUEST.

Les captures d'écran correspondantes sont disponibles dans le dossier `07-Captures/` du projet.

## 9. Conclusion

La segmentation VLAN constitue un élément essentiel de l'architecture réseau AFRITECH.

Elle permet d'organiser les équipements par fonction, de faciliter l'administration des différents sites et de mettre en œuvre des politiques de sécurité adaptées aux besoins de l'entreprise.

**Projet :** AFRITECH – Infrastructure réseau d'entreprise multisite  
**Environnement :** Cisco Packet Tracer  
**Technologies :** VLAN, 802.1Q, routage inter-VLAN et ACL.
