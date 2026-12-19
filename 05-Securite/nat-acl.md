# AFRITECH – Sécurité réseau : NAT/PAT et ACL

## 1. Présentation

La sécurité réseau du projet AFRITECH repose notamment sur deux mécanismes :

- Le NAT/PAT centralisé, qui permet aux réseaux privés des trois sites de partager une adresse IPv4 publique simulée pour accéder à un réseau externe.
- Les ACL (Access Control Lists), qui contrôlent les flux autorisés ou interdits entre les réseaux et contribuent à isoler le réseau WIFI-GUEST des ressources internes.

Le routage du trafic externe est centralisé sur le routeur R-KINSHASA.

## 2. Architecture NAT/PAT

Le NAT/PAT est configuré sur R-KINSHASA.

- Interface externe : `GigabitEthernet0/1`
- Adresse externe : `200.10.10.1`
- Réseaux internes concernés :
  - Kinshasa : `10.10.0.0/16`
  - Lubumbashi : `10.20.0.0/16`
  - Goma : `10.30.0.0/16`

Les interfaces des réseaux internes et les liaisons WAN sont configurées en `ip nat inside`. L'interface externe est configurée en `ip nat outside`.

## 3. Configuration NAT/PAT

### 3.1. ACL de sélection des réseaux internes

```cisco
access-list 10 permit 10.10.0.0 0.0.255.255
access-list 10 permit 10.20.0.0 0.0.255.255
access-list 10 permit 10.30.0.0 0.0.255.255
```

Cette ACL standard sélectionne les trois plages IPv4 privées des sites AFRITECH.

### 3.2. Activation du NAT/PAT avec surcharge

```cisco
ip nat inside source list 10 interface GigabitEthernet0/1 overload
```

Le mot-clé `overload` active le PAT. Plusieurs équipements peuvent ainsi partager l'adresse de l'interface externe, grâce à la différenciation des traductions par les identifiants de connexion.

### 3.3. Vérification

Commande utilisée :

```cisco
show ip nat translations
```

Cette commande permet de consulter les traductions dynamiques et de vérifier les adresses locales et globales utilisées.

## 4. Validation du NAT/PAT

Les tests ont été réalisés depuis dix équipements répartis sur les trois sites.

| Site | VLAN | Équipement testé | Adresse IP locale | Adresse NAT globale | Résultat |
|---|---|---|---|---|---|
| Kinshasa | 10 – ADMIN | PC ADMIN | 10.10.10.100 | 200.10.10.1 | Validé |
| Kinshasa | 30 – SERVERS | Serveur | 10.10.30.11 | 200.10.10.1 | Validé |
| Kinshasa | 60 – USERS | PC USERS | 10.10.60.104 | 200.10.10.1 | Validé |
| Kinshasa | 120 – WIFI-GUEST | Client Wi-Fi | 10.10.120.100 | 200.10.10.1 | Validé |
| Lubumbashi | 10 – ADMIN | PC ADMIN | 10.20.10.100 | 200.10.10.1 | Validé |
| Lubumbashi | 60 – USERS | PC USERS | 10.20.60.100 | 200.10.10.1 | Validé |
| Lubumbashi | 120 – WIFI-GUEST | Client Wi-Fi | 10.20.120.100 | 200.10.10.1 | Validé |
| Goma | 10 – ADMIN | PC ADMIN | 10.30.10.100 | 200.10.10.1 | Validé |
| Goma | 60 – USERS | PC USERS | 10.30.60.100 | 200.10.10.1 | Validé |
| Goma | 120 – WIFI-GUEST | Client Wi-Fi | 10.30.120.100 | 200.10.10.1 | Validé |

La destination externe utilisée pour les tests est `203.0.113.1`, un équipement simulé dans Packet Tracer.

**Résultat :** les traductions dynamiques ont été observées sur R-KINSHASA pour les dix équipements. Ils partagent l'adresse NAT globale `200.10.10.1`.

**Limite :** ces tests valident le fonctionnement du NAT/PAT vers une destination externe simulée. Ils ne démontrent pas un accès à Internet réel. Les VLAN MANAGEMENT et PRINTERS ne sont pas inclus dans les tests.

## 5. ACL – Contrôle des accès réseau

Les ACL (Access Control Lists) permettent de filtrer les paquets selon des critères tels que les adresses IP sources et destinations, les protocoles et les ports.

Dans AFRITECH, elles sont notamment utilisées pour contrôler les communications du réseau WIFI-GUEST.

### 5.1. Objectif de sécurité du VLAN WIFI-GUEST

Le réseau WIFI-GUEST est destiné aux clients invités.

La politique appliquée vise à :

- Empêcher les clients invités d'accéder aux ressources des réseaux internes.
- Limiter les communications entre le réseau invité et les autres VLAN.
- Maintenir les flux externes autorisés par la politique réseau.

Cette séparation réduit les risques d'accès non autorisé aux ressources internes de l'entreprise.

### 5.2. Validation des ACL WIFI-GUEST

Les ACL du réseau WIFI-GUEST ont été testées sur les trois sites :

- Kinshasa
- Lubumbashi
- Goma

Les résultats obtenus correspondent à la politique de sécurité attendue : les clients invités ne peuvent pas accéder aux ressources internes.

À Kinshasa, le test vers le serveur `10.10.30.11` a confirmé le blocage. Le test vers la destination externe simulée `203.0.113.1` a réussi.

Les vérifications réalisées à Lubumbashi et Goma ont également donné le résultat attendu.

**Limite :** les tests valident les flux vérifiés dans le laboratoire Packet Tracer. Ils ne constituent pas un audit exhaustif de toutes les règles ACL ni une évaluation complète de la sécurité réseau.

## 6. Périmètre des validations

Les éléments suivants ont été validés :

- NAT/PAT centralisé sur R-KINSHASA.
- Traductions dynamiques pour dix équipements.
- Partage de l'adresse NAT globale entre les trois sites.
- Isolation du réseau WIFI-GUEST vis-à-vis des ressources internes.
- Vérification des flux testés dans Packet Tracer.

Les éléments suivants restent à approfondir :

- Audit détaillé de l'ensemble des règles ACL IPv4 et IPv6.
- Tests complémentaires des flux DNS du réseau invité.
- Validation d'un accès Internet réel dans une infrastructure connectée.

## 7. Conclusion

La mise en œuvre du NAT/PAT centralisé et des ACL contribue à la protection et au contrôle des communications dans l'infrastructure multisite AFRITECH.

Les tests réalisés permettent de vérifier le partage de l'adresse externe simulée entre plusieurs équipements ainsi que l'isolation du réseau WIFI-GUEST.

Les résultats et les limites des validations sont documentés afin de conserver une présentation technique transparente et vérifiable.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
