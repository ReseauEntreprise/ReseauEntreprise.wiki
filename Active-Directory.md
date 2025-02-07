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

Nous allons maintenant créer un GPO appelé "Utilisateurs Policy" afin de donner certains droits aux utilisateurs du groupe "utilisateurs" que nous avons créé. Pour ce faire, nous allons dans l'onglet "Tools" puis dans l'option "Group Policy Management".

![386972557-98103140-39f6-4f56-af34-9bf34cccc395](https://github.com/user-attachments/assets/a7e8b878-61ed-471c-b253-22eecfb611d9)


Dans le domaine stu24.lab, nous retrouvons un dossier nommé "Group Policy Objects", nous faisons un clic droit sur celui-ci et choisissons l'option "New".

Nous donnons le nom souhaité au GPO et nous cliquons sur l'option "OK".

Une fois créé, nous pouvons éditer notre GPO pour changer les droits que les utilisateurs du groupe aurons. Pour ce faire, nous faisons un clic droit sur le GPO et nous appuyons sur l'option "Edit".

Nous allons ensuite dans l'onglet "Settings" et faisons à nouveau un clic droit puis choisir l'option "Edit".

## Modification des paramètres NTP

Dans le dossier "Time Providers", nous retrouvons les paramètres NTP.

![386975737-b03637fa-e4da-4d40-8a87-a892ee6e98ed](https://github.com/user-attachments/assets/159cb176-96ec-46e1-a8ee-fca3d383e3f7)

Nous allons activer les 2 paramètres liés au Windows NTP Client en faisant un double clic sur chaque paramètre, puis en cochant l'option "Enabled" sur le pop-up.

Une fois NTP configuré, nous pouvons observer que les deux fichiers de configuration de Windows NTP Client sont activés.

## Ajout d'une politique de complexité de mot de passe

Dans la section "Account Policies", puis dans "Password Policy", nous pouvons retrouver les différentes politiques de complexité de mots de passe.

![386975869-5a3fa78d-8e2e-4fde-86a2-6eb1e26d3b4b](https://github.com/user-attachments/assets/8fb887bf-3fd1-40d7-b86a-fe7f42b6f6f0)

Nous allons activer le paramètre "Password must meet complexity requirements" en faisant un double clic sur le paramètre puis en cochant l'option "Enabled".

![386978428-25bc9921-cc5e-44c2-9af0-51803a547274](https://github.com/user-attachments/assets/5b9da96d-c61b-4f7c-b974-bc6e16c5f2b9)

Nous pouvons ensuite constaté que le paramètre a correctement été activé.

## Activation du RDP pour les utilisateurs

Afin d'autoriser la connexion RDP pour tous les membres du groupe "utilisateurs", nous allons éditer le paramètre "Allow users to connect remotely by using Remote Desktop Services" qui se trouve dans le dossier "Connections" qui se trouve lui-même dans le dossier "Remote Desktop Sessions".

![387123531-e5a9b58f-3a55-4b5b-9f2f-8316cd6af1b6](https://github.com/user-attachments/assets/e96afb3e-7ea5-43bd-88f0-cbaae287c58a)

Nous cochons l'option "Enabled" afin de l'activer.

Nous pouvons ensuite constaté que le paramètre a correctement été activé.

Maintenant que nous avons modifier les différents paramètres de notre GPO, nous allons pouvoir le lié à notre groupe utilisateurs afin que les politiques que nous avons configurés dans le GPO puissent s'appliquer à tous les utilisateurs de ce groupe.

Pour ce faire, nous faisons un clic droit sur l'Organizational Unit "groupes" et choisissons l'option "Link an Existing GPO".

Nous choisissons notre domaine "stu24.lab" et notre GPO "Utilisateurs Policy"

Nous retournons dans notre "Utilisateurs Policy" et dans la partie "Security Filtering", nous pouvons gérer les groupes d'utilisateurs qui peuvent utiliser ce GPO. Nous allons ajouter le groupe "utilisateurs" en appuyant sur l'option "Add".

Nous allons également retirer les "Authenticated Users" pour que seuls les utilisateurs connectés qui font parties du group "utilisateurs" puissent utiliser ce GPO.

Nous pouvons maintenant observer que seul le groupe "utilisateurs" et donc ses utilisateurs ont accès au GPO "Utilisateurs Policy".

Notre domaine est bephec.org

Nous avons créé deux OU :

![image10](https://github.com/user-attachments/assets/549bbe33-ec80-400a-8b49-cbf1dbd43d2d)

## groupe EMPLOYEES

Policies :

* On demande une complexité minimum pour les mots de passe

* ON autorise les connexions RDP à distance avec "Allow users to connect remotely by using Remote Desktop Services"

* Pour le NTP on utilise be.pool.ntp.org comme serveur NTP

## groupe IT

Policies :

* On demande une complexité minimum pour les mots de passe

* ON autorise les connexions RDP à distance avec "Allow users to connect remotely by using Remote Desktop Services"

* Pour le NTP on utilise be.pool.ntp.org comme serveur NTP

## groupe Utilisateur

Comprend les groupes EMPLOYEES et IT

Policies :

* On demande une complexité minimum pour les mots de passe

* ON autorise les connexions RDP à distance avec "Allow users to connect remotely by using Remote Desktop Services"

* Pour le NTP on utilise be.pool.ntp.org comme serveur NTP

# Sécurité

## Antivirus

# Sécurité Active Directory avec Windows Defender

## 📌 Activer Windows Defender sur le Contrôleur de Domaine (DC)

### Vérifier si Defender est actif
```powershell
Get-Service -Name WinDefend
```
Si le statut est **Running**, Defender est actif. Sinon, active-le :
```powershell
Set-MpPreference -DisableRealtimeMonitoring $false
Start-Service -Name WinDefend
```

## 🖥️ Activer Windows Defender sur les Clients du Domaine

### Vérifier l'état de Defender sur un client
```powershell
Get-MpComputerStatus
```
Si **AMRunningMode** est **Normal**, Defender est actif. Sinon, active-le :
```powershell
Set-MpPreference -DisableRealtimeMonitoring $false
Start-Service WinDefend
```

## 🛠️ Déployer Windows Defender via GPO

1. **Ouvre** `gpmc.msc` sur le DC.
2. Va dans :
   ```
   Configuration ordinateur > Stratégies > Modèles d'administration > Composants Windows > Windows Defender Antivirus
   ```
3. **Active** "Activer Windows Defender Antivirus".
4. **Désactive** "Désactiver Windows Defender Antivirus".
5. Applique immédiatement la stratégie avec :
   ```cmd
   gpupdate /force
   ```

## 🔍 Vérifier Defender sur tous les Clients du Domaine
```powershell
$clients = Get-ADComputer -Filter * | Select-Object -ExpandProperty Name
foreach ($client in $clients) {
    Invoke-Command -ComputerName $client -ScriptBlock { Get-MpComputerStatus } -Credential (Get-Credential)
}
```

## 🔄 Déployer les mises à jour via WSUS
1. **Installer WSUS** sur le serveur :
   ```powershell
   Install-WindowsFeature -Name UpdateServices -IncludeManagementTools
   ```
2. Configurer WSUS pour télécharger les mises à jour de Defender.
3. Créer une **GPO** :
   ```
   Configuration ordinateur > Stratégies > Modèles d'administration > Composants Windows > Windows Defender Antivirus > Mises à jour
   ```
4. Active "Définir la source des mises à jour" et indique `http://<Adresse_WSUS>`.

## ✅ Conclusion
- Windows Defender protège les clients et le DC.
- GPO + PowerShell permettent une gestion centralisée.
- WSUS assure les mises à jour sur un réseau restreint.

![2025-02-07_09h47m49s_trusted - Proxmox Virtual Environment — Mozilla Firefox](https://github.com/user-attachments/assets/b4d0e37c-ab3a-4332-8126-88dfd1bc9e1c)
![2025-02-07_09h48m08s_trusted - Proxmox Virtual Environment — Mozilla Firefox](https://github.com/user-attachments/assets/ba7376e9-5dc5-4d4b-a8a0-ad395d6cf0d8)
![2025-02-07_09h51m29s_internal - Proxmox Virtual Environment — Mozilla Firefox](https://github.com/user-attachments/assets/a1c4b512-dbe2-4c8d-a2d7-f7ebaecd7313)
![2025-02-07_10h03m52s_trusted - Proxmox Virtual Environment — Mozilla Firefox](https://github.com/user-attachments/assets/f4dae5af-da8b-48b1-8ecc-2ba2c2811a6e)


# Bibliographie

https://learn.microsoft.com/en-us/answers/questions/1659509/group-policy-enable-remote-desktop-on-pcs-select-a


