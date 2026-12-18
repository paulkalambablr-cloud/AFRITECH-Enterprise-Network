# AFRITECH – Configuration du routage dynamique OSPF

## 1. Objectif

Le routage dynamique permet aux routeurs des trois sites AFRITECH d'échanger automatiquement leurs informations de routage.

Le projet utilise :
- OSPFv2 pour le routage IPv4.
- OSPFv3 pour le routage IPv6.

## 2. Architecture du routage

| Routeur | Site | Réseau principal |
|---|---|---|
| R0-KINSHASA | Kinshasa | 10.10.0.0/16 |
| R1-LUBUMBASHI | Lubumbashi | 10.20.0.0/16 |
| R2-GOMA | Goma | 10.30.0.0/16 |

Les routeurs sont interconnectés par des liaisons WAN série.

## 3. OSPFv2 – IPv4

OSPFv2 permet la diffusion des routes IPv4 entre les routeurs.

Les principales opérations de configuration comprennent :

- Activation du processus OSPF.
- Définition du Router ID.
- Annonce des réseaux IPv4 concernés.
- Association des interfaces aux zones OSPF.
- Vérification des relations de voisinage.

## 4. OSPFv3 – IPv6

OSPFv3 assure l'échange des routes IPv6.

Les principales opérations comprennent :

- Activation du routage IPv6.
- Configuration du processus OSPFv3.
- Attribution d'un Router ID.
- Activation d'OSPFv3 sur les interfaces concernées.
- Vérification des relations de voisinage.

## 5. Commandes de vérification

| Commande | Utilité |
|---|---|
| `show ip ospf neighbor` | Vérifier les voisins OSPFv2 |
| `show ip route ospf` | Afficher les routes IPv4 apprises par OSPF |
| `show ip protocols` | Vérifier les protocoles de routage actifs |
| `show ipv6 ospf neighbor` | Vérifier les voisins OSPFv3 |
| `show ipv6 route ospf` | Afficher les routes IPv6 apprises par OSPF |
| `show ipv6 protocols` | Vérifier les paramètres des protocoles IPv6 |

## 6. Tests de validation

La validation du routage dynamique repose notamment sur :

- L'établissement des relations de voisinage OSPF.
- L'apprentissage des routes distantes.
- La connectivité entre les différents sites.
- Les tests de communication IPv4 et IPv6.

Les résultats doivent être vérifiés sur les équipements concernés.

## 7. Résultat attendu

Les routeurs doivent pouvoir échanger leurs informations de routage et permettre la communication entre les réseaux des trois sites.

## 8. Environnement

- Cisco Packet Tracer
- Routeurs Cisco simulés
- OSPFv2
- OSPFv3
- IPv4 et IPv6

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
