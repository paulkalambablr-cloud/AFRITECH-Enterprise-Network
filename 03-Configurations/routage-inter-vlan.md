# AFRITECH – Routage inter-VLAN (Router-on-a-Stick)

## 1. Objectif

Le routage inter-VLAN permet aux équipements appartenant à des VLAN différents de communiquer entre eux lorsque les règles de sécurité l'autorisent.

Dans AFRITECH, cette fonction est mise en œuvre avec l'architecture Router-on-a-Stick.

## 2. Principe de fonctionnement

Le Router-on-a-Stick utilise :
- Une interface physique du routeur.
- Plusieurs sous-interfaces logiques.
- L'encapsulation IEEE 802.1Q.
- Une adresse IP de passerelle pour chaque VLAN concerné.

Une liaison trunk transporte les VLAN entre le commutateur et le routeur.

## 3. VLAN concernés

| VLAN | Fonction |
|---|---|
| 10 | ADMIN |
| 30 | SERVERS |
| 60 | USERS |
| 90 | MANAGEMENT |
| 110 | PRINTERS |
| 120 | WIFI-GUEST |

## 4. Étapes de configuration

1. Créer les VLAN sur le commutateur.
2. Configurer le port reliant le commutateur au routeur en mode trunk.
3. Créer les sous-interfaces sur le routeur.
4. Associer chaque sous-interface à son VLAN avec l'encapsulation 802.1Q.
5. Attribuer les adresses IPv4 et IPv6 nécessaires.
6. Configurer les passerelles des équipements terminaux.

## 5. Commandes de vérification

| Commande | Utilité |
|---|---|
| `show ip interface brief` | Vérifier l'état des interfaces |
| `show running-config` | Examiner la configuration |
| `show interfaces trunk` | Vérifier le trunk du commutateur |
| `show vlan brief` | Vérifier les VLAN |
| `show ip route connected` | Vérifier les réseaux directement connectés |

## 6. Tests de validation

Les tests comprennent :

- Vérification de la passerelle de chaque VLAN.
- Tests de communication entre VLAN.
- Vérification du routage IPv4.
- Vérification du routage IPv6.
- Contrôle des restrictions appliquées par les ACL.

## 7. Résultat attendu

Les communications entre VLAN doivent fonctionner conformément au plan de routage et aux politiques de sécurité définies.

## 8. Environnement

- Cisco Packet Tracer
- Routeur Cisco simulé
- Commutateurs Cisco simulés
- Encapsulation IEEE 802.1Q
- Architecture Router-on-a-Stick

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
