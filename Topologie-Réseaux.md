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
![image](https://github.com/user-attachments/assets/198fdee5-ee7d-4afd-818c-e8ed8ac33b18)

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
| FW-TZ             | XXX         | 10.0.0.253     | LAN         |
| FW-TZ             | XXX         | 10.0.XX.254    | VLAN        |

## Adressage IP et VLANs
**IP publique** : 193.190.65.86

### Sous-réseaux
| Sous-réseau | Masque | Description  | Passerelle |
|-------------|--------|--------------|------------|
| 10.0.0.252  |     30 | Distribution | /          |
| 10.1.0.0    |     24 | DMZ          | 10.1.0.254 |
| 10.2.0.0    |     16 | LAN          | /          |
| 10.3.0.0    |     24 | VPN          | /          |    

### VLANs
| VLAN ID | Nom    | Sous-réseau  | Passerelle    | Descritpion  |
|---------|--------|--------------|---------------|--------------|
|      10 | IT     | 10.2.10.0    | 10.2.10.254   | Admins       |
|      99 | SERVER | 10.2.99.0    | 10.2.99.254   | Trusted Zone |

## Conclusion
Cette topologie réseau est conçue pour offrir une connectivité fiable et sécurisée à Bephec. Elle est scalable et peut être étendue pour répondre aux besoins futurs.
