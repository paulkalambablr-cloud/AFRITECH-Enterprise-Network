# AFRITECH – Configuration du routage dynamique OSPF

## 1. Objectif

Le routage dynamique permet aux routeurs des trois sites AFRITECH d'échanger automatiquement leurs informations de routage.

L'infrastructure utilise deux versions du protocole OSPF :

- **OSPFv2** pour le routage IPv4.
- **OSPFv3** pour le routage IPv6.

L'objectif est d'assurer l'apprentissage dynamique des réseaux distants et de faciliter la communication entre les différents sites.

## 2. Architecture du routage

L'architecture repose sur trois routeurs interconnectés par des liaisons WAN série.

| Routeur | Site | Router ID | Réseau principal |
|---|---|---|---|
| R0-KINSHASA | Kinshasa | `1.1.1.1` | `10.10.0.0/16` |
| R1-LUBUMBASHI | Lubumbashi | `2.2.2.2` | `10.20.0.0/16` |
| R2-GOMA | Goma | `3.3.3.3` | `10.30.0.0/16` |

### 2.1 Liaisons WAN IPv4

| Liaison | Réseau | Adresse côté Kinshasa | Adresse distante |
|---|---|---|---|
| Kinshasa – Lubumbashi | `10.255.0.0/30` | `10.255.0.1` | `10.255.0.2` |
| Kinshasa – Goma | `10.255.0.4/30` | `10.255.0.5` | `10.255.0.6` |

Les deux liaisons permettent l'échange des informations de routage entre le site central et les sites distants.

## 3. OSPFv2 – Routage IPv4

OSPFv2 assure la diffusion dynamique des routes IPv4 entre les trois routeurs.

Les routeurs établissent des relations de voisinage afin d'échanger leurs informations de topologie.

Les principales opérations de configuration comprennent :

- L'activation du processus OSPF.
- La définition du Router ID.
- L'annonce des réseaux IPv4 concernés.
- L'association des interfaces aux zones OSPF.
- La vérification des relations de voisinage.
- Le contrôle des routes apprises.

### 3.1 Voisinages OSPFv2 validés

Sur R-KINSHASA, les deux voisins suivants ont été observés :

| Router ID distant | Adresse du voisin | Interface locale | État |
|---|---|---|---|
| `2.2.2.2` | `10.255.0.2` | `Serial0/3/0` | FULL |
| `3.3.3.3` | `10.255.0.6` | `Serial0/3/1` | FULL |

L'état FULL indique que les relations de voisinage ont atteint l'état de synchronisation complète des bases de données OSPF.

### 3.2 Routes IPv4 apprises

La commande `show ip route ospf` a permis d'observer les réseaux distants suivants sur R-KINSHASA.

**Routes apprises depuis Lubumbashi :**

| Réseau distant |
|---|
| `10.20.10.0/24` |
| `10.20.60.0/24` |
| `10.20.90.0/24` |
| `10.20.120.0/24` |

**Routes apprises depuis Goma :**

| Réseau distant |
|---|
| `10.30.10.0/24` |
| `10.30.30.0/24` |
| `10.30.60.0/24` |
| `10.30.90.0/24` |
| `10.30.110.0/24` |
| `10.30.120.0/24` |

Ces résultats démontrent l'apprentissage des réseaux distants IPv4 par OSPF.

## 4. OSPFv3 – Routage IPv6

OSPFv3 assure l'échange dynamique des routes IPv6 entre les routeurs.

Sa mise en œuvre comprend :

- L'activation du routage IPv6.
- La configuration du processus OSPFv3.
- L'attribution des Router ID.
- L'activation d'OSPFv3 sur les interfaces concernées.
- La vérification des relations de voisinage.
- Le contrôle des routes IPv6 apprises.

### 4.1 Voisinages OSPFv3 validés

Les voisinages suivants ont été observés sur le routeur central :

| Router ID distant | Interface locale | État |
|---|---|---|
| `2.2.2.2` | `Serial0/3/0` | FULL |
| `3.3.3.3` | `Serial0/3/1` | FULL |

### 4.2 Routes IPv6 apprises

La commande `show ipv6 route ospf` a permis de vérifier les préfixes distants suivants.

**Préfixes de Lubumbashi :**

| Préfixe IPv6 |
|---|
| `2001:DB8:20:10::/64` |
| `2001:DB8:20:60::/64` |
| `2001:DB8:20:90::/64` |
| `2001:DB8:20:120::/64` |

**Préfixes de Goma :**

| Préfixe IPv6 |
|---|
| `2001:DB8:30:10::/64` |
| `2001:DB8:30:30::/64` |
| `2001:DB8:30:60::/64` |
| `2001:DB8:30:90::/64` |
| `2001:DB8:30:110::/64` |
| `2001:DB8:30:120::/64` |

Ces résultats confirment l'apprentissage des préfixes IPv6 distants par OSPFv3.

## 5. Commandes de vérification

| Commande | Utilité |
|---|---|
| `show ip ospf neighbor` | Vérifier les voisins OSPFv2 |
| `show ip route ospf` | Afficher les routes IPv4 apprises par OSPF |
| `show ip protocols` | Examiner les protocoles de routage IPv4 |
| `show ipv6 ospf neighbor` | Vérifier les voisins OSPFv3 |
| `show ipv6 route ospf` | Afficher les routes IPv6 apprises par OSPF |
| `show ipv6 protocols` | Examiner les paramètres des protocoles IPv6 |

## 6. Tests de connectivité intersites

Des tests de connectivité ont été réalisés depuis le site central de Kinshasa vers des interfaces des sites distants.

| Destination | Résultat |
|---|---|
| `10.20.10.1` | Réussi |
| `10.30.10.1` | Réussi |
| `2001:DB8:20:10::1` | Réussi |
| `2001:DB8:30:10::1` | Réussi |

Les quatre tests ont obtenu un taux de réussite de 100 %.

**Précision :** ces résultats valident la connectivité vers les adresses d'interfaces testées. Ils ne représentent pas une validation exhaustive de toutes les communications entre les postes terminaux des trois sites.

## 7. Résultats de validation

Les vérifications effectuées permettent de confirmer :

- L'établissement des voisinages OSPFv2 et OSPFv3.
- L'état FULL des deux voisins distants.
- L'apprentissage des routes IPv4 distantes.
- L'apprentissage des préfixes IPv6 distants.
- La connectivité IPv4 et IPv6 vers les interfaces distantes testées.

## 8. Environnement de simulation

Le projet est réalisé dans Cisco Packet Tracer.

**Technologies utilisées :**

- Routeurs Cisco simulés.
- OSPFv2.
- OSPFv3.
- IPv4 et IPv6.
- Liaisons WAN série.
- Routage dynamique multisite.

## 9. Conclusion

La mise en œuvre d'OSPFv2 et d'OSPFv3 permet aux routeurs AFRITECH d'échanger dynamiquement les informations de routage IPv4 et IPv6.

Les voisinages FULL, les routes distantes observées et les tests de connectivité réalisés démontrent le fonctionnement du routage dynamique dans l'environnement de simulation.

**Projet :** AFRITECH – Enterprise Network  
**Environnement :** Cisco Packet Tracer  
**Auteur :** Paul Kalamba
