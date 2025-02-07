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

## Connexion à Proxmox et création de la VM Ubuntu Server
### Connexion à Proxmox
1. **Ouvrir un navigateur et entrer l'adresse IP de Proxmox** : `https://10.99.2.254`
![image](https://github.com/user-attachments/assets/44dcff9c-8669-4b24-90ac-1d8b93a81643)

2. **Entrer les identifiants** :
   - **Username**
   - **Mot de passe**  
![image](https://github.com/user-attachments/assets/11b56373-82c6-44f3-bc52-120b18948d83)

### Création de l'image ISO Ubuntu Server
Dans l'onglet stockage>local>Images ISO qui nous permet via une url ou un dossier de télécharger l'image du système d'exploitation que nous utiliserons pour créer nos VMs.

**Importer Ubuntu Server 24.04 LTS** dans Proxmox. Nous avons choisi de upload l'ISO car nous l'avions déjà téléchargé au préalable.
Appuyer sur "**upload**" et ensuite "**select file**".
![Capture_decran_2025-02-05_144133](https://github.com/user-attachments/assets/95defdb0-d78a-4e49-8d50-62c3e6e842fe)
![Capture_decran_2025-02-05_144246](https://github.com/user-attachments/assets/a55f6d57-e3a3-4b9f-b3ef-63d3be1731a8)
Attendez la fin du téléchargement, une fois que cela est fait, nous pouvons créer la VM à l'étape suivante.

### Création d'une VM sur Proxmox

Voilà les étapes pour créer une vm sur proxmox, il existe deux manière, soit en faisant un clic droit sur le noeud ou en cliquant en haut à droite sur "**create VM**".
![Capture d'écran 2025-02-07 085403](https://github.com/user-attachments/assets/509eaace-cbd8-4051-b563-196f44c6f23f)

1. **Créer une nouvelle VM** avec les paramètres suivants :
   - **VM ID** : 121
   - **Name** : Monitoring
   

![image](https://github.com/user-attachments/assets/370dc098-e6ee-4166-870b-5caddb72b9f0)

2. On passe à l'onglet OS et on choisit l'image ISO Ubuntu Server que nous avons upload à l'étape précédente.

![Capture_decran_2025-02-05_152635](https://github.com/user-attachments/assets/c369c4a4-346f-41eb-b8ae-1eb9e57852d8)

3. Configurer le disque : 
   - **Taille du disque** : 50 Go
   - **Stockage** : HDD Thin Pool
   - **Mémoire RAM** : 4096 Mo (4 Go)

![Capture_decran_2025-02-05_152836](https://github.com/user-attachments/assets/b20927dd-a0bc-4e98-8f36-3404c6da18ff)

4. Configurer le network :
   - **Bridge réseau** : vmbr1 

![image](https://github.com/user-attachments/assets/89c70744-c360-4d5e-8603-44776af50483)

Les autres onglets peuvent être ignorés et garder les valeurs par défaut, une fois que ces étapes ont été faites, on peut terminer la création. Voilà la VM est crée !

## Installation de Ubuntu Server 24.04 LTS
Nous allons maintenant démarrer la VM Monitoring et procéder à la configuration du Ubuntu Server.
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

7. **Appuyez sur "Skip for now"**, en effet, on ne veut pas upgrade.

![image](https://github.com/user-attachments/assets/f7ed1d3e-2b53-413c-9808-7f72ad41b8d1)

8. **Configuration SSH** :
   - Cocher **"Install SSH server"**.
   - Cocher **"Allow password authentication over SSH"**.

![image](https://github.com/user-attachments/assets/0ad2bbd0-09f3-45c3-ad62-d022d1dc5ccc)

9. **Terminer l'installation et attendre la fin du téléchargement**.

### Connexion à Ubuntu Server
1. **Dans la console**, entrer les identifiants définis lors de l'installation.
2. **Mettre à jour le système** :
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```
![image](https://github.com/user-attachments/assets/07b5eb0f-d067-405d-98e0-598bc051518f)

## Zabbix
Nous procédons maintenant à l'installation de zabbix sur la machine Ubuntu Server. Pour réaliser cela, nous allons installer **Zabbix 7.2** sur **Ubuntu 24.04** et les composants suivants :
- **Zabbix Server, Frontend et Agent**
- **Base de données : MySQL**
- **Serveur Web : Apache**

### Installation de MySQL
1. **Taper la commande suivante sur le console afin d'installer mysql.**
2. **Se connecter à MySQL** :
   ```bash
   sudo apt update
   sudo apt install mysql-server -y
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
### Redémarrer et activer Zabbix
```bash
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```
### Accéder à l'interface Web de Zabbix

1. **Ouvrir un navigateur et entrer l’URL** :
   ```
   http://host/zabbix
   ```
   (Remplacez `host` par le hostname de la VM Ubuntu. Cela fonctionne aussi si vous entrez localhost : http://localhost/zabbix) 

![image](https://github.com/user-attachments/assets/d0f0caad-b88c-4e79-9fb2-29b4f7d95779)
 
Une fois que nous sommes sur l'interface Zabbix, nous pouvons configurer les paramètres de Zabbix.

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
1. **Ouvrir l’interface de connexion** : `http://Monitoring/zabbix`
2. **Entrer les identifiants** :
   - **Username** : Admin
   - **Password** : zabbix

## Installation et configuration de Zabbix Agent
Une fois que zabbix est installé et configuré, nous pouvons procéder à l'installation d'un agent zabbix sur une autre VM. Nous allons installer un agent Zabbix sur le proxmox "trusted". Pour cela nous devrons aller sur la console de la VM nommée "trusted".

### Installation de l'agent Zabbix
Sur la console de la VM "trusted", taper les commandes suivantes.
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
     Hostname=<nom_unique_de_la_machine_agent>

   ```

   - Remplacez `<adresse_ip_du_serveur_Zabbix>` par l'adresse IP du serveur Zabbix.   
![NVIDIA_Overlay_KCwXuj8IG5](https://github.com/user-attachments/assets/4d26994e-544f-45ba-a63c-aadd8298889b)
![NVIDIA_Overlay_AYQZbPUjnq](https://github.com/user-attachments/assets/147aea86-8383-4485-bede-5b839896a296)

   - Remplacez `<nom_de_la_machine_agent>` par le nom de la machine avec l'agent zabbix.  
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
Une fois que nous avons configuré l'agent zabbix sur la VM "trusted", nous devons retourner sur la VM "Monitoring" qui contient le serveur zabbix pour le connecter à l'agent qui se trouve sur la VM "trusted".
1. **Accéder à l’interface Zabbix sur la VM Monitoring** :
   - Ouvrir un navigateur et entrer l’URL :
     ```
     http://Monitoring/zabbix
     ```
   - Se connecter avec :
     - **Username** : Admin
     - **Password** : zabbix

2. **Ajouter un nouvel hôte (agent Zabbix)** :

Pour accéder à la configuration d'un hôte, allez dans `Configuration` → `Hosts` → `Create`.

Remplir les champs suivants :

   - **Hostname** : `<nom_de_l’agent>`

   - **Groupes** : `Linux Servers`

   - **Templates** : `Linux by Zabbix agent`  

Remplissez les champs suivants avec les valeurs données.

![chrome_lRt24DEOvm](https://github.com/user-attachments/assets/a4b54334-1f26-46b6-894b-aa0aae10283e)

Dans le champ Groupes, sélectionner Linux Servers.

![chrome_RHVSSb0c6o](https://github.com/user-attachments/assets/9c69d7f7-5603-44f0-972e-d0768534d4b1)

Dans le champ templates, selectionnez Linux by Zabbix agent

![chrome_h1GU9BEXKb](https://github.com/user-attachments/assets/2d033b53-8785-4fb9-8592-f2b72e13663a)

   - Ajouter une **interface agent**.(appuyer sur le add en dessous de interfaces)
   - **Adresse IP** : `<adresse_IP_de_l’agent>` (vue avec `ip a`).
   - **Port** : `10050` (par défaut pour Zabbix Agent).

![chrome_2JOo1ZNsdI](https://github.com/user-attachments/assets/f7dbcbaa-f341-49f8-94c7-70607adbdc4f)

   - Valider avec `Add`.

## Configuration des logs
Pour récolter les logs des machines sur lesquels un agent zabbix est installé, nous allons procéder à l'installation de rsyslog.
### Installation Rsyslog
#### Sur le client (agent zabbix)
1. Installer Rsyslog
```
   sudo apt update
   sudo apt install rsyslog
```

2. Configurer Rsyslog pour envoyer les logs vers le serveur Zabbix

Éditez le fichier `/etc/rsyslog.conf` ou créez une règle spécifique dans `/etc/rsyslog.d.remote.conf.`

Voici un exemple de configuration :

```bash
   *.* @<IP_SERVEUR_ZABBIX>:514
```

Remplacez <IP_SERVEUR_ZABBIX> par l'adresse IP du serveur Zabbix.

3. Redémarrez Rsyslog
```bash
sudo systemctl restart rsyslog
```

#### Sur le serveur Zabbix
1. Installez et activez Rsyslog

```bash
   sudo apt update
   sudo apt install rsyslog
```

2. Configurer Rsyslog pour écouter les logs clients

Éditez /etc/rsyslog.conf et ajoutez ces lignes :

```bash
module(load="imtcp")  # Charger le module TCP
input(type="imtcp" port="514")
```

3. Créer un fichier pour enregistrer les logs entrants des clients
Éditez `/etc/rsyslog.d/zabbix_logs.conf` :

```bash
*.* /var/log/zabbix_client_logs.log
```

4. Redémarrez Rsyslog
 ```
sudo systemctl restart rsyslog
```

5. Sur l'interface zabbix, créer un nouvel item

- Allez dans Configuration → Hôtes → Sélectionnez l'hôte (client avec un agent).

![image](https://github.com/user-attachments/assets/0a32fd46-e8c4-4351-97ab-40b3d8bb531f)

- Cliquez sur Items → Créer un Item.

![image](https://github.com/user-attachments/assets/4335f996-2245-4896-9aa1-fc61c8346c60)

Exemple de paramètres à entrer :

- Nom : Surveillance des logs application
- Type : Zabbix agent (active)
- Clé : log["/var/log/zabbix_client_logs.log"]
- Type de log : Défaut ou texte brut.

![image](https://github.com/user-attachments/assets/88dc5af1-2382-446a-b892-758fc8ccf905)

6. Créez un trigger

Cliquez sur Triggers → Créer un Trigger.

```{my_host:log["/var/log/zabbix_client_logs.log"].regexp("error|critical")} > 0```

Cela déclenche une alerte dès qu'une erreur critique est détectée.

