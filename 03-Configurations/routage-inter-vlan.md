# AFRITECH – Routage inter-VLAN (Router-on-a-Stick)

## 1. Objectif

Le routage inter-VLAN permet aux équipements appartenant à des VLAN différents de communiquer entre eux lorsque les politiques de sécurité l'autorisent.

Dans l'infrastructure AFRITECH, cette fonction est mise en œuvre avec l'architecture Router-on-a-Stick.

Cette architecture permet de centraliser le routage des différents VLAN sur une interface physique du routeur, divisée en plusieurs sous-interfaces logiques.

## 2. Principe de fonctionnement

L'architecture Router-on-a-Stick repose sur les éléments suivants :

- Une interface physique du routeur.
- Plusieurs sous-interfaces logiques.
- L'encapsulation IEEE 802.1Q.
- Une adresse IP de passerelle pour chaque VLAN.
- Une liaison trunk entre le commutateur et le routeur.

Chaque sous-interface reçoit le trafic du VLAN correspondant et assure le routage vers les autres réseaux lorsque les règles de filtrage l'autorisent.

## 3. VLAN et passerelles IPv4 du site de Kinshasa

Le routeur R-KINSHASA utilise l'interface physique `GigabitEthernet0/0` pour le routage inter-VLAN.

Les sous-interfaces configurées sont les suivantes :

| VLAN | Nom | Sous-interface | Passerelle IPv4 |
|---|---|---|---|
| 10 | ADMIN | `G0/0.10` | `10.10.10.1` |
| 30 | SERVERS | `G0/0.30` | `10.10.30.1` |
| 60 | USERS | `G0/0.60` | `10.10.60.1` |
| 90 | MANAGEMENT | `G0/0.90` | `10.10.90.1` |
| 110 | PRINTERS | `G0/0.110` | `10.10.110.1` |
| 120 | WIFI-GUEST | `G0/0.120` | `10.10.120.1` |

Ces adresses représentent les passerelles IPv4 des VLAN du site central.

## 4. Étapes de configuration

La mise en œuvre du Router-on-a-Stick comprend les opérations suivantes :

1. Créer les VLAN sur le commutateur.
2. Configurer le port reliant le commutateur au routeur en mode trunk.
3. Activer l'interface physique du routeur.
4. Créer une sous-interface par VLAN.
5. Associer chaque sous-interface à son VLAN avec l'encapsulation IEEE 802.1Q.
6. Attribuer les adresses de passerelle.
7. Configurer les paramètres réseau des équipements terminaux.
8. Vérifier la connectivité entre les VLAN.

## 5. Exemple de configuration

Exemple de configuration des sous-interfaces IPv4 du routeur R-KINSHASA :

```cisco
interface GigabitEthernet0/0
 no shutdown

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 10.10.30.1 255.255.255.0

interface GigabitEthernet0/0.60
 encapsulation dot1Q 60
 ip address 10.10.60.1 255.255.255.0

interface GigabitEthernet0/0.90
 encapsulation dot1Q 90
 ip address 10.10.90.1 255.255.255.0

interface GigabitEthernet0/0.110
 encapsulation dot1Q 110
 ip address 10.10.110.1 255.255.255.0

interface GigabitEthernet0/0.120
 encapsulation dot1Q 120
 ip address 10.10.120.1 255.255.255.0
```

Cet extrait présente les paramètres IPv4 de l'architecture. Les configurations IPv6 sont documentées séparément.

## 6. Commandes de vérification

| Commande | Utilité |
|---|---|
| `show ip interface brief` | Vérifier l'état des interfaces et sous-interfaces |
| `show running-config` | Examiner la configuration active |
| `show interfaces trunk` | Vérifier les trunks du commutateur |
| `show vlan brief` | Vérifier les VLAN créés |
| `show ip route connected` | Vérifier les réseaux IPv4 directement connectés |
| `show ipv6 interface brief` | Vérifier les interfaces IPv6 |

## 7. Tests de validation

Les vérifications du routage inter-VLAN comprennent :

- Le contrôle de la passerelle IPv4 de chaque VLAN testé.
- Les tests de communication entre réseaux.
- La vérification des routes directement connectées.
- Les tests de communication IPv6.
- Le contrôle des restrictions appliquées par les ACL.

Les résultats doivent être interprétés en tenant compte des politiques de sécurité : un trafic bloqué par une ACL ne signifie pas nécessairement que le routage inter-VLAN est défaillant.

## 8. Sécurité

Le routage inter-VLAN est complété par des ACL afin de contrôler les communications entre les réseaux.

Le VLAN WIFI-GUEST fait notamment l'objet de restrictions visant à limiter l'accès aux ressources internes.

Les tests d'isolation du réseau invité ont été réalisés sur les trois sites.

## 9. Résultat et environnement

La technologie Router-on-a-Stick permet de mettre en communication les différents VLAN du site central, sous réserve des règles de filtrage configurées.

**Environnement :** Cisco Packet Tracer  
**Architecture :** Router-on-a-Stick  
**Technologies :** VLAN, IEEE 802.1Q, IPv4, IPv6 et ACL.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
