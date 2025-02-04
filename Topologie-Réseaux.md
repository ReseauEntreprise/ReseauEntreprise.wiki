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
![image](https://github.com/user-attachments/assets/bb146938-8a41-42d8-bdaa-dd3770e6564f)

NEW : 

<img width="1336" alt="image" src="https://github.com/user-attachments/assets/e8e8a96a-b668-4741-8e87-bbc9bc0504ee" />


### Topologie physique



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
| FW                | XXX         | 10.0.0.254     | VPN         |
| FW                | XXX         | 10.2.X.254     | LAN         |
| SL3               | XXX         | 10.0.0.240     | LAN         |
| FW-TZ             | XXX         | 10.0.0.253     | LAN         |
| FW-TZ             | XXX         | 10.3.0.254     | LAN         |

## Adressage IP et VLANs
**IP publique** : 193.190.65.86

### Sous-réseaux
| Sous-réseau | Masque | Description  | Passerelle |
|-------------|--------|--------------|------------|
| 10.0.0.0    |     24 | Distribution | 10.0.0.254 |
| 10.1.0.0    |     24 | DMZ          | 10.1.0.254 |
| 10.2.0.0    |     16 | LAN          | 10.2.X.254 |
| 10.3.0.0    |     24 | Trusted Zone | 10.3.0.254 |    

### VLANs
| VLAN ID | Nom    | Sous-réseau  | Descritpion  |
|---------|--------|--------------|--------------|
|      10 | IT     | 10.2.10.0    | Admins       |

## Conclusion
Cette topologie réseau est conçue pour offrir une connectivité fiable et sécurisée à Bephec. Elle est scalable et peut être étendue pour répondre aux besoins futurs.
