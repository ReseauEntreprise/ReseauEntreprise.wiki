# Commandes de config des services web

**Utilisation d'une Vm isolée pour chaque service web (proxy, reverse proxy, web)**


## Commandes pour configurer le serveur web (http uniquement): 
```
sudo apt update 
sudo apt install nginx -y 

systemctl start nginx 
curl http://localhost

sudo apt install git
git --version 


cd /var/www
sudo git clone https://github.com/ReseauEntreprise/ReseauEntreprise

curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash- 
sudo apt install -y nodejs
node -v 
npm -v 

cd ./ReseauEntreprise/Bephec 
npm install 
npm run build


sudo mkdir -p /var/www/react-site-deploy
sudo cp -r dist/* /var/ww/react-site-deploy

sudo chown -R www-data:www-data /var/www/react-site-deploy
sudo chmod -R 755 /var/www/react-site-deploy

cd /etc/nginx/sites-available
nano react-site 
```  

react-site
```
server {
	listen 80; 
	server_name bephec.org www.bephec.org;

	root /var/www/react-site-deploy;
	index index.html;
	
	location / {
	try_files $uri /index.html
	}


	error_page 404 /index.html
}

```

```
sudo ln -s /etc/nginx/sites-available/react-site /etc/nginx/sites-enabled/
sudo nginx -t 
sudo systemctl restart nginx
```

## Commandes pour configurer le reverse proxy (http uniquement):

sudo apt update  
sudo apt install nginx -y


sudo nano /etc/nginx/sites-available/monreverseproxy

```

server {
    listen 80;
    server_name bephec.org www.bephec.org;

    location / {
        proxy_pass http://10.1.0.22;  # Redirige vers le serveur web
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```




sudo ln -s /etc/nginx/sites-available/monreverseproxy /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx



## Commandes pour configurer le proxy :


sudo apt update && sudo apt install squid -y

sudo nano /etc/squid/squid.conf

```

acl localnet src 10.1.0.0/24
acl localnet src 0.0.0.1-0.255.255.255 # RFC 1122 "this" network (LAN)
acl localnet src 10.0.0.0/8 # RFC 1918 local private network (LAN)
acl localnet src 100.64.0.0/10 # RFC 6598 shared address space (CGN)
acl localnet src 169.254.0.0/16 # RFC 3927 link-local (directly plugged) machines
acl localnet src 172.16.0.0/12 # RFC 1918 local private network (LAN)
acl localnet src 192.168.0.0/16 # RFC 1918 local private network (LAN)
acl localnet src fc00::/7 # RFC 4193 local private network range
acl localnet src fe80::/10 # RFC 4291 link-local (directly plugged) machines

acl SSL_ports port 443
acl Safe_ports port 80 # http
acl Safe_ports port 21 # ftp
acl Safe_ports port 443 # https
acl Safe_ports port 70 # gopher
acl Safe_ports port 210 # wais
acl Safe_ports port 1025-65535 # unregistered ports
acl Safe_ports port 280 # http-mgmt
acl Safe_ports port 488 # gss-http
acl Safe_ports port 591 # filemaker
acl Safe_ports port 777 # multiling http

acl allowed_ips src 10.1.0.0/24
http_access allow allowed_ips
acl site_web dstdomain bpehc.org
http_access allow localnet site_web
http_access deny all

cache_dir ufs /var/spool/squid 100 16 256
maximum_object_size 20 MB
access_log /var/log/squid/access/log squid

http_port 3128

```



# Passage vers https

## Serveur Web 

```
sudo apt update
sudo apt install certbot python3-certbot-nginx -y

sudo certbot --nginx -d bephec.org -d www.bephec.org

```
react-site
```
server {
    listen 80;
    server_name bephec.org www.bephec.org;
    return 301 https://$host$request_uri;  # Redirection vers HTTPS
}

server {
    listen 443 ssl;
    server_name bephec.org www.bephec.org;

    ssl_certificate /etc/letsencrypt/live/bephec.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bephec.org/privkey.pem;

    root /var/www/react-site-deploy;
    index index.html;

    location / {
        try_files $uri /index.html;
    }

    error_page 404 /index.html;
}
```


