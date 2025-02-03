# Topologie du Réseau

## Introduction
Ce document décrit la topologie du réseau pour l'entreprise BEphec. Il fournit une vue d'ensemble de l'architecture du réseau, des équipements utilisés, des connexions entre les différents éléments, ainsi que des informations sur les adressages IP et les VLANs.

## Objectifs
- Fournir une vue d'ensemble de l'architecture du réseau.
- Décrire les équipements réseau et leurs rôles.
- Documenter les connexions et les liaisons entre les différents éléments du réseau.
- Identifier les adresses IP, les sous-réseaux et les VLANs utilisés.

## Architecture du Réseau

### Schéma de la Topologie
![Schéma de la topologie](lien_vers_image_schéma.png)

*Remarque : Insérez ici un schéma visuel de la topologie du réseau. Cela peut être un diagramme créé avec des outils comme Lucidchart, Draw.io, ou Visio.*

### Description des Équipements
| Équipement | Rôle | Modèle | Adresse IP | VLAN |
|------------|------|--------|------------|------|
| Routeur Principal | Connecte le réseau local à Internet | Cisco XYZ | 192.168.1.1 | N/A |
| Switch Principal | Interconnexion des équipements du réseau | HP ABC | 192.168.1.2 | VLAN 10 |
| Serveur DHCP | Attribution des adresses IP | Dell DEF | 192.168.1.10 | VLAN 10 |
| Serveur DNS | Résolution des noms de domaine | Dell GHI | 192.168.1.11 | VLAN 10 |
| Pare-feu | Filtrage du trafic réseau | Fortinet JKL | 192.168.1.3 | N/A |

### Connexions
| Équipement Source | Port Source | Équipement Destination | Port Destination | Type de Liaison |
|-------------------|-------------|------------------------|------------------|-----------------|
| Routeur Principal | Eth0 | Switch Principal | Port 1 | Fibre Optique |
| Switch Principal | Port 2 | Serveur DHCP | Eth0 | Cuivre |
| Switch Principal | Port 3 | Serveur DNS | Eth0 | Cuivre |
| Switch Principal | Port 4 | Pare-feu | Eth0 | Fibre Optique |

## Adressage IP et VLANs

### Sous-réseaux
| Sous-réseau | Masque | Plage d'adresses IP | Description |
|-------------|--------|---------------------|-------------|
| 192.168.1.0 | 255.255.255.0 | 192.168.1.1 - 192.168.1.254 | Réseau principal |
| 192.168.2.0 | 255.255.255.0 | 192.168.2.1 - 192.168.2.254 | Réseau des serveurs |
| 192.168.3.0 | 255.255.255.0 | 192.168.3.1 - 192.168.3.254 | Réseau des utilisateurs |

### VLANs
| VLAN ID | Nom | Description |
|---------|-----|-------------|
| 10 | VLAN_Admin | Réseau pour les administrateurs |
| 20 | VLAN_Utilisateurs | Réseau pour les utilisateurs standards |
| 30 | VLAN_Serveurs | Réseau pour les serveurs |

## Sécurité
- **Pare-feu** : Le pare-feu est configuré pour filtrer le trafic entrant et sortant selon les règles de sécurité définies.
- **Segmentation** : Le réseau est segmenté en VLANs pour limiter la propagation des menaces et améliorer la gestion du trafic.
- **Authentification** : L'accès au réseau est protégé par une authentification via RADIUS.

## Conclusion
Cette topologie réseau est conçue pour offrir une connectivité fiable et sécurisée à [Nom de l'organisation/du projet]. Elle est scalable et peut être étendue pour répondre aux besoins futurs.

---

*Dernière mise à jour : [Date]*