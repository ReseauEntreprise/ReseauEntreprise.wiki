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
![image](https://github.com/user-attachments/assets/f51a6178-c340-4103-80fd-99b62e4714f8)

### Description des Équipements

| Quantité | Équipement     | 
|----------|----------------|
|        2 | Switch Layer 2 | 
|        2 | Switch Layer 3 | 
|        1 | Routeur        | 
|        4 | Serveurs       | 

### Connexions
| Équipement Source | Port Source | IP source      | Description |
|-------------------|-------------|----------------|-------------|
| FW                | XXX         | 192.190.65.86  | Internet    |
| FW                | XXX         | 10.0.0.239     | DMZ         |
| FW                | XXX         | 10.0.0.254     | LAN         |
| FW-LAN            | XXX         | 10.0.0.253     | LAN         |
| FW-LAN            | XXX         | 192.168.XX.254 | VLAN        |

## Adressage IP et VLANs
**IP publique** : 193.190.65.86

### Sous-réseaux
| Sous-réseau | Masque | Description | Passerelle |
|-------------|--------|-------------|------------|
| 10.0.0.238  |     28 | DMZ         | 10.0.0.239 |
| 10.0.0.252  |     30 | Inter-FW    | 10.0.0.254 |
| X.X.X.X     |     XX | VPN         |          X |
| 192.168.0.0 |     16 | LAN         |          X |         

### VLANs
| VLAN ID | Nom    | Sous-réseau  | Passerelle    | Descritpion  |
|---------|--------|--------------|---------------|--------------|
|      10 | IT     | 192.168.10.0 | 192.168.10.254| Admins       |
|      99 | SERVER | 192.168.99.0 | 192.168.99.254| Trusted Zone |

## Conclusion
Cette topologie réseau est conçue pour offrir une connectivité fiable et sécurisée à Bephec. Elle est scalable et peut être étendue pour répondre aux besoins futurs.
