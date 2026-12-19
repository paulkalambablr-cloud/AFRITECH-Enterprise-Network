# AFRITECH – Administration et supervision réseau

## 1. Présentation

L'infrastructure réseau multisite AFRITECH intègre plusieurs services destinés à faciliter l'administration, la supervision et la maintenance des équipements réseau.

Les services concernés sont :

- **NTP** : synchronisation horaire des équipements.
- **Syslog** : centralisation des journaux système.
- **SNMPv2c** : protocole de gestion et de supervision réseau.
- **TFTP** : transfert, sauvegarde et restauration des configurations.

Ces services sont principalement centralisés au site de Kinshasa.

## 2. Service NTP – Synchronisation horaire

### 2.1 Architecture

Le routeur central de Kinshasa est configuré comme référence horaire pour les équipements des sites distants.

La commande utilisée est :

```cisco
ntp master 3
```

Les routeurs de Lubumbashi et de Goma utilisent le service NTP central pour synchroniser leurs horloges.

### 2.2 Validation

Les vérifications réalisées ont permis de confirmer la synchronisation NTP des deux routeurs distants.

Les résultats sont documentés par les captures :

- `AFRITECH-NTP-LUB-SYNCHRONISATION.png`
- `AFRITECH-NTP-GOMA-SYNCHRONISATION.png`

**État : synchronisation NTP validée sur les deux sites distants.**

## 3. Service Syslog – Centralisation des journaux

### 3.1 Architecture

Le serveur Syslog central est hébergé à Kinshasa.

| Élément | Adresse IPv4 |
|---|---|
| Serveur Syslog | `10.10.30.11` |

Les trois routeurs transmettent leurs journaux au serveur central.

La configuration utilise notamment :

```cisco
logging trap debugging
```

Cette valeur a été retenue dans l'environnement Packet Tracer, car le niveau `informational` n'était pas accepté par l'IOS simulé utilisé.

### 3.2 Validation

Des journaux provenant des trois routeurs ont été observés sur le serveur Syslog central.

La capture correspondante est :

- `AFRITECH-SYSLOG-3-ROUTEURS.png`

**État : centralisation des journaux des trois routeurs validée dans Packet Tracer.**

## 4. Service SNMPv2c – Gestion réseau

### 4.1 Configuration

Le protocole SNMPv2c est configuré sur les trois routeurs AFRITECH.

La commande utilisée est :

```cisco
snmp-server community AFRITECH-MON RO
```

La communauté est configurée en lecture seule (`RO`).

### 4.2 État de validation

La configuration SNMPv2c a été effectuée sur les trois routeurs.

Cependant, les opérations suivantes ne sont pas encore validées :

- Interrogation des équipements depuis une station de supervision.
- Collecte effective des informations SNMP.
- Réception et vérification des traps SNMP.

**État : SNMPv2c configuré sur les trois routeurs, intégration à une station de supervision restant à valider.**

## 5. Service TFTP – Sauvegarde et restauration

### 5.1 Architecture

Le serveur TFTP central est situé à Kinshasa, dans le VLAN 30 – SERVERS.

| Élément | Adresse IPv4 |
|---|---|
| Serveur TFTP | `10.10.30.14` |

Il permet le transfert des fichiers de configuration des équipements réseau.

### 5.2 Sauvegardes réalisées

Les trois fichiers suivants sont présents sur le serveur TFTP :

| Équipement | Fichier |
|---|---|
| Routeur Kinshasa | `R0-KINSHASA-config.cfg` |
| Routeur Lubumbashi | `R1-LUBUMBASHI-config.cfg` |
| Routeur Goma | `R2-GOMA-config.cfg` |

### 5.3 Vérifications effectuées

Les opérations suivantes ont été réalisées :

1. Vérification de la connectivité IP avec le serveur TFTP.
2. Transfert des configurations des trois routeurs.
3. Vérification de la présence des trois fichiers sur le serveur.
4. Chargement du fichier de configuration de Kinshasa avec `copy tftp: running-config`.
5. Vérification de la configuration chargée.
6. Sauvegarde des configurations actives dans la mémoire de démarrage des trois routeurs avec `copy running-config startup-config`.

### 5.4 Test de restauration

La restauration de la configuration de Kinshasa a été effectuée avec succès.

Commande utilisée :

```cisco
copy tftp: running-config
```

Le chargement du fichier `R0-KINSHASA-config.cfg` depuis le serveur `10.10.30.14` a retourné :

```text
[OK - 3726 bytes]
```

La configuration chargée a ensuite été examinée et sauvegardée.

Les configurations de démarrage des trois routeurs ont également été enregistrées.

### 5.5 Limite du test

Aucun effacement volontaire d'une configuration suivi d'une restauration complète après perte n'a été réalisé.

Le test effectué valide le transfert et le chargement du fichier de configuration, mais ne constitue pas encore un test complet de reprise après sinistre.

**État : sauvegardes des trois routeurs validées ; chargement TFTP testé sur Kinshasa.**

## 6. Commandes de vérification

| Commande | Utilité |
|---|---|
| `show clock` | Vérifier l'horloge |
| `show ntp status` | Vérifier l'état NTP |
| `show ntp associations` | Examiner les associations NTP |
| `show logging` | Examiner les paramètres Syslog |
| `show running-config` | Examiner la configuration active |
| `show startup-config` | Examiner la configuration de démarrage |
| `show snmp` | Examiner les informations SNMP disponibles |

## 7. Synthèse des validations

| Service | État | Observations |
|---|---|---|
| NTP | Validé | Synchronisation des routeurs distants |
| Syslog | Validé | Journaux des trois routeurs observés |
| SNMPv2c | Configuré | Interrogation depuis une station non validée |
| TFTP | Validé partiellement | Trois sauvegardes et chargement testé sur Kinshasa |

## 8. Captures et preuves

Les preuves visuelles des opérations sont disponibles dans le dossier `07-Captures/`.

Elles comprennent notamment :

- La synchronisation NTP de Lubumbashi et Goma.
- La réception Syslog des trois routeurs.
- Les sauvegardes TFTP des trois configurations.
- Le chargement TFTP de la configuration de Kinshasa.
- Les configurations de démarrage des routeurs distants.

## 9. Conclusion

Les services NTP, Syslog et TFTP ont fait l'objet de vérifications pratiques dans l'environnement Cisco Packet Tracer.

SNMPv2c est configuré sur les trois routeurs, mais son intégration à une station de supervision reste à réaliser.

Ces mécanismes contribuent à l'administration, à la traçabilité et à la maintenance de l'infrastructure réseau AFRITECH.

**Projet :** AFRITECH – Enterprise Network  
**Environnement :** Cisco Packet Tracer  
**Auteur :** Paul Kalamba
