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
![image](https://github.com/user-attachments/assets/fb5a4cac-51ca-40dd-9576-b293b01c5773)

### Description des Équipements

| Quantité | Équipement | 
|----------|------------|
| 2 | Switch Layer 2 | 
| 2 | Switch Layer 3 | 
| 1 | Routeur | 
| 4 | Serveurs | 

### Connexions
| Équipement Source | Port Source | Équipement Destination | Port Destination | Type de Liaison |
|-------------------|-------------|------------------------|------------------|-----------------|
| Routeur Principal | XXX | XXX | XXX | XXX |
| SL2 n°1 | XXX | XXX | XXX | XXX |
| SL2 n°2 | XXX | XXX | XXX | XXX |
| SL3 n°1 | XXX | XXX | XXX | XXX |
| SL3 n°2 | XXX | XXX | XXX | XXX |

## Adressage IP et VLANs
**IP publique** : 193.190.65.85/29

### Sous-réseaux
| Sous-réseau | Masque | Plage d'adresses IP | Description |
|-------------|--------|---------------------|-------------|

### VLANs
| VLAN ID | Nom | Description |
|---------|-----|-------------|

## Conclusion
Cette topologie réseau est conçue pour offrir une connectivité fiable et sécurisée à Bephec. Elle est scalable et peut être étendue pour répondre aux besoins futurs.

---

*Dernière mise à jour*