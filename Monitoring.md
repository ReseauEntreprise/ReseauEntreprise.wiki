# Documentation - Mise en place du Monitoring avec Zabbix
## Introduction
Le but de cette documentation est de **mettre en place un système de monitoring** efficace au sein de notre infrastructure réseau et serveur. Nous allons utiliser **Zabbix** pour surveiller les performances de nos équipements, détecter les anomalies et améliorer la fiabilité du réseau.
### **Objectifs du monitoring**
- **Superviser les serveurs et les équipements réseau** pour détecter les problèmes rapidement.  
- **Collecter et analyser les logs** des services critiques (Active Directory, Proxmox, Serveur Web).
##  **1. Préparation et Architecture du Monitoring**
### **1.1. Choix de l’outil**
Nous avons décidé d’utiliser **Zabbix**, qui est une solution open-source permettant de :
-	Superviser **serveurs, équipements réseau, applications**
-	Supporter **SNMP, agents, logs, base de données**  

**Alternative considérée** : **LibreNMS**, qui est plus simple pour surveiller du matériel réseau Cisco, mais moins flexible pour les serveurs.
## Installation de OpenVPN et connexion
### Installation de OpenVPN
Avant de pouvoir accéder à notre infrastructure et installer Zabbix, nous devons **installer et configurer OpenVPN** pour établir une connexion sécurisée au réseau
1.	**Télécharger et installer OpenVPN**
    - Sous Windows : [Télécharger OpenVPN](https://openvpn.net/community-downloads/)
    - Sous Linux :     
    ```bash
    sudo apt update && sudo apt install openvpn -y
    ```

    - Sous macOS :
     ```bash
     brew install openvpn
     ```
2.	**Se connecter à son profil VPN**
   - Ouvrir OpenVPN et importer le fichier de configuration (.ovpn) fourni.
   - Cliquer sur **Connexion**.
3.	**Entrer les identifiants de connexion**
   - Saisir le **nom d'utilisateur** et le **mot de passe** fournis.
   - Une fois connecté, vérifier que l’adresse IP est bien attribuée au réseau VPN.
![image](https://github.com/user-attachments/assets/00e0020d-fa3f-4ee5-b561-e1b17b12bc90)
## Installation de Debian et Zabbix
### Installation de Debian
Avant d’installer Zabbix, nous devons préparer un serveur sous Debian.
1. **Télécharger Ubuntu**
- [Téléchargement officiel de Ubuntu](https://ubuntu.com/download)
- Choisir une version stable adaptée (ex : Ubuntu 22.04 LTS)
2. **Installer Ubuntu sur une VM**
- Configuration basique : choisir les paquets essentiels
- Mise à jour des paquets :
     ```bash
     sudo apt update && sudo apt upgrade -y
     ```
### Installation de Zabbix
Une fois Ubuntu installé, nous pouvons télécharger et installer Zabbix.
1.	**Télécharger Zabbix**
   - Aller sur le site officiel : [Téléchargement Zabbix](https://www.zabbix.com/download)
   - Choisir la version compatible avec Ubuntu
2. **Installation des paquets Zabbix**
   - Commandes d’installation :
     ```bash
     sudo apt update
     sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-agent -y
     ```


