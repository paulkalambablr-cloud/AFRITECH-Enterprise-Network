# AFRITECH – Bilan des tests et validations

## 1. Objectif

Ce document présente les principaux tests réalisés dans le cadre du projet AFRITECH – Infrastructure réseau d'entreprise multisite.

Il distingue les fonctionnalités validées, celles configurées mais dont la validation reste incomplète, et les améliorations à poursuivre.

## 2. Tests de connectivité

| Test | Résultat |
|---|---|
| Connectivité entre les sites | Testée |
| Connectivité Internet depuis Kinshasa | Validée |
| Connectivité Internet depuis Lubumbashi | Validée |
| Connectivité Internet depuis Goma | Validée |
| Routage inter-VLAN | Testé dans les laboratoires |

## 3. Tests de sécurité

| Fonctionnalité | Résultat |
|---|---|
| ACL IPv4 du réseau invité | Configurées et testées sur les trois sites |
| ACL IPv6 du réseau invité | Configurées et testées sur les trois sites |
| Restriction des communications invitées | Testée |

### Validation des ACL du réseau WIFI-GUEST

Les ACL du réseau WIFI-GUEST ont été testées sur les trois sites. Les essais confirment le blocage des communications des clients invités vers les réseaux internes. À Kinshasa, le blocage vers le serveur 10.10.30.11 a été observé explicitement, tandis que l'accès à la destination externe simulée 203.0.113.1 a réussi. Les vérifications réalisées à Lubumbashi et Goma ont également donné le résultat attendu.

**Limite :** les tests concernent les flux vérifiés dans le laboratoire Packet Tracer et ne constituent pas un audit exhaustif de toutes les règles ni une validation d'un accès Internet réel.

## 4. Tests des services réseau

| Service | Résultat |
|---|---|
| DNS centralisé | Configuré ; validation de la résolution DNS des invités à compléter |
| DHCP centralisé | Configuré |
| Relais DHCP IPv4 | Configuré |
| DHCPv6 | Validation complète à poursuivre |
| NTP | Synchronisation des routeurs distants validée |
| Syslog | Journaux des trois routeurs reçus sur le serveur central |
| SNMPv2c | Configuré sur les trois routeurs ; interrogation depuis une station de supervision à valider |
| TFTP | Transfert et sauvegarde des configurations validés |

## 5. Tests de sauvegarde et restauration

Le serveur TFTP central utilise l'adresse IPv4 suivante :

`10.10.30.14`

Les trois fichiers de configuration suivants sont présents sur le serveur :

- `R0-KINSHASA-config.cfg`
- `R1-LUBUMBASHI-config.cfg`
- `R2-GOMA-config.cfg`

### Opérations effectuées

- Sauvegarde des configurations des trois routeurs.
- Vérification de la présence des fichiers sur le serveur TFTP.
- Chargement de la configuration de Kinshasa avec `copy tftp: running-config`.
- Vérification de la configuration chargée.
- Sauvegarde des configurations actives dans la mémoire de démarrage avec `copy running-config startup-config`.

Le chargement de la configuration de Kinshasa a retourné un résultat positif (`[OK]`).

Un test complet de reprise après perte de configuration reste à réaliser.

## 6. Administration et supervision

Les opérations suivantes ont été effectuées :

- Synchronisation horaire des routeurs distants.
- Centralisation des journaux Syslog.
- Configuration de la communauté SNMPv2c en lecture seule.
- Sauvegarde des configurations sur le serveur TFTP.

L'intégration de SNMP à une station de supervision reste une amélioration à réaliser.

## 7. Améliorations et validations restantes

Les travaux à poursuivre comprennent :

- Compléter les tests de résolution DNS, notamment pour le réseau invité.
- Approfondir la validation du DHCPv6.
- Intégrer SNMP à une station de supervision.
- Effectuer un test complet de restauration après perte de configuration.
- Ajouter les captures d'écran et les sorties de commandes comme preuves techniques.
- Compléter les tests détaillés de routage IPv4 et IPv6.

## 8. Conclusion

Le projet AFRITECH a permis de mettre en œuvre et de tester plusieurs mécanismes fondamentaux d'une infrastructure réseau multisite.

Les résultats sont documentés progressivement afin de présenter un état technique transparent, vérifiable et fidèle aux travaux réalisés.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba

## Validation NAT/PAT

| Test | Résultat | État |
|---|---|---|
| Site | VLAN | Équipement testé | Adresse IP locale | Destination externe simulée | Adresse NAT globale | Résultat |
|---|---|---|---|---|---|---|
| Kinshasa | 10 – ADMIN | PC ADMIN | 10.10.10.100 | 203.0.113.1 | 200.10.10.1 | Validé |
| Kinshasa | 30 – SERVERS | Serveur | 10.10.30.11 | 203.0.113.1 | 200.10.10.1 | Validé |
| Kinshasa | 60 – USERS | PC USERS | 10.10.60.104 | 203.0.113.1 | 200.10.10.1 | Validé |
| Kinshasa | 120 – WIFI-GUEST | Client Wi-Fi | 10.10.120.100 | 203.0.113.1 | 200.10.10.1 | Validé |
| Lubumbashi | 10 – ADMIN | PC ADMIN | 10.20.10.100 | 203.0.113.1 | 200.10.10.1 | Validé |
| Lubumbashi | 60 – USERS | PC USERS | 10.20.60.100 | 203.0.113.1 | 200.10.10.1 | Validé |
| Lubumbashi | 120 – WIFI-GUEST | Client Wi-Fi | 10.20.120.100 | 203.0.113.1 | 200.10.10.1 | Validé |
| Goma | 10 – ADMIN | PC ADMIN | 10.30.10.100 | 203.0.113.1 | 200.10.10.1 | Validé |
| Goma | 60 – USERS | PC USERS | 10.30.60.100 | 203.0.113.1 | 200.10.10.1 | Validé |
| Goma | 120 – WIFI-GUEST | Client Wi-Fi | 10.30.120.100 | 203.0.113.1 | 200.10.10.1 | Validé |

**Bilan :** Le NAT/PAT centralisé sur R-KINSHASA a été validé depuis dix équipements répartis sur les trois sites : les VLAN ADMIN, USERS et WIFI-GUEST de chaque site, ainsi que le VLAN SERVERS à Kinshasa. Les traductions dynamiques ont été vérifiées sur le routeur central. Les tests utilisent 203.0.113.1 comme destination externe simulée et ne constituent donc pas une validation d'un accès Internet réel. Les VLAN MANAGEMENT et PRINTERS ne sont pas inclus dans ces tests.
