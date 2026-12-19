# AFRITECH – Bilan des tests et validations

## 1. Validation du routage IPv4

Les vérifications effectuées sur les routeurs confirment :

- L'établissement des voisinages OSPF entre les trois sites.
- L'état FULL des deux voisinages OSPF de R-KINSHASA.
- L'apprentissage des réseaux distants dans la table de routage.
- La connectivité entre certaines interfaces des sites distants.

Les voisinages OSPF ont été vérifiés à l'aide des commandes :

```text
show ip ospf neighbor
show ip route ospf
```

Les résultats confirment le fonctionnement du routage dynamique IPv4 dans l'infrastructure multisite.

## 2. Validation du routage IPv6

Les vérifications effectuées confirment :

- L'établissement des voisinages OSPFv3 entre les routeurs.
- L'état FULL des voisinages OSPFv3 de R-KINSHASA.
- La présence des préfixes IPv6 distants dans la table de routage.
- La connectivité IPv6 vers les interfaces distantes testées.

Commandes utilisées :

```text
show ipv6 ospf neighbor
show ipv6 route ospf
```

Les résultats confirment l'apprentissage des routes IPv6 distantes par OSPFv3.

## 3. Validation de la connectivité intersites

Les tests ICMP suivants ont réussi depuis Kinshasa :

| Destination | Adresse testée | Résultat |
|---|---|---|
| Interface distante Lubumbashi | 10.20.10.1 | Validé |
| Interface distante Goma | 10.30.10.1 | Validé |
| Interface IPv6 Lubumbashi | 2001:DB8:20:10::1 | Validé |
| Interface IPv6 Goma | 2001:DB8:30:10::1 | Validé |

Ces résultats valident la connectivité vers les interfaces testées, et non l'ensemble des équipements de chaque VLAN distant.

## 4. Validation du NAT/PAT centralisé

Le NAT/PAT centralisé est configuré sur R-KINSHASA avec surcharge (`overload`).

Les traductions dynamiques ont été vérifiées à l'aide de la commande :

```text
show ip nat translations
```

### 4.1. Résultats des tests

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

### 4.2. Bilan NAT/PAT

Le NAT/PAT centralisé sur R-KINSHASA a été validé depuis dix équipements répartis sur les trois sites :

- VLAN ADMIN des trois sites.
- VLAN USERS des trois sites.
- VLAN WIFI-GUEST des trois sites.
- VLAN SERVERS de Kinshasa.

Les traductions dynamiques ont été observées sur le routeur central. Les différents équipements partagent l'adresse NAT globale 200.10.10.1.

La destination externe utilisée pour les tests est `203.0.113.1`, un équipement simulé dans Packet Tracer.

**Limite :** ces tests valident le fonctionnement du NAT/PAT vers une destination externe simulée. Ils ne démontrent pas un accès à Internet réel. Les VLAN MANAGEMENT et PRINTERS ne sont pas inclus dans ces tests.

## 5. Validation des ACL du réseau WIFI-GUEST

Les ACL du réseau WIFI-GUEST ont été testées sur les trois sites.

Les résultats confirment :

- Le blocage des communications des clients invités vers les ressources internes testées.
- La séparation du réseau invité par rapport aux ressources internes.
- Le maintien des flux externes autorisés dans le cadre des tests réalisés.

À Kinshasa, le blocage vers le serveur `10.10.30.11` a été observé explicitement.

Le test vers la destination externe simulée `203.0.113.1` a réussi.

Les vérifications effectuées à Lubumbashi et Goma ont également donné le résultat attendu.

**Limite :** ces tests valident les flux vérifiés dans Packet Tracer et ne constituent pas un audit exhaustif de toutes les règles ACL IPv4 et IPv6.

## 6. Administration et supervision réseau

Plusieurs mécanismes d'administration et de supervision ont été mis en œuvre.

### 6.1. Synchronisation horaire NTP

Les routeurs distants de Lubumbashi et Goma sont synchronisés avec le service NTP central de Kinshasa.

Les vérifications ont été effectuées avec :

```text
show ntp status
show ntp associations
```

Les états de synchronisation ont été vérifiés sur les deux routeurs distants.

### 6.2. Centralisation Syslog

La centralisation des journaux a été configurée sur le serveur Syslog de Kinshasa.

Les journaux provenant des trois routeurs ont été observés sur le serveur central.

Cette configuration permet de regrouper les événements réseau dans un point central d'administration.

### 6.3. Configuration SNMP

SNMPv2c a été configuré sur les trois routeurs avec une communauté en lecture seule.

