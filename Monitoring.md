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
## Installation de Debian
### Installation de Debian
Avant d’installer Zabbix, nous devons préparer un serveur sous Debian.
1. **Télécharger Ubuntu**
- [Téléchargement officiel de Ubuntu](https://ubuntu.com/download)  

- Choisir une version stable adaptée (ex : Ubuntu 24.04 LTS)
2. **Installer Ubuntu sur une VM**
- Configuration basique : choisir les paquets essentiels
- Mise à jour des paquets :
     ```bash
     sudo apt update && sudo apt upgrade -y
     ```
## Connexion à Proxmox et création de la VM Ubuntu Server
### Connexion à Proxmox
1. **Ouvrir un navigateur et entrer l'adresse IP de Proxmox** : `https://10.99.2.254`
![image](https://github.com/user-attachments/assets/44dcff9c-8669-4b24-90ac-1d8b93a81643)

2. **Entrer les identifiants** :
   - **Username**
   - **Mot de passe**  
![image](https://github.com/user-attachments/assets/11b56373-82c6-44f3-bc52-120b18948d83)

### Création d'une VM sous Proxmox
1. **Importer Ubuntu Server 24.04 LTS** dans Proxmox.
![Capture_decran_2025-02-05_144246](https://github.com/user-attachments/assets/a55f6d57-e3a3-4b9f-b3ef-63d3be1731a8)
![Capture_decran_2025-02-05_144133](https://github.com/user-attachments/assets/95defdb0-d78a-4e49-8d50-62c3e6e842fe)

2. **Créer une nouvelle VM** avec les paramètres suivants :
   - **Port** : 121
   - **Taille du disque** : 50 Go
   - **Stockage** : HDD Thin Pool
   - **Mémoire RAM** : 4096 Mo (4 Go)
   - **Bridge réseau** : `vmbr1`  
![Capture_decran_2025-02-05_152635](https://github.com/user-attachments/assets/c369c4a4-346f-41eb-b8ae-1eb9e57852d8)  
![Capture_decran_2025-02-05_152836](https://github.com/user-attachments/assets/b20927dd-a0bc-4e98-8f36-3404c6da18ff)

## Installation de Ubuntu Server 24.04 LTS
### Étapes de l’installation
1. **Choisir la langue** et la **langue du clavier**.
![image](https://github.com/user-attachments/assets/1b556f74-cf9c-4b06-a2bd-daa58d34d0a7)

2. **Sélectionner le type de serveur** : `Ubuntu Server` et cocher **"Search for third-party drivers"**.
![image](https://github.com/user-attachments/assets/ac880512-a9b5-4393-b325-22dc7270f7bd)

3. **Configuration réseau** :
   - **Masque de sous-réseau** : `10.3.0.0/24`
   - **Adresse IP** : `10.3.0.31`
   - **Serveur DNS** : `10.3.0.11`
   - **Passerelle par défaut** : `10.3.0.254`
   - **Domaine** : `Bephec.org`
4. **Ne pas configurer de proxy**.
5. **Choisir le bon stockage** et valider.
6. **Définir un nom de serveur, un nom d’utilisateur et un mot de passe**.

![Capture_decran_2025-02-05_152836](https://github.com/user-attachments/assets/a5e8086a-2feb-4912-ad21-61e6271fa71e)

7. **Passer l’étape "Skip for now"**.
![image](https://github.com/user-attachments/assets/f7ed1d3e-2b53-413c-9808-7f72ad41b8d1)

8. **Configuration SSH** :
   - Cocher **"Install SSH server"**.
   - Cocher **"Allow password authentication over SSH"**.
![image](https://github.com/user-attachments/assets/0ad2bbd0-09f3-45c3-ad62-d022d1dc5ccc)

9. **Terminer l'installation et attendre le téléchargement et la configuration**.
### Connexion à Ubuntu Server
1. **Ouvrir la console** et entrer les identifiants définis lors de l'installation.
2. **Mettre à jour le système** :
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```
![image](https://github.com/user-attachments/assets/07b5eb0f-d067-405d-98e0-598bc051518f)
## Zabbix
Nous avons choisi **Zabbix 7.2** sur **Ubuntu 24.04** avec les composants suivants :
- **Zabbix Server, Frontend et Agent**
- **Base de données : MySQL**
- **Serveur Web : Apache**

### Installation de MySQL
1. **Ouvrir une console sur la VM Ubuntu**
2. **Se connecter à MySQL** :
   ```bash
   mysql -u root -p
   ```
### Installation d’Apache et PHP
1. **Installer Apache** :
   ```bash
   sudo apt install apache2 -y
   ```
2. **Installer PHP et les extensions nécessaires** :
   ```bash
   sudo apt install php php-{cgi,common,mbstring,net-socket,gd,xml-util,mysql,bcmath,imap,snmp} -y
   ```
### Installer le référentiel Zabbix
```bash
wget https://repo.zabbix.com/zabbix/7.2/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.2+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest_7.2+ubuntu24.04_all.deb
sudo apt update
```
### Installer Zabbix Server, Frontend et Agent
```bash
sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y
```
### Configurer la base de données MySQL pour Zabbix
1. **Vérifier que MySQL est opérationnel**
```bash
sudo systemctl start mysql
sudo systemctl enable mysql
```
2. **Créer la base de données et l’utilisateur Zabbix**
```sql
mysql -uroot -p
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'zabbix';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
QUIT;
```
### Importer le schéma initial de la base de données Zabbix
```bash
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```
### Désactiver `log_bin_trust_function_creators` après l'importation
```sql
mysql -uroot -p
SET GLOBAL log_bin_trust_function_creators = 0;
QUIT;
```
### Modifier le fichier de configuration de Zabbix
1. **Ouvrir le fichier de configuration**
```bash
sudo vi /etc/zabbix/zabbix_server.conf
```
2. **Ajouter ou modifier la ligne suivante** :
```ini
DBPassword=zabbix
```
### Démarrer et activer Zabbix
```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```
### Accéder à l'interface Web de Zabbix

1. **Ouvrir un navigateur et entrer l’URL** :
   ```
   http://ub24m/zabbix
   ```
   (Remplace `ub24m` par le hostname de la VM Ubuntu)  
![image](https://github.com/user-attachments/assets/8de3198f-77e2-451b-b3b3-5e0f127ae4af)

2. **Configurer la connexion à la base de données** :
   - **Database type** : MySQL
   - **Database host** : localhost
   - **Database port** : 3306
   - **Database name** : zabbix
   - **User** : zabbix
   - **Password** : zabbix
   - **Server Name** : Monitoring
![Capture_decran_2025-02-05_172753](https://github.com/user-attachments/assets/f0b29254-f6c4-4edf-ac8d-6fe070273fac)

3. **Continuer jusqu’à la fin de l’installation (Next → Finish)**
###  Se connecter à Zabbix
1. **Ouvrir l’interface de connexion** : `http://ub24m/zabbix`
2. **Entrer les identifiants** :
   - **Username** : Admin
   - **Password** : zabbix
## Installation et configuration de Zabbix Agent
### Installation de l'agent Zabbix
1. **Installer `zabbix-agent`** :
   ```bash
   sudo apt install zabbix-agent -y
   ```
### Configuration de l'agent Zabbix
2. **Modifier le fichier de configuration de l'agent** :
   ```bash
   sudo vim /etc/zabbix/zabbix_agentd.conf
   ```
   - Modifier les paramètres suivants :
     ```ini
     Server=<adresse_ip_du_serveur_Zabbix>
     ServerActive=<adresse_ip_du_serveur_Zabbix>
     Hostname=<nom_de_la_machine>

   ```

   - Remplacez `<adresse_ip_du_serveur_Zabbix>` par l'adresse IP du serveur Zabbix.   
![NVIDIA_Overlay_KCwXuj8IG5](https://github.com/user-attachments/assets/4d26994e-544f-45ba-a63c-aadd8298889b)
![NVIDIA_Overlay_AYQZbPUjnq](https://github.com/user-attachments/assets/147aea86-8383-4485-bede-5b839896a296)

   - Remplacez `<nom_de_la_machine>` par le nom de la machine cible.  
![NVIDIA_Overlay_AYQZbPUjnq](https://github.com/user-attachments/assets/2b90d36c-10db-4d0c-8b0d-2062e158ec80)

### Démarrer et activer l'agent Zabbix
3. **Redémarrer l’agent après modification** :
   ```bash
   sudo systemctl restart zabbix-agent
   ```
4. **Vérifier les logs pour s’assurer que l’agent fonctionne correctement** :
   ```bash
   tail -f /var/log/zabbix/zabbix_agentd.log
   ```

5. **Récupérer l'adresse IP de l'agent** :
   ```bash
   ip a
   ```
   Notez l'adresse IP de l'interface réseau utilisée pour la connexion.
## Ajout de l’agent dans l’interface Zabbix
1. **Accéder à l’interface Zabbix** :
   - Ouvrir un navigateur et entrer l’URL :
     ```
     http://<ip_du_serveur_zabbix>/zabbix
     ```
   - Se connecter avec :
     - **Username** : Admin
     - **Password** : zabbix

2. **Ajouter un nouvel hôte (agent Zabbix)** :
   - Aller dans `Configuration` → `Hosts` → `Create`.
   - Remplir les champs suivants :
     - **Hostname** : `<nom_de_l’agent>`
     - **Groupes** : `Linux Servers`
     - **Templates** : `Linux by Zabbix agent`  
![chrome_lRt24DEOvm](https://github.com/user-attachments/assets/a4b54334-1f26-46b6-894b-aa0aae10283e)
![chrome_RHVSSb0c6o](https://github.com/user-attachments/assets/9c69d7f7-5603-44f0-972e-d0768534d4b1)
![chrome_h1GU9BEXKb](https://github.com/user-attachments/assets/2d033b53-8785-4fb9-8592-f2b72e13663a)

   - Ajouter une **interface agent**.(appuyer sur le add en dessous de interfaces)
   - **Adresse IP** : `<adresse_IP_de_l’agent>` (vue avec `ip a`).
   - **Port** : `10050` (par défaut pour Zabbix Agent).
![chrome_2JOo1ZNsdI](https://github.com/user-attachments/assets/f7dbcbaa-f341-49f8-94c7-70607adbdc4f)

   - Valider avec `Add`.




