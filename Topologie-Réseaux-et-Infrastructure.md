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
![image](https://github.com/user-attachments/assets/55c47699-26d8-4fad-9c4a-28fdad3a9acf)

![image](https://github.com/user-attachments/assets/1f1b567f-5e0b-42d0-bd06-bdf8453f5d1b)



### Topologie physique



### Description des Équipements

| Quantité | Équipement     | 
|----------|----------------|
|        2 | Switch Layer 2 | 
|        2 | Switch Layer 3 | 
|        1 | Routeur        | 
|        4 | Serveurs       | 

### Plan d'adressage général

| Zone | Sous-réseau | Masque | Passerelle | Usage |
|------|-------------|---------|------------|--------|
| Internet | 193.190.65.86 | /29 | - | Accès WAN |
| DMZ | 10.1.0.0 | /24 | 10.1.0.254 | Services exposés |
| LAN (Trusted) | 10.3.0.0 | /24 | 10.3.0.254 | Serveurs internes |
| LAN (IT) | 10.2.10.0 | /24 | 10.2.10.254 | Postes IT |
| LAN (Employés) | 10.2.20.0 | /24 | 10.2.20.254 | Postes employés|
| VPN | 172.16.x.x| /24 | 172.16.x.254| Accès distant |
| Core 1 | 10.99.1.252 | /30| xx.xx.x.xx| Point à point entre firewall et réseau interne |
| Core 2 | 10.99.2.252 | /30 | xx.xx.xx.xx | Point à point entre firewall de la trusted zone et le switch L3 |

### Distribution des services par serveur Proxmox

| Serveur | IP | Services hébergés | Rôle |
|---------|----|--------------------|------|
| Proxmox 1 | 10.1.0.1 | DNS (.11), Web (.22), Reverse Proxy (.21), Proxy (.31) | Services exposés DMZ |
| Proxmox 2 | 10.2.0.1 | Postes de travail IT | Zone utilisateurs |
| Proxmox 3 | 10.3.0.1 | AD (.11), LibreNAS (.31), DB (.21), Syslog (.51) | Services critiques |

### Configuration Firewall et Routage

| Équipement | Interface | IP | Zone |
|------------|-----------|----|----|
| FW | WAN | 193.190.65.86/vpn (172.16.x.x) | Internet |
| FW | DMZ | 10.1.0.254 | DMZ |
| FW | LAN | 10.2.x.254 | Réseaux internes |
| FW-TZ | LAN | 10.3.0.253 | Trusted Zone |

### VLANs configurés

| VLAN ID | Nom | Sous-réseau | Description |
|---------|-----|-------------|-------------|
| 10 | IT | 10.2.10.0/24 | Administration et IT |
| 99 | SERVER | 10.2.99.0/24 | Services critiques |

### Composants réseau Core

| Composant | Network IP | Rôle |
|-----------|----|----|
| SL3 | 10.2.10.254/24 (ip) | acces ssh |
| Core 1 | 10.99.1.252/30 | Primary Core |
| Core 2 | 10.99.2.252/30 | Secondary Core |
| PfSense | 193.190.65.86 ou 172.16.x.x (vpn) | Firewall principal |


## Mesures de sécurité pour proxmox

### 1. Sécurisation du protocole ARP
Le protocole ARP est sensible aux attaques ARP Spoofing, où un attaquant peut falsifier les correspondances entre adresses IP et MAC pour intercepter ou rediriger le trafic. Pour sécuriser l’utilisation d’ARP voici les mesures recommandées :

Entrées ARP statiques : Configurez des entrées ARP statiques pour les serveurs afin de garantir une correspondance correcte et immuable entre les adresses IP et MAC.

Ajoutez les lignes suivantes dans /etc/network/interfaces: ```post-up ip neighbor add <IP SERVER> lladdr <MAC ADDRESS SERVER> dev vmbr0```

### 2. Spanning Tree Protocol (STP)

Le Spanning Tree Protocol (STP) est désactivé par défaut afin d'éviter les boucles réseau, ce qui est une bonne pratique dans des environnements simples. Cependant, si des configurations réseau plus complexes sont mises en place, avec plusieurs bridges interconnectés, le risque de boucles pourrait augmenter. Dans ce cas :

Réactivation de STP si nécessaire : Si le réseau évolue pour inclure plusieurs bridges, il est recommandé de réactiver STP pour prévenir les boucles réseau et garantir la stabilité de l’infrastructure.

Ajoutez les lignes suivantes dans /etc/network/interfaces: ```bridge-stp off```

### 3. Gestion des VLANs et Isolation

L'utilisation des VLANs pour segmenter le réseau renforce l'isolation et limite l'impact des attaques. Pour améliorer cette isolation :

Règles de pare-feu : Appliquez des règles de pare-feu sur pfSense pour contrôler le trafic entre les VLANs et éviter les communications non autorisées.

Configuration VLAN sur le bridge : Assurez-vous que le bridge est VLAN-aware pour gérer correctement les VLANs.

Ajoutez les lignes suivantes dans /etc/network/interfaces :
```
    bridge-vlan-aware yes
    bridge-vids 2-4094
```

## Justification des choix et problématiques rencontrées

### 1. Problème avec WireGuard
- WireGuard cessait de fonctionner de manière imprévisible, sans raison apparente.  
- Un redémarrage systématique de **pfSense** était nécessaire pour rétablir la connexion.  
- **Décision** : Passage à **OpenVPN** avec **4 tunnels** distincts selon les rôles, appliquant un **principe de moindre privilège**.

### 2. Obsolescence des équipements Cisco IOS
- Version dépréciée de **Cisco IOS**, ne prenant plus en charge les mises à jour récentes.  
- Incompatibilité avec les protocoles modernes, rendant certaines fonctionnalités obsolètes.

### 3. Problèmes liés à SSH
- Obligation d’utiliser des **algorithmes obsolètes et vulnérables**.  
- Risques accrus liés au chiffrement faible et aux failles connues.  
- Incompatibilité avec les standards actuels, rendant les connexions instables.

### 4. Incompatibilité avec OSPF
- Version d'OSPF trop ancienne, causant une incompatibilité avec les équipements récents.  
- Impossible de le déployer correctement dans l'infrastructure.

### 5. Décision avec M. Schalkwijk
- OSPF était une bonne initiative, mais la version obsolète empêchait son bon fonctionnement.  
- **Décision** : Abandon d'OSPF au profit d'un **routage basé sur des routes statiques**, garantissant stabilité et compatibilité.

---

## Configuration des interfaces 

### 1. Proxmox - Infrastructure réseau
- **vmbr0** : Interface **trusted**, dédiée à la gestion de Proxmox (**Management**).  
- **vmbr1** : Interface **WAN**, connectée à l'extérieur.  
- **vmbr2** : Interface **logique VLAN AWARE**, partagée entre Proxmox et le firewall trusted (**LAN**).  

### 2. Backup
- Un **switch dédié aux backups** est connecté à la dernière interface de chaque serveur.  
- Permet un accès direct pour la sauvegarde et la restauration en cas de besoin.

---

## Pas mis en place mais prévu
- **Segmentation de la DMZ en VLAN** :  
  - Planifiée mais **non mise en œuvre**, car trop risqué ce **vendredi matin**, juste avant la finalisation et la présentation.  
  - Crainte de **perturber l'accès des membres** et d'impacter la stabilité générale.  



## Conclusion
Cette topologie réseau est conçue pour offrir une connectivité fiable et sécurisée à Bephec. Elle est scalable et peut être étendue pour répondre aux besoins futurs.