```
sudo nginx -t
sudo systemctl restart nginx
```
## Reverse Proxy

/etc/nginx/sites-available/monreverseproxy

```
server {
    listen 80;
    server_name bephec.org www.bephec.org;
    return 301 https://$host$request_uri;  # Redirection vers HTTPS
}

server {
    listen 443 ssl;
    server_name bephec.org www.bephec.org;

    ssl_certificate /etc/letsencrypt/live/bephec.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bephec.org/privkey.pem;

    location / {
        proxy_pass http://10.1.0.22:443;  # Redirection vers le serveur web
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```
```
sudo nginx -t
sudo systemctl reload nginx

```

/etc/nginx/nginx.conf 

```
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers "ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384";
ssl_prefer_server_ciphers on;
ssl_session_cache shared:SSL:50m;
ssl_session_timeout 1d;
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

```

```
sudo nginx -t
sudo systemctl reload nginx
```

## Proxy

/etc/squid/squid.conf

```
http_port 3128 intercept
https_port 3129 cert=/etc/letsencrypt/live/bephec.org/fullchain.pem key=/etc/letsencrypt/live/bephec.org/privkey.pem
acl SSL_ports port 443
http_access deny !SSL_ports

```

```
sudo systemctl restart squid

```

# DevOps

```
name: CI Pipeline

on:
  push:
    branches:
      - main
      - dev
  pull_request:
    branches:
      - main
      - dev

jobs:
  lint-and-test:
    name: Lint, Dependency Check & Build
    runs-on: ubuntu-latest

    services:
      mongo:
        image: mongo:5.0
        ports:
          - 27017:27017
        options: --quiet

    steps:

      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install Frontend Dependencies
        run: |
          cd Bephec
          npm install

      - name: Lint Frontend Code
        run: |
          cd Bephec
          npx eslint .

      - name: Upload Build Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build
          path: Bephec/dist
```

Le pipeline est déclenché lors des événements suivants :

* Push sur les branches main ou dev.

* Pull request vers main ou dev.

Etapes du pipeline : 

* Récupération du code source
* Installation de Node.js
* Installation des dépendances frontend
* Vérification du code avec ESLint
* Compilation du frontend
* Stockage du build en tant qu’artefact
## 1. Configuration du Service Web
### 1.1. Présentation du Service

Le service web va nous permettre d'accèder au site web via la DMZ.
Nous avons créé deux machines virtuels, une pour le web et l'autre pour le proxy et le reversproxy sur le serveur. 

### 1.2. Prérequis pour le Service
### 1.3. Installation du Service
### 1.4. Configuration du Service

### Création d'une VM pour le web

Pour commencer, nous allons dans cliquer sur **"Create VM"** en haut droite pour créer notre VM.

Nous renseignons ensuite les informations suivantes pour la machine virtuelle :

- **Node** : *dmz* 
- **VM ID** : 123 (identifiant unique de la VM)
- **Name** : web (nom de la machine virtuelle)

