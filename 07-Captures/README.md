# Captures et preuves de validation — AFRITECH

Ce dossier regroupe les captures d'écran illustrant la conception, la configuration et les tests de validation de l'infrastructure réseau multi-sites AFRITECH.

Les preuves sont organisées par domaine technique afin de faciliter leur consultation.

## 1. Architecture réseau

- `AFRITECH-topologie-logique.png` — Vue logique de l'infrastructure.
- `AFRITECH-topologie-physique.png` — Vue physique et interconnexion des équipements.

## 2. Routage dynamique OSPF

### IPv4 — OSPFv2
- `AFRITECH-OSPF-voisinages.png` — Établissement des voisinages OSPF.
- `AFRITECH-OSPF-routes-distantes.png` — Apprentissage des routes distantes.

### IPv6 — OSPFv3
- `AFRITECH-OSPFv3-voisinages.png` — Établissement des voisinages OSPFv3.
- `AFRITECH-OSPFv3-routes-distantes.png` — Apprentissage des routes IPv6 distantes.

## 3. Tests de connectivité inter-sites

- `AFRITECH-tests-connectivite-inter-sites.png` — Vérification de la connectivité IPv4 et IPv6 entre les sites.

## 4. NAT/PAT — Traduction d'adresses

Les captures suivantes illustrent les traductions d'adresses privées vers l'adresse publique de sortie `200.10.10.1`.

- `AFRITECH-NAT-PAT-traductions.png` — Premières traductions NAT/PAT des réseaux ADMIN.
- `AFRITECH-NAT-PAT-KIN-USERS.png` — Réseau USERS de Kinshasa.
- `AFRITECH-NAT-PAT-LUB-USERS.png` — Réseau USERS de Lubumbashi.
- `AFRITECH-NAT-PAT-GOMA-USERS.png` — Réseau USERS de Goma.
- `AFRITECH-NAT-PAT-KIN-SERVERS.png` — Réseau SERVERS de Kinshasa.
- `AFRITECH-NAT-PAT-KIN-GUEST.png` — Réseau WIFI-GUEST de Kinshasa.
- `AFRITECH-NAT-PAT-LUB-GUEST.png` — Réseau WIFI-GUEST de Lubumbashi.
- `AFRITECH-NAT-PAT-GOMA-GUEST.png` — Réseau WIFI-GUEST de Goma.

Les tests documentés couvrent dix terminaux répartis sur les trois sites. La destination externe utilisée est un réseau de test simulé dans Packet Tracer.

## 5. Sécurité — ACL et isolation des invités

- `AFRITECH-ACL-KIN-GUEST-ISOLATION.png` — Vérification du blocage de l'accès aux ressources internes et de l'accès à la destination externe depuis le réseau invité de Kinshasa.

Les règles ACL des réseaux invités ont également été testées sur les sites de Lubumbashi et Goma.

## 6. Synchronisation horaire — NTP

- `AFRITECH-NTP-LUB-SYNCHRONISATION.png` — Vérification de la synchronisation NTP de Lubumbashi.
- `AFRITECH-NTP-GOMA-SYNCHRONISATION.png` — Vérification de la synchronisation NTP de Goma.

Kinshasa assure le rôle de référence horaire central.

## 7. Centralisation des journaux — Syslog

- `AFRITECH-SYSLOG-3-ROUTEURS.png` — Réception des journaux des trois routeurs sur le serveur Syslog central.

## 8. Sauvegarde et restauration — TFTP

- `AFRITECH-TFTP-3-SAUVEGARDES.png` — Présence des sauvegardes des trois routeurs sur le serveur TFTP.
- `AFRITECH-TFTP-RESTAURATION-KIN.png` — Chargement réussi de la configuration de Kinshasa depuis le serveur TFTP.

## 9. Configurations de démarrage

- `AFRITECH-STARTUP-CONFIG-LUB.png` — Vérification de la configuration de démarrage de Lubumbashi.
- `AFRITECH-STARTUP-CONFIG-GOMA.png` — Vérification de la configuration de démarrage de Goma.

## Conclusion

Ces captures constituent des éléments de preuve des configurations et tests réalisés dans le laboratoire AFRITECH.

Elles illustrent notamment le routage IPv4/IPv6, la traduction NAT/PAT, le filtrage ACL, la synchronisation NTP, la centralisation Syslog ainsi que la sauvegarde et la restauration des configurations réseau.

**Environnement :** Cisco Packet Tracer — Infrastructure réseau d'entreprise multi-sites.