**Limite :** l'intégration à une station de supervision avec interrogation effective des équipements reste à réaliser. La configuration SNMP seule ne constitue pas une supervision opérationnelle complète.

## 7. Validation des sauvegardes et restaurations TFTP

Un serveur TFTP central a été utilisé pour sauvegarder les configurations des trois routeurs.

### 7.1. Sauvegardes réalisées

Les fichiers suivants ont été enregistrés sur le serveur TFTP :

| Routeur | Fichier de sauvegarde |
|---|---|
| R-KINSHASA | `R0-KINSHASA-config.cfg` |
| R-LUBUMBASHI | `R1-LUBUMBASHI-config.cfg` |
| R-GOMA | `R2-GOMA-config.cfg` |

La présence des trois fichiers a été vérifiée dans le service TFTP du serveur.

### 7.2. Restauration de la configuration de Kinshasa

Une opération de chargement de configuration depuis le serveur TFTP vers la configuration active du routeur R-KINSHASA a été réalisée avec :

```text
copy tftp: running-config
```

Paramètres utilisés :

- Serveur TFTP : `10.10.30.14`
- Fichier source : `R0-KINSHASA-config.cfg`
- Destination : `running-config`

Résultat obtenu :

```text
Accessing tftp://10.10.30.14/R0-KINSHASA-config.cfg....

Loading R0-KINSHASA-config.cfg from 10.10.30.14: !

[OK - 3726 bytes]

3726 bytes copied in 3.043 secs (1224 bytes/sec)
```

Le message `[OK - 3726 bytes]` confirme le chargement réussi du fichier.

La configuration chargée a ensuite été vérifiée sur le routeur.

### 7.3. Sauvegarde des configurations de démarrage

Les configurations actives des trois routeurs ont également été enregistrées dans leur configuration de démarrage avec :

```text
copy running-config startup-config
```

La présence des configurations de démarrage a été vérifiée sur les routeurs.

**Limite :** le chargement TFTP de Kinshasa a été validé, mais un test complet de reprise après perte ou corruption d'une configuration reste à réaliser.

## 8. Preuves techniques et captures d'écran

Les captures d'écran des configurations et tests réalisés sont regroupées dans le dossier :

`07-Captures/`

Elles documentent notamment :

- Les topologies logique et physique.
- Les voisinages OSPFv2 et OSPFv3.
- Les routes IPv4 et IPv6 distantes.
- Les tests de connectivité intersites.
- Les traductions NAT/PAT des dix équipements.
- L'isolation du réseau WIFI-GUEST à Kinshasa.
- La synchronisation NTP de Lubumbashi et Goma.
- La centralisation Syslog des trois routeurs.
- Les sauvegardes et la restauration TFTP.
- Les configurations de démarrage de Lubumbashi et Goma.

Le fichier `07-Captures/README.md` présente le contenu et l'organisation de ces preuves.

## 9. Améliorations et validations restantes

Les travaux complémentaires identifiés pour poursuivre le développement de l'infrastructure AFRITECH comprennent :

- Compléter les tests de résolution DNS, notamment pour le réseau invité.
- Approfondir la validation du DHCPv6.
- Intégrer SNMP à une station de supervision pour permettre l'interrogation des équipements.
- Effectuer un test complet de restauration après perte de configuration.
- Compléter les tests détaillés de routage IPv4 et IPv6 sur les équipements terminaux.
- Poursuivre la documentation des preuves techniques et vérifier leur correspondance avec les configurations et tests réalisés.

Ces éléments constituent les axes d'amélioration du laboratoire.

## 10. Conclusion

Le projet AFRITECH a permis de mettre en œuvre et de tester plusieurs mécanismes fondamentaux d'une infrastructure réseau d'entreprise multisite :

- Segmentation des réseaux par VLAN.
- Routage inter-VLAN.
- Routage dynamique IPv4 avec OSPF.
- Routage dynamique IPv6 avec OSPFv3.
- Traduction d'adresses NAT/PAT.
- Filtrage des communications avec ACL.
- Synchronisation horaire NTP.
- Centralisation des journaux Syslog.
- Configuration SNMPv2c.
- Sauvegarde et chargement des configurations par TFTP.

Les résultats sont documentés progressivement afin de présenter un état technique transparent, vérifiable et fidèle aux travaux réalisés.

Les fonctionnalités non entièrement validées sont clairement identifiées comme des améliorations à poursuivre.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba  
**Environnement :** Cisco Packet Tracer
