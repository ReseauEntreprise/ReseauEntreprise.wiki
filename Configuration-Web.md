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

![image](https://github.com/user-attachments/assets/624e88c5-3025-4ffe-bb90-6cc0ace5a339)

### 4. Configuration du Réseau
1. Nous appuyons sur **"Continuer"** pour débuter la configuration du réseau.

![image](https://github.com/user-attachments/assets/d25d0dbd-749a-4171-87cd-652ea66a297b)

2. Nous sélectionnons **"Configurer vous-même le réseau"**.

![image](https://github.com/user-attachments/assets/c4d1a455-8fb4-40c8-b3a2-b7986f299078)

3. Nous entrons l’adresse IP de la machine virtuelle ainsi que son masque de sous-réseau.

![image](https://github.com/user-attachments/assets/9260e398-d7f0-41c4-95de-9e790af7f032)

4. Nous indiquons l’adresse IP de la passerelle par défaut.

   ![image](Capture d'écran 2024-10-24 144248)

5. Nous saisissons l’adresse IP du serveur de noms.

   ![image](Capture d'écran 2024-10-24 144307)

6. Nous définissons le **nom de la machine virtuelle**.

   ![image](Capture d'écran 2024-10-24 144429)

7. Nous renseignons le **nom de domaine**.

   ![image](Capture d'écran 2024-10-24 144448)

### 5. Création des Utilisateurs et des Mots de Passe
1. Nous définissons un **mot de passe** pour l’utilisateur `root`, puis nous le confirmons.

   ![image](Capture d'écran 2024-10-24 144513)

2. Nous saisissons le **nom du nouvel utilisateur**.

   ![image](Capture d'écran 2024-10-24 144526)

3. Nous choisissons l’**identifiant de connexion** du nouvel utilisateur.

   ![image](Capture d'écran 2024-10-24 144540)

4. Nous définissons et confirmons le **mot de passe du nouvel utilisateur**.

   ![image](Capture d'écran 2024-10-24 144558)

### 6. Partitionnement des Disques
1. Nous sélectionnons **"Assisté - utiliser un disque entier"**.

   ![image](Capture d'écran 2024-10-24 144644)

2. Nous choisissons le disque à partitionner.

   ![image](Capture d'écran 2024-10-24 144655)

3. Nous sélectionnons **"Tout dans une seule partition"**.

   ![image](Capture d'écran 2024-10-24 144705)

4. Nous validons avec **"Terminer le partitionnement et appliquer les changements"**.

   ![image](Capture d'écran 2024-10-24 144715)

5. Nous confirmons les modifications avec **"Oui"**.

   ![image](Capture d'écran 2024-10-24 144733)

### 7. Configuration de l’Outil de Gestion des Paquets
1. Nous sélectionnons **"Non"** lorsqu'on nous demande d’utiliser un autre support.

   ![image](Capture d'écran 2024-10-24 145038)

2. Nous choisissons le **pays du miroir de l’archive Debian**.

   ![image](Capture d'écran 2024-10-24 145321)

3. Nous sélectionnons le **miroir de l’archive Debian**.

   ![image](Capture d'écran 2024-10-24 145330)

4. Nous laissons le champ **mandataire HTTP** vide et appuyons sur **"Continuer"**.

   ![image](Capture d'écran 2024-10-24 145344)

5. Une erreur peut survenir. Pour la corriger, nous sélectionnons **"Revenir en arrière"**.

   ![image](Capture d'écran 2024-10-24 145558)

6. Nous validons avec **"Oui"** pour résoudre le problème.

   ![image](Capture d'écran 2024-10-24 145609)

### 8. Configuration du Popularity-Contest
Nous sélectionnons **"Non"** pour ne pas participer au sondage des paquets utilisés.

![image](Capture d'écran 2024-10-24 145920)

### 9. Sélection des Logiciels
Nous sélectionnons **"Utilitaires usuels du système"** pour installer les outils de base.

![image](Capture d'écran 2024-10-24 145935)

### 10. Installation du Programme de Démarrage GRUB
1. Nous sélectionnons **"Oui"** pour installer le chargeur d’amorçage **GRUB**.

   ![image](Capture d'écran 2024-10-24 150026)

2. Nous choisissons le périphérique `/dev/sda` comme destination pour **GRUB**.

   ![image](Capture d'écran 2024-10-24 150037)

### 11. Finalisation de l'Installation
Nous appuyons sur **"Continuer"** pour finaliser l'installation du système d’exploitation.

![image](Capture d'écran 2024-10-24 150100)





On commence par configurer la vm et configurer le services réseau de celle-ci avec son adresse ip

<img width="987" alt="Capture d’écran 2025-02-04 à 14 53 03" src="https://github.com/user-attachments/assets/1ce45172-7472-466e-8706-0e027b2df6bf" />

On configure l'adresse de la passerelle

<img width="920" alt="Capture d’écran 2025-02-04 à 14 53 21" src="https://github.com/user-attachments/assets/a3ae94bf-cdb7-4a15-89fd-0576f491f6da" />


### 1.5. Vérification et Dépannage du Service