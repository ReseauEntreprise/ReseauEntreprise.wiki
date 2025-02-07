# Mise en place de l'active directory

10.99.99.x /24 pour se connecter au Proxmox de la Trusted Zone.

Une fois connecté à Proxmox, il faut créer une VM.

![image](https://github.com/user-attachments/assets/da092bd7-92f0-4ea2-988d-d54603c9002c)

On utilise une ISO Windows et on ajoute aussi une autre ISO pour le driver virtio.

L'ISO Windows peut être téléchargé ici : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US et le driver virtio ici : https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

![image](https://github.com/user-attachments/assets/85c9ff90-a60d-4b65-ab83-dc510b5745f3)

configuration système :

![image3](https://github.com/user-attachments/assets/91a80b75-189d-4b3b-a2f1-ea4fc40542e9)

On lui donne 60 GB de stockage pour être sûr de pouvoir contenir Windows :

![image4](https://github.com/user-attachments/assets/c80ac774-ad40-47bb-aad4-8ffda6cd478c)

Une fois crée, on lance la machine, on se login, et on installe virtio.

Attention à bien sélectionner "Windows Server xxxx Standard Evaluation (desktop experience)" lors de l'installation

![image6](https://github.com/user-attachments/assets/a71227ce-8f45-4359-8d39-135c8b9957fa)

Dans le local serveur, on ajoute un nom à notre AD ainsi qu'une timezone adéquate.

# configuration générale

IP : 10.3.0.11

Hardware virtuel : 1 cœur, 8192 MB de RAM, 60 GB de disque

# Services

## DHCP

pools :

### VLAN 10 :

![image8](https://github.com/user-attachments/assets/d5cc005f-7c48-462f-b39c-764318ca6cb0)

IPs de 10.2.10.10 à 10.2.10.110

Gateway : 10.2.10.254

DNS : 8.8.8.8

### VLAN 20 :

IPs de 10.2.20.10 à 10.2.20.110

Gateway : 10.2.20.254

DNS : 8.8.8.8

## DNS

Nous avons configuré des hosts pour la résolution DNS.

![image9](https://github.com/user-attachments/assets/46bf4f16-34a8-4989-bcdc-7ddc821bd7de)


## NTP

On a configure un service NTP pour assurer la synchronisation des horloges des machines

On choisit bien la time zone "(UTC+01:00) Brussels".

Dans les GPO nous avons ajouté pour nos utilisateurs des rôles NTP pour que les clients puissent se synchroniser.

## File Server

Le File Serveur a été configuré pour donner accès aux utilisateurs aux différentes ressources.

# Rôles FSMO

Les rôles sont configurés avec Manage > add Roles and Features

Le serveur a les rôles :

* Schema Master

* Domain Naming Master

* RID Master

* PDC Emulator

* Infrastructure Master (Maître d’infrastructure)

# GPO

Notre domaine est bephec.org

Nous avons créé deux OU :

![image10](https://github.com/user-attachments/assets/549bbe33-ec80-400a-8b49-cbf1dbd43d2d)

## groupe EMPLOYEES

Policies :

## groupe IT

Policies :

## groupe Utilisateur

Policies :

* On demande une complexité minimum pour les mots de passe

* ON autorise les connexions RDP à distance avec "Allow users to connect remotely by using Remote Desktop Services"

* Pour le NTP on utilise be.pool.ntp.org comme serveur NTP

Comprend les groupes EMPLOYEES et IT

# Sécurité

## Antivirus

# Bibliographie

https://learn.microsoft.com/en-us/answers/questions/1659509/group-policy-enable-remote-desktop-on-pcs-select-a


