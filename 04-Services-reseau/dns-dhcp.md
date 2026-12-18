# AFRITECH – Services DNS et DHCP

## 1. Présentation

L'infrastructure AFRITECH utilise des services DNS et DHCP centralisés au siège de Kinshasa.

Ces services facilitent la résolution des noms et l'attribution automatique des paramètres réseau aux équipements clients.

## 2. Service DNS

**Adresse IPv4 :** `10.10.30.11`

Le service DNS permet de traduire les noms d'hôtes et les noms de domaine en adresses IP.

Il contribue notamment au fonctionnement des services internes de l'entreprise.

## 3. Service DHCP

**Adresse IPv4 :** `10.10.30.13`

Le service DHCP permet d'attribuer automatiquement aux clients :

- Une adresse IPv4.
- Un masque de sous-réseau.
- Une passerelle par défaut.
- Une adresse de serveur DNS.
- Les autres paramètres nécessaires selon les besoins du réseau.

## 4. Relais DHCP

Les sites distants utilisent un mécanisme de relais DHCP afin de transmettre les requêtes des clients vers le serveur DHCP centralisé.

Le relais permet aux clients situés dans des sous-réseaux différents de bénéficier du service DHCP central.

## 5. Architecture centralisée

| Service | Adresse IPv4 | Site |
|---|---|---|
| DNS | 10.10.30.11 | Kinshasa |
| DHCP | 10.10.30.13 | Kinshasa |

## 6. Vérifications techniques

Commandes et tests utiles :

| Vérification | Objectif |
|---|---|
| `ipconfig /all` | Examiner les paramètres réseau du client Windows |
| `ipconfig /release` | Libérer le bail DHCP |
| `ipconfig /renew` | Demander une nouvelle configuration DHCP |
| `nslookup` | Tester la résolution DNS |
| `ping` | Vérifier la connectivité vers les serveurs |

## 7. Validation

Les tests doivent permettre de vérifier :

- L'attribution automatique des adresses IPv4.
- La réception des paramètres réseau.
- La communication avec les serveurs centralisés.
- Le fonctionnement du relais DHCP sur les sites distants.
- La résolution des noms DNS.

Les résultats DNS et DHCP sont documentés séparément afin de distinguer les services effectivement validés des tests restant à effectuer.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
