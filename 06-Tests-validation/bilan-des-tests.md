# AFRITECH – Bilan des tests et validations

## 1. Validation du routage IPv4

Les vérifications effectuées sur les routeurs confirment :

- L'établissement des voisinages OSPF entre les trois sites.
- L'état FULL des deux voisinages OSPF de R-KINSHASA.
- L'apprentissage des réseaux distants dans la table de routage.
- La connectivité entre certaines interfaces des sites distants.

## 2. Validation du routage IPv6

Les vérifications effectuées confirment :

- L'établissement des voisinages OSPFv3 entre les routeurs.
- L'état FULL des voisinages OSPFv3 de R-KINSHASA.
- La présence des préfixes IPv6 distants dans la table de routage.
- La connectivité IPv6 vers les interfaces distantes testées.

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

Le NAT/PAT centralisé est configuré sur R-KINSHASA avec surcharge (overload). Les traductions dynamiques ont été vérifiées à l'aide de la commande `show ip nat translations`.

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

**Bilan :** Le NAT/PAT centralisé sur R-KINSHASA a été validé depuis dix équipements répartis sur les trois sites : les VLAN ADMIN, USERS et WIFI-GUEST de chaque site, ainsi que le VLAN SERVERS à Kinshasa. Les traductions dynamiques ont été vérifiées sur le routeur central.

**Limite :** 203.0.113.1 est une destination externe simulée dans Packet Tracer. Ces tests ne constituent donc pas une validation d'un accès Internet réel. Les VLAN MANAGEMENT et PRINTERS ne sont pas inclus dans ces tests.

## 5. Validation des ACL du réseau WIFI-GUEST

Les ACL du réseau WIFI-GUEST ont été testées sur les trois sites.

Les résultats confirment :

- Le blocage des communications des clients invités vers les réseaux internes.
- La séparation du réseau invité par rapport aux ressources internes.
- Le maintien des flux externes autorisés dans le cadre des tests réalisés.

À Kinshasa, le blocage vers le serveur `10.10.30.11` a été observé explicitement. L'accès à la destination externe simulée `203.0.113.1` a réussi.

Les vérifications effectuées à Lubumbashi et Goma ont également donné le résultat attendu.

**Limite :** Ces tests valident les flux vérifiés dans Packet Tracer et ne constituent pas un audit exhaustif de toutes les règles ACL.

## 6. Administration et supervision

Les opérations suivantes ont été effectuées :

- Synchronisation horaire des routeurs distants avec le service NTP central.
- Centralisation des journaux Syslog sur le serveur de Kinshasa.
- Configuration de SNMPv2c avec une communauté en lecture seule sur les trois routeurs.
- Sauvegarde des configurations des trois routeurs sur le serveur TFTP.
- Vérification de la présence des fichiers de sauvegarde sur le serveur TFTP.

**Limite :** L'intégration de SNMP à une station de supervision avec interrogation des équipements reste à réaliser.

## 7. Validation des sauvegardes et restaurations TFTP

Les opérations suivantes ont été effectuées :

- Sauvegarde des configurations des trois routeurs sur le serveur TFTP.
- Vérification de la présence des fichiers de configuration.
- Chargement de la configuration de Kinshasa avec `copy tftp: running-config`.
- Vérification de la configuration chargée.
- Sauvegarde des configurations actives dans la mémoire de démarrage avec `copy running-config startup-config`.

Le chargement de la configuration de Kinshasa a retourné un résultat positif (`[OK]`). Les configurations de démarrage des trois routeurs ont également été sauvegardées.

**Limite :** Un test complet de reprise après perte de configuration reste à réaliser.

## 8. Améliorations et validations restantes

Les travaux à poursuivre comprennent :

- Compléter les tests de résolution DNS, notamment pour le réseau invité.
- Approfondir la validation du DHCPv6.
- Intégrer SNMP à une station de supervision.
- Effectuer un test complet de restauration après perte de configuration.
- Compléter les tests détaillés de routage IPv4 et IPv6 sur les équipements terminaux.
- Ajouter les captures d'écran et les sorties de commandes comme preuves techniques complémentaires.

## 9. Conclusion

Le projet AFRITECH a permis de mettre en œuvre et de tester plusieurs mécanismes fondamentaux d'une infrastructure réseau multisite : segmentation VLAN, routage inter-VLAN, routage dynamique IPv4 et IPv6, NAT/PAT, ACL, administration réseau, supervision et sauvegarde des configurations.

Les résultats sont documentés progressivement afin de présenter un état technique transparent, vérifiable et fidèle aux travaux réalisés. Les fonctionnalités non entièrement validées sont identifiées comme des améliorations à poursuivre.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
