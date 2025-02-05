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



### Système d'Exploitation (OS)
Dans la section **"OS"** :

1. Nous sélectionnons **local** comme espace de stockage pour le champ **"Storage"**.
2. Nous choisissons l'image ISO nommée **"debian"**.



### Système
Dans la section **"System"** :

Nous laissons les paramètres par défaut.



### Disques
Dans l'onglet **"Disks"** :

1. Nous ajustons la taille du disque virtuel à **4 GiB** maximum.
2. Nous choisissons **hdd-thin-pool** pour le stockage.
3. Les autres paramètres sont laissés par défaut.



### Processeur (CPU)
Dans la section **"CPU"** :

1. Nous conservons les paramètres par défaut proposés.



### Mémoire
Dans l'onglet **"Memory"** :

1. Nous attribuons **4 GiB** de RAM à la machine virtuelle.



### Réseau
Dans la section **"Network"** :

Nous sélectionnons le **Bridge Vmbr0**.



### Finalisation
Après avoir configuré tous les paramètres :

1. Nous vérifions les informations récapitulatives affichées.
2. Si tout est correct, nous cliquons sur le bouton **"Finish"** pour finaliser la création de la machine virtuelle.

###xxxxxxxxxxxxxxx

On commence par configurer la vm et configurer le services réseau de celle-ci avec son adresse ip

<img width="987" alt="Capture d’écran 2025-02-04 à 14 53 03" src="https://github.com/user-attachments/assets/1ce45172-7472-466e-8706-0e027b2df6bf" />

On configure l'adresse de la passerelle

<img width="920" alt="Capture d’écran 2025-02-04 à 14 53 21" src="https://github.com/user-attachments/assets/a3ae94bf-cdb7-4a15-89fd-0576f491f6da" />


### 1.5. Vérification et Dépannage du Service