# AFRITECH – NAT et listes de contrôle d'accès (ACL)

## 1. Objectif

Le projet AFRITECH utilise des mécanismes de traduction d'adresses et de filtrage afin de contrôler les communications réseau et de permettre l'accès aux réseaux externes.

Deux mécanismes sont documentés :
- NAT : Network Address Translation.
- ACL : Access Control List.

## 2. NAT – Traduction d'adresses réseau

Le NAT permet de traduire les adresses IP privées afin de faciliter l'accès aux réseaux externes.

Dans AFRITECH, le NAT est configuré sur les routeurs pour permettre aux réseaux internes des différents sites d'accéder à Internet.

### Objectifs

- Traduire les adresses IPv4 privées.
- Permettre la communication avec les réseaux externes.
- Contrôler les interfaces internes et externes concernées par la traduction.

### Vérifications

Les tests de connectivité permettent de vérifier l'accès aux réseaux externes depuis les différents sites.

## 3. ACL – Contrôle des accès

Les ACL permettent de filtrer le trafic réseau selon des critères définis, notamment :
- Les adresses IP sources.
- Les adresses IP de destination.
- Les protocoles.
- Les ports concernés.

Dans AFRITECH, les ACL sont utilisées pour renforcer la séparation entre les réseaux internes et le réseau invité.

## 4. Protection du réseau invité

Le VLAN 120 (WIFI-GUEST) est soumis à des restrictions afin de limiter l'accès aux ressources internes de l'entreprise.

Des ACL IPv4 et IPv6 sont configurées sur les trois sites.

Les tests de filtrage du trafic invité ont été effectués afin de vérifier l'application des restrictions prévues.

## 5. Vérifications techniques

| Commande | Utilité |
|---|---|
| `show access-lists` | Afficher les ACL configurées |
| `show ip interface` | Examiner les interfaces et leurs paramètres |
| `show ip nat translations` | Afficher les traductions NAT |
| `show ip nat statistics` | Consulter les statistiques NAT |
| `show running-config` | Examiner la configuration active |

## 6. Tests de validation

Les vérifications portent sur :

- La connectivité Internet depuis les trois sites.
- La traduction des adresses IPv4 par NAT.
- Le filtrage du trafic IPv4 du réseau invité.
- Le filtrage du trafic IPv6 du réseau invité.
- La limitation des communications non autorisées vers les ressources internes.

## 7. Résultats

Les tests de connectivité Internet ont été effectués depuis les trois sites.

Les restrictions ACL IPv4 et IPv6 du réseau invité ont également été configurées et testées sur les trois sites.

Les résultats détaillés et les captures des commandes seront ajoutés dans la documentation des tests.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba

## Validation du NAT/PAT

### Objectif

Permettre aux équipements des trois sites AFRITECH d'accéder au réseau externe simulé en utilisant l'adresse WAN du routeur de Kinshasa.

### Configuration NAT/PAT

Le routeur R-KINSHASA utilise le mécanisme PAT (*Port Address Translation*) avec surcharge (`overload`).

```cisco
access-list 10 permit 10.10.0.0 0.0.255.255
access-list 10 permit 10.20.0.0 0.0.255.255
access-list 10 permit 10.30.0.0 0.0.255.255

interface GigabitEthernet0/1
 ip nat outside

! Interfaces internes : VLAN et liaisons intersites
! Elles sont configurées avec ip nat inside

ip nat inside source list 10 interface GigabitEthernet0/1 overload
```

### Résultats des tests

Le test a été réalisé depuis un poste du VLAN ADMIN de Kinshasa.

| Élément | Résultat |
|---|---|
| Adresse IPv4 du PC | 10.10.10.100 |
| Passerelle par défaut | 10.10.10.1 |
| Adresse WAN du routeur | 200.10.10.1 |
| Destination externe simulée | 203.0.113.1 |
| Connectivité ICMP | 4 paquets reçus sur 4 |
| Traductions PAT observées | 4 entrées ICMP |

La commande `show ip nat translations` a confirmé la traduction de l'adresse privée `10.10.10.100` en adresse globale `200.10.10.1`.

### Vérifications effectuées

- `show access-lists 10` : vérification des réseaux sélectionnés.
- `show ip nat statistics` : consultation des compteurs NAT.
- `show ip nat translations` : observation des traductions dynamiques.
- `ping 203.0.113.1` : test de connectivité vers le réseau externe simulé.

### État de validation

Le fonctionnement du NAT/PAT est validé pour le poste ADMIN de Kinshasa vers la destination externe simulée.

La validation depuis les postes des sites de Lubumbashi et Goma reste à effectuer.

### Validation du NAT/PAT centralisé

Le NAT/PAT est centralisé sur le routeur R-KINSHASA. Les tests ont été effectués depuis un poste ADMIN de chacun des trois sites.

| Site | Adresse IP locale | Adresse publique traduite | Destination testée | Résultat |
|---|---|---|---|---|
| Kinshasa | 10.10.10.100 | 200.10.10.1 | 203.0.113.1 | Validé |
| Lubumbashi | 10.20.10.100 | 200.10.10.1 | 203.0.113.1 | Validé |
| Goma | 10.30.10.100 | 200.10.10.1 | 203.0.113.1 | Validé |

Les traductions dynamiques ont été vérifiées sur R-KINSHASA avec la commande `show ip nat translations`.

**Limite du test :** la validation concerne un poste ADMIN par site et une destination externe simulée. Elle ne constitue pas une validation de tous les VLAN ni un accès à Internet réel.
