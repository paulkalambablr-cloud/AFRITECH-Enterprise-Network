# AFRITECH – Services DNS et DHCP

## 1. Présentation

L'infrastructure réseau AFRITECH utilise une architecture centralisée pour les services DNS et DHCP, hébergés au siège de Kinshasa.

Ces services assurent respectivement la résolution des noms et l'attribution automatique des paramètres de configuration réseau aux équipements clients des différents sites.

L'architecture comprend trois sites :
- Kinshasa : site central
- Lubumbashi : site distant
- Goma : site distant

## 2. Architecture des services

| Service | Adresse IPv4 | Site |
|---|---|---|
| DNS | `10.10.30.11` | Kinshasa |
| DHCP | `10.10.30.13` | Kinshasa |

Le serveur DNS `10.10.30.11` participe également à la centralisation du service Syslog dans l'environnement de simulation.

## 3. Service DNS

**Adresse IPv4 :** `10.10.30.11`

Le service DNS permet d'associer des noms d'hôtes et des noms de domaine à leurs adresses IP.

Dans l'environnement AFRITECH, il est destiné à faciliter l'accès aux ressources et aux services internes à partir de noms plutôt que d'adresses IP.

Les vérifications prévues comprennent :
- La connectivité IP vers le serveur DNS.
- La disponibilité du service DNS.
- La résolution de noms à l'aide de `nslookup`.

**État de validation :** serveur identifié et service intégré à l'architecture. Les tests complets de résolution DNS restent à finaliser.

## 4. Service DHCP

**Adresse IPv4 :** `10.10.30.13`

Le serveur DHCP central permet d'attribuer automatiquement aux clients les paramètres nécessaires à leur configuration IPv4 :

- Adresse IPv4.
- Masque de sous-réseau.
- Passerelle par défaut.
- Adresse du serveur DNS.
- Autres options DHCP selon les besoins du réseau.

La centralisation du service facilite l'administration des paramètres réseau depuis le siège de Kinshasa.

**État de validation :** service DHCP central configuré. La vérification des attributions doit être documentée à partir des résultats observés sur les clients.

## 5. Relais DHCP

Les sites distants disposent de sous-réseaux différents de celui du serveur DHCP central.

Un mécanisme de relais DHCPv4 est configuré afin de transmettre les requêtes des clients vers le serveur central situé à Kinshasa.

Ce mécanisme permet aux clients des réseaux distants de solliciter le serveur DHCP sans nécessiter un serveur DHCP distinct dans chaque site.

**État de validation :** relais DHCPv4 configuré. Les résultats de validation des attributions sur les différents sous-réseaux doivent être consignés à partir des tests clients.

## 6. Vérifications techniques

| Commande | Objectif |
|---|---|
| `ipconfig /all` | Examiner la configuration IP du client et le serveur DHCP utilisé |
| `ipconfig /release` | Libérer le bail DHCP actuel |
| `ipconfig /renew` | Demander une nouvelle configuration DHCP |
| `nslookup nom_hote` | Tester la résolution DNS d'un nom |
| `nslookup nom_hote 10.10.30.11` | Interroger directement le serveur DNS AFRITECH |
| `ping 10.10.30.11` | Tester la connectivité IP vers le serveur DNS |
| `ping 10.10.30.13` | Tester la connectivité IP vers le serveur DHCP |

La réussite d'un ping confirme uniquement la connectivité IP vers l'adresse testée. Elle ne prouve pas, à elle seule, que le service DNS ou DHCP fonctionne correctement.

## 7. État de validation

| Élément | État |
|---|---|
| Serveur DNS central | Identifié dans l'architecture |
| Résolution des noms DNS | Validation complète à finaliser |
| Serveur DHCP central | Configuré |
| Relais DHCPv4 | Configuré |
| Vérification des baux sur les clients | À documenter avec les résultats des tests |
| DHCPv6 | Validation incomplète |

Les états présentés distinguent les configurations réalisées des tests dont les résultats restent à confirmer. Ils évitent de présenter comme validée une fonctionnalité qui n'a pas encore fait l'objet d'une vérification complète.

## 8. Conclusion

La centralisation des services DNS et DHCP constitue un élément important de l'architecture réseau AFRITECH.

Le serveur DNS et le serveur DHCP sont implantés au siège de Kinshasa, tandis que le relais DHCPv4 permet de prendre en charge les requêtes provenant des sous-réseaux distants.

Les validations complémentaires permettront de documenter précisément la résolution DNS, l'attribution des adresses IPv4 et le fonctionnement du service sur les trois sites.

**Projet :** AFRITECH – Enterprise Network  
**Auteur :** Paul Kalamba