![image](https://github.com/user-attachments/assets/a9f8c442-99db-4e54-900d-4f1337ff4116)

### Système d'Exploitation (OS)
Dans la section **"OS"** :

1. Nous sélectionnons **local** comme espace de stockage pour le champ **"Storage"**.
2. Nous choisissons l'image ISO nommée **"debian"**.

![image](https://github.com/user-attachments/assets/86c9321e-893c-4b77-8c4b-026ae6b21b98)

### Système
Dans la section **"System"** :

Nous laissons les paramètres par défaut.

![image](https://github.com/user-attachments/assets/b7a56c23-dc84-4026-93d1-827646963c51)

### Disques
Dans l'onglet **"Disks"** :

1. Nous ajustons la taille du disque virtuel à **4 GiB** maximum.
2. Nous choisissons **hdd-thin-pool** pour le stockage.
3. Les autres paramètres sont laissés par défaut.

![image](https://github.com/user-attachments/assets/5e9ec269-6eed-4774-bff8-423b7ab12c43)

### Processeur (CPU)
Dans la section **"CPU"** :

1. Nous conservons les paramètres par défaut proposés.

![image](https://github.com/user-attachments/assets/50c3817d-3f04-4b69-8f15-72f28cafef1a)

### Mémoire
Dans l'onglet **"Memory"** :

1. Nous attribuons **4 GiB** de RAM à la machine virtuelle.

![image](https://github.com/user-attachments/assets/3a8b67d1-1634-43d8-b395-5ec5e16ddd1e)

### Réseau
Dans la section **"Network"** :

Nous sélectionnons le **Bridge Vmbr0**.

![image](https://github.com/user-attachments/assets/38117a5a-593e-40c3-af68-f2d79c3c09f1)

### Finalisation
Après avoir configuré tous les paramètres :

1. Nous vérifions les informations récapitulatives affichées.
2. Si tout est correct, nous cliquons sur le bouton **"Finish"** pour finaliser la création de la machine virtuelle.

### Procédure pour installer le système d'exploitation sur une VM

Voici la procédure qui détaille étape par étape la procédure pour installer **une machine virtuelle Debian** via une interface graphique.

### 1. Démarrage de la Machine Virtuelle
Pour commencer, nous cliquons sur le bouton **"Start Now"** afin de lancer la machine virtuelle.

![image](https://github.com/user-attachments/assets/ad52bc2c-b6ae-49f4-9849-a42717ebb722)

### 2. Installation via l'Interface Graphique
Nous choisissons l'option **"Graphic Install"** pour effectuer l'installation via l'interface graphique.

![image](https://github.com/user-attachments/assets/e011fc70-a8c9-413a-99ad-ee3246fd5114)

### 3. Configuration du Langage et du Clavier
1. Nous sélectionnons la langue souhaitée.

![image](https://github.com/user-attachments/assets/0d13c08a-4130-4bae-8ada-49976096b935)

2. Nous choisissons le pays pour définir le fuseau horaire.

![image](https://github.com/user-attachments/assets/64c36195-4658-4e06-a0b7-18d4131c2d2e)

3. Nous sélectionnons la disposition du clavier.

![image](https://github.com/user-attachments/assets/a5c9a9c6-c0c8-4ea1-bfc5-5783d9243c6e)

### 4. Configuration du Réseau
1. Nous appuyons sur **"Continuer"** pour débuter la configuration du réseau.

![image](https://github.com/user-attachments/assets/1a2ab530-a401-4cdb-a12a-40ede47a098b)

2. Nous sélectionnons **"Configurer vous-même le réseau"**.

![image](https://github.com/user-attachments/assets/47392ae9-956a-4de6-93f2-277e81b258a4)

3. Nous entrons l’adresse IP de la machine virtuelle ainsi que son masque de sous-réseau.

![image](https://github.com/user-attachments/assets/c84a1902-d51e-49df-8614-a9928acb877f)

4. Nous indiquons l’adresse IP de la passerelle par défaut.

![image](https://github.com/user-attachments/assets/a314cd04-b516-486b-a7b7-df2b8a5aa8b3)

5. Nous saisissons l’adresse IP du serveur de noms.

![image](https://github.com/user-attachments/assets/eb0ba600-9375-460d-96ff-e79e00ca5090)

6. Nous définissons le **nom de la machine virtuelle**.

![image](https://github.com/user-attachments/assets/5617158c-4009-43b4-a2e6-6fcf88a60e1b)

7. Nous renseignons le **nom de domaine**.

![image](https://github.com/user-attachments/assets/ef3f0202-e270-4083-baf5-2bf7674b6d24)

### 5. Création des Utilisateurs et des Mots de Passe
1. Nous définissons un **mot de passe** pour l’utilisateur `root`, puis nous le confirmons.

![image](https://github.com/user-attachments/assets/3fa60ae5-93e5-4762-8fd8-57516b106d69)

2. Nous saisissons le **nom du nouvel utilisateur**.

![image](https://github.com/user-attachments/assets/53769a84-5680-4d40-836e-8a58c621d7b7)

3. Nous choisissons l’**identifiant de connexion** du nouvel utilisateur.

![image](https://github.com/user-attachments/assets/fe76a888-e6a2-4241-8113-e813e2273d1d)

4. Nous définissons et confirmons le **mot de passe du nouvel utilisateur**.

![image](https://github.com/user-attachments/assets/68c32f8c-dfa7-4f24-ae00-73f6db0e6c5b)

### 6. Partitionnement des Disques
1. Nous sélectionnons **"Assisté - utiliser un disque entier"**.

![image](https://github.com/user-attachments/assets/61fecd87-ceb7-4522-9c0c-756718f9d199)

2. Nous choisissons le disque à partitionner.

![image](https://github.com/user-attachments/assets/fe2b6208-e113-4dca-8446-39f13943ca43)

3. Nous sélectionnons **"Tout dans une seule partition"**.

![image](https://github.com/user-attachments/assets/ad9d1297-0324-40b2-9fa7-33d1bee0964f)

4. Nous validons avec **"Terminer le partitionnement et appliquer les changements"**.

![image](https://github.com/user-attachments/assets/e28158f8-c094-4ac0-8026-0ceaecc6e7f1)

5. Nous confirmons les modifications avec **"Oui"**.

![image](https://github.com/user-attachments/assets/42525454-a6cc-4801-b41b-c239df2caeaa)

### 7. Configuration de l’Outil de Gestion des Paquets
1. Nous sélectionnons **"Non"** lorsqu'on nous demande d’utiliser un autre support.

![image](https://github.com/user-attachments/assets/479b6233-1f2a-4697-8819-53500d459c6a)

2. Nous choisissons le **pays du miroir de l’archive Debian**.

![image](https://github.com/user-attachments/assets/34de4c76-6452-4fe6-b788-b2324caf58c9)

3. Nous sélectionnons le **miroir de l’archive Debian**.

![image](https://github.com/user-attachments/assets/cb560c5f-0a1e-401d-bda4-20d02e82f23b)

4. Nous laissons le champ **mandataire HTTP** vide et appuyons sur **"Continuer"**.

![image](https://github.com/user-attachments/assets/defb4d01-3e73-4763-8218-fc54f16d4dd7)

5. Une erreur peut survenir. Pour la corriger, nous sélectionnons **"Revenir en arrière"**.

![image](https://github.com/user-attachments/assets/f56ca6f8-5f00-4de0-b92b-191243ba2eaa)

6. Nous validons avec **"Oui"** pour résoudre le problème.

![image](https://github.com/user-attachments/assets/065f5c8c-306f-4589-8d57-9d81b618c881)

### 8. Configuration du Popularity-Contest
Nous sélectionnons **"Non"** pour ne pas participer au sondage des paquets utilisés.

![image](https://github.com/user-attachments/assets/995afc45-5723-4b7b-b3e1-f3d51238eb51)

### 9. Sélection des Logiciels
Nous sélectionnons **"Utilitaires usuels du système"** pour installer les outils de base.

![image](https://github.com/user-attachments/assets/8912d09b-fa4f-4b18-8eca-636ce6771c43)

### 10. Installation du Programme de Démarrage GRUB
1. Nous sélectionnons **"Oui"** pour installer le chargeur d’amorçage **GRUB**.

![image](https://github.com/user-attachments/assets/aebe7f6e-5464-47b2-ad35-c8b43a7736e3)

2. Nous choisissons le périphérique `/dev/sda` comme destination pour **GRUB**.

![image](https://github.com/user-attachments/assets/bda7497f-04c4-4606-9a63-eb0a7d21abd5)

### 11. Finalisation de l'Installation
Nous appuyons sur **"Continuer"** pour finaliser l'installation du système d’exploitation.

![image](https://github.com/user-attachments/assets/0b048fc5-8414-4005-87fb-2c3ef370d5f0)


02-04 à 14 53 21" src="https://github.com/user-attachments/assets/a3ae94bf-cdb7-4a15-89fd-0576f491f6da" />


### 1.5. Vérification et Dépannage du Service