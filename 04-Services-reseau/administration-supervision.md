# AFRITECH – Administration et supervision réseau

## 1. Présentation

L'infrastructure AFRITECH intègre plusieurs services destinés à faciliter l'administration, la supervision et la maintenance des équipements réseau.

Les services documentés sont :
- NTP : synchronisation horaire.
- Syslog : centralisation des journaux.
- SNMPv2c : protocole de supervision réseau.
- TFTP : transfert et sauvegarde des configurations.

## 2. Service NTP

Le serveur NTP principal est situé à Kinshasa.

Le routeur central est configuré comme référence horaire avec la commande :

`ntp master 3`

Les routeurs des sites distants utilisent le service NTP central pour synchroniser leurs horloges.

**Validation :** la synchronisation NTP des routeurs distants a été vérifiée.

## 3. Service Syslog

Le serveur Syslog central est hébergé à Kinshasa.

**Adresse IPv4 :** `10.10.30.11`

Les trois routeurs transmettent leurs journaux au serveur central.

La configuration utilise notamment :

`logging trap debugging`

Cette valeur a été retenue dans l'environnement Packet Tracer, car le niveau `informational` n'était pas accepté par l'IOS simulé utilisé.

**Validation :** des journaux provenant des trois routeurs ont été observés sur le serveur Packet Tracer.

## 4. Service SNMPv2c

Le protocole SNMPv2c est configuré sur les trois routeurs.

Commande utilisée :

`snmp-server community AFRITECH-MON RO`

Cette communauté est configurée en lecture seule.

**État :** configuration effectuée sur les trois routeurs. L'interrogation depuis une station de supervision et la réception des traps ne sont pas encore documentées comme validées.

## 5. Service TFTP

Le serveur TFTP central est situé à Kinshasa.

**Adresse IPv4 :** `10.10.30.14`

Il est utilisé pour transférer et sauvegarder les configurations des routeurs.

Les trois fichiers de sauvegarde présents sur le serveur sont :

| Équipement | Fichier |
|---|---|
| Routeur Kinshasa | `R0-KINSHASA-config.cfg` |
| Routeur Lubumbashi | `R1-LUBUMBASHI-config.cfg` |
| Routeur Goma | `R2-GOMA-config.cfg` |

### Vérifications effectuées

- Connectivité IP avec le serveur TFTP.
- Transfert des configurations des trois routeurs.
- Présence des trois fichiers dans la liste du serveur.
- Chargement du fichier de configuration de Kinshasa avec `copy tftp: running-config`.
- Vérification de la configuration chargée.
- Sauvegarde de la configuration active avec `copy running-config startup-config`.

Le chargement de la configuration de Kinshasa a été effectué avec succès.

**Limite :** aucun effacement volontaire d'une configuration suivie d'une restauration complète après perte n'a été réalisé. Il ne s'agit donc pas encore d'un test complet de reprise après sinistre.

## 6. Commandes de vérification

| Commande | Utilité |
|---|---|
| `show clock` | Vérifier l'horloge |
| `show ntp status` | Vérifier l'état NTP |
| `show ntp associations` | Examiner les associations NTP |
| `show logging` | Examiner les paramètres Syslog |
| `show running-config` | Examiner la configuration active |
| `show startup-config` | Examiner la configuration sauvegardée |
| `show snmp` | Examiner les informations SNMP disponibles |

## 7. Bilan

Les services NTP, Syslog et TFTP ont fait l'objet de vérifications pratiques documentées.

SNMPv2c est configuré sur les trois routeurs, mais son intégration à une station de supervision reste à valider.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
