# **Rapport du Matin – Jour 1 (03/02/2025)**

---

## **1. Mise en place de la charte (8h30 - 10h00)**

### **Objectif :**
La première partie de la matinée a été consacrée à l'élaboration de la **charte de groupe** pour structurer notre collaboration et définir les règles de fonctionnement tout au long de la semaine.

### **Détails des actions réalisées :**

- **Élaboration de la charte collective :**
  - Définition des **règles internes** :
    - Engagement à la **présence quotidienne** et à la **ponctualité**.
    - Règles de **communication respectueuse** et gestion proactive des conflits.
    - Obligation de tenir à jour les **time sheets** et de documenter chaque tâche réalisée.
  - **Organisation des canaux de communication** :
    - **Discord** pour la communication interne rapide (messages texte, appels vocaux) et le **partage des fichiers**.
    - **Teams** pour les échanges avec les professeurs et les réunions officielles.
  - **Gestion documentaire et partage de fichiers** :
    - Utilisation de **GitHub** pour le versionnage des configurations, scripts, et documentation technique.
    - Tous les **fichiers non techniques** (captures d’écran, documents de travail) sont partagés et organisés dans des **canaux dédiés sur Discord**.
  - **Livrables et deadlines** :
    - Résumés journaliers et time sheets remis chaque jour avant **18h00**.
    - La charte a été finalisée et remise aux professeurs à **9h50**, débloquant l'accès au matériel.

---

## **2. Mise en place des outils de gestion de projet (10h00 - 10h15)**

### **Objectif :**
Faciliter la gestion des tâches et le suivi de l’avancement du projet grâce à des outils collaboratifs.

### **Outils choisis :**

- **Kanban (hébergé sur GitHub Projects)** :
  - Organisation des tâches selon les colonnes :
    - **À faire (To Do)** : Tâches planifiées mais non entamées.
    - **En cours (In Progress)** : Tâches en cours de réalisation.
    - **Fait (Done)** : Tâches finalisées.
  - Suivi des priorités avec des étiquettes (Sécurité, Infrastructure, Web, etc.).

- **GitHub** :
  - Dépôt centralisé pour le code, les configurations et la documentation technique.
  - Utilisation du **Wiki GitHub** pour la documentation détaillée de chaque étape du projet.

- **Discord** :
  - Communication interne rapide via des **canaux thématiques** (Sécurité, Web, Infrastructure).
  - Partage de **fichiers non techniques** (images, schémas, documents de travail).
  - Coordination vocale pour les réunions informelles et les discussions techniques.

- **Teams** :
  - Plateforme officielle pour les communications avec les professeurs.
  - Organisation des réunions de suivi et présentation de l’infrastructure.

## **Suivi du Temps avec Clockify**

Afin de garder une trace des différentes tâches réalisées tout au long du projet, nous avons choisi d'utiliser **Clockify**. Cet outil nous permet de suivre le temps consacré à chaque activité de manière simple et collaborative.

### **Objectif de l'utilisation de Clockify :**

- **Suivi indicatif** : Le temps passé sur les tâches sera suivi à titre informatif uniquement.
- **Transparence** : Faciliter la visualisation de l'avancement des différentes parties du projet.
- **Organisation** : Aider à identifier les tâches qui nécessitent plus de temps que prévu afin de mieux ajuster notre planning si nécessaire.
---

## **3. Réflexion sur l'infrastructure (10h15 - 12h00)**

### **Objectif :**
Planifier l’infrastructure réseau à déployer en tenant compte des exigences de sécurité, de performance et de la collaboration intergroupes.

### **Détails des actions réalisées :**

1. **Première ébauche de la topologie réseau :**


## **4. Rassemblement des informations et Mise à jour du wiki**
Afin de rassembler les informations et les avancées sur le projets, une esquisse de wiki a été mise en place.
1. **Création des pages :**

![image](https://github.com/user-attachments/assets/e1e2fb8a-18e5-4d2a-bb21-820882abbe9b)

## **5. Réflexion sur l'application Web**
1. **Technologies choisies**
* **Frontend :** _React_
* **Backend :** _ExpressJs_
# **Rapport de l'après midi – Jour 1 (03/02/2025)**
## **1. Mise en place du site web**
L’après-midi a été consacré à la création d’un premier site statique.
- Le site présente **différentes formations**, affichées sous forme de liste.
- **Un seul utilisateur** est disponible pour le moment.
- **Un système de suivi de formation a été intégré, mais il reste encore statique et nécessitera des améliorations futures.**
## **2. Création du logo**
- Un logo a été conçu à l’aide des outils **Canva** et **Photopea**.
- Ce logo représente l’identité visuelle de l’entreprise et sera utilisé pour l’ensemble des documents et supports du projet.
![Ephec nobackground](https://github.com/user-attachments/assets/ed4385ce-c863-4208-a820-8552391c38ae)

## **3. Mise en place de la topologie du réseau**
- **Un premier schéma de topologie réseau** a été défini, incluant les principaux composants nécessaires au bon fonctionnement de l’infrastructure.
- **La répartition des équipements et des services** a été discutée, et des ajustements seront apportés en fonction des tests réalisés.
![Sans-titre-2025-02-04-0908](https://github.com/user-attachments/assets/d8240f79-e04e-4178-8870-bce507e85b65)

## **4. Tentative d’initialisation de PfSense**
- Une première tentative d’installation et d’initialisation de **PfSense** a été réalisée.
- Des problèmes techniques ont été rencontrés, nécessitant des corrections et des tests supplémentaires lors des prochaines sessions.
## **5. Réunion et call Teams**
Nous avons eu une réunion sur Teams avec M. Schalkwijk afin de discuter de notre avancée et d’optimiser notre approche pour la suite du projet.
- Cette réunion nous a aidés à **améliorer notre topologie réseau**, en clarifiant certains choix techniques et en apportant des ajustements nécessaires pour une meilleure organisation.
- Grâce aux conseils reçus, nous avons pu **fixer nos idées et établir une stratégie claire** pour débuter efficacement **le Jour 2**.
- Les échanges ont permis d'anticiper certains défis et d’adopter **une approche plus structurée** pour la mise en place des différents éléments du projet.

# **Rapport du Matin – Jour 2 (04/02/2025)**
## **Réunion à 9h30**

### **Ordre du jour :**
- Prise des présences  
- **Annonce :** mise en place d’un **VPN** par l’équipe infrastructure.  
  ➔ Tous les membres doivent suivre la procédure pour obtenir un accès à l’infrastructure via ce VPN.  
- **Information :** réunion prévue avec le **groupe A** à **14h00**.  
- **Rappel** sur la **topologie réseau** pour aligner tout le monde.  
- **Objectif principal de la journée :**  
  ➔ Garantir la **connectivité** pour l’ensemble des membres.  

---

### **Objectifs de la matinée :**
- **Équipe infrastructure :**  
  ➔ Rendre **Proxmox** opérationnel pour permettre l’accès aux serveurs et aux machines virtuelles.  
  ➔ Configuration des SL3.
- **Lilian, Gaspard, Édouard :**  
  ➔ Débuter le **déploiement du serveur web** dès que les accès seront attribués.  
- **Alexis et Louis :**  
  ➔ Travailler sur le **déploiement de l’Active Directory**.  
- **Aurélien et Fabian :**  
  ➔ Mise en place du **monitoring**.  

---

### **Architecture des machines :**
- **1 serveur Proxmox** dédié à la **DMZ**  
- **1 serveur** pour le **pare-feu**  
- **1 serveur Proxmox** pour l’environnement **trusted**  
- **1 serveur en cluster** pour la **DMZ**

# **Rapport de l'Après-midi – Jour 2 (04/02/2025)**  
## **Pas de réunion tenue**

### **Raison :**  
La réunion initialement prévue n’a pas pu être tenue en raison de nombreux problèmes rencontrés lors du **déploiement de l’infrastructure physique**.
Les avancées n'étaient pas suffisante pour admettre une évolution sur l'infrastructure et tenir les membres au courant.

---

## **Avancées malgré les difficultés :**

### **Mise en place du VPN :**  
- **État :** En dépit des problèmes techniques, la mise en place d’un **VPN** a été réalisée avec succès.  
- **Fonctionnalités :**  
  ➔ Le VPN propose des **accès différenciés** selon les différentes **équipes** (*teams*).

### **Gestion des accès et des certificats :**  
- **Distribution :** Les **certificats** nécessaires ont été distribués à chaque membre.  
- **Action requise :**  
  ➔ Chaque membre devra configurer correctement son client **OpenVPN** afin d’assurer une connexion **sécurisée** et **fonctionnelle**.

---

## **Actions à venir :**
- Résolution des **problèmes techniques** sur l’infrastructure physique.
- **Contrôle et validation** des configurations VPN par chaque équipe.


## **Réunion avec la groupe A  à 14h :**
### Les grandes lignes :
- Discussion autour des **topologies réseau** respectives des deux entreprises.  
- Échange sur les méthodes pour établir une **connectivité** entre les deux structures.  
  ➔ La première idée envisagée serait la mise en place d’un **trust** entre les domaines.  
- Points en suspens :  
  ➔ Il reste à définir les **ressources à partager** et les **droits d’accès** à accorder pour chaque entité.

---
# **Rapport du Matin – Jour 3 (05/02/2025)** 
## **Réunion à 10h**

### **Ordre du jour :**  
- Répartition des tâches pour la journée.  
- Suivi des problèmes de connectivité rencontrés la veille.  
- Coordination des équipes sur les déploiements en cours.

---

## **Avancées et Répartition des tâches :**

### **Équipe 1 : Mise en place du site web (DMZ)**  
- **Tâche :** Déploiement du site web et configuration du **reverse proxy** dans la **DMZ**.  
- **Objectif :** Héberger une **page web statique** depuis la DMZ.  
- **Accès :** Le travail est effectué en **remote** grâce à l’accès établi sur la DMZ.

### **Équipe 2 : Déploiement de l'Active Directory (Trusted)**  
- **Tâche :** Déploiement de l’**Active Directory** via une **connexion physique** depuis le **switch L3** sur **Proxmox**.  
- **Problème :** Impossibilité de déployer l'AD via la **connexion VPN** sur l’environnement **trusted** en raison de problèmes de connectivité.  
- **Suivi :** L’équipe **infrastructure** est en cours d’investigation pour identifier et résoudre le problème de connectivité.

### **Équipe 3 : Mise en place du système de Syslog et Monitoring**  
- **Tâche :** Recherche d’informations et rédaction d’un **rapport** sur le déploiement d’un système de **Syslog** et de **monitoring**.

---

## **Actions à venir :**
- **Équipe infrastructure :**  
  ➔ Résoudre les problèmes de connectivité VPN sur l’environnement trusted.  
- **Toutes les équipes :**  
  ➔ Avancer sur les déploiements respectifs et préparer un point d’avancement pour la réunion de l’après-midi.
# **Rapport de l'après midi – Jour 3 (05/02/2025)**  
## **Ordre du jour :**  
- Mise en commun des avancées.  
- Définition des tâches restantes.  
- Planification des actions à réaliser ce soir et demain matin.  
- Objectifs à atteindre d’ici demain midi.  

---

## **Synthèse des avancées et objectifs :**

### **Monitoring :**  
- **État actuel :** Le serveur de monitoring est **fonctionnel**.  
- **Objectif pour demain midi :** Avoir une **version présentable** en monitorant **au moins une machine**.  
- **Documentation :** Mise à jour **à chaque avancement**.  
- **Prochaine étape :** Poursuivre la recherche sur le **déploiement du service**.

---

### **Web :**  
- **État actuel :**  
  - Tout fonctionne sous **HTTP**.  
  - **Proxy** et **reverse proxy** sont opérationnels.  
- **Objectif :** Passer l’ensemble en **HTTPS**.  
  - Problème : Il manque les **ressources records** au niveau du **DNS**.  
- **Planification :**  
  - **Aucune intervention ce soir**.  
  - Implémentation prévue **demain matin**.  
  - Objectif idéal : Terminer pour **demain midi** (incertitude).  
- **Documentation :** **Quasi complète**, pas de pression à ce niveau.

---

### **Infrastructure :**  
- **Avancées :** VPN totalement fonctionnel pour chaque équipe donnant les accès nécessaires aux bons déploiement de leurs services. Accès à internet sur toute l'infra et en VPN, Configuration du SL3 fonctionnel, il a été également implémenté dans l'infrastructure.
- **Échéance :** À terminer pour **jeudi soir**.  
- **Tâches restantes :**  
  - Implémenter les **VLANs** pour la **zone interne**.  
  - Créer un **DNS admin**.  
  - Ajuster les **règles du pare-feu**.  
  - Mettre en place un **bastion**.  
  - Mettre à jour le **schéma d’infrastructure**.  
  - **Ajouter un second SL3** à l’infrastructure (prévu pour demain matin).  
- **Gestionnaire de mots de passe :** Optionnel, sera fait **en dernier si le temps le permet**.  
- **Documentation :** Pas encore finalisée, mais **pas d’urgence** pour ce soir.

---

### **Active Directory :**  
- **Objectifs pour ce soir :**  
  - Finaliser la **liaison avec un serveur NTP externe**.  
  - Tester **DNS** et **DHCP**.  
- **Objectifs pour jeudi soir :**  
  - **File Server**.  
  - **Antivirus**.  
  - **GPO**.  
  - **FSMO**.  
- **Documentation :** **Quasi inexistante**, rédaction prévue **ce soir**.

---

### **Sécurité :**  
- **État actuel :** **Aucune documentation** disponible.  

---

## **Actions à venir :**  
- **Ce soir :**  
  - Finalisation de l’**Active Directory**.  
  - Rédaction de la documentation **AD**.  
- **Demain matin :**  
  - Passage en **HTTPS** du site web.  
  - Ajout du **deuxième SL3** à l’infrastructure.  
- **Demain midi :**  
  - Présentation d’une **première version fonctionnelle du monitoring**.  
- **D’ici jeudi soir :**  
  - Finalisation des tâches liées à **l’infrastructure et l’Active Directory**.  

---

# **Rapport du Matin – Jour 4 (06/02/2025)**## **Ordre du jour :**    
- Définition des tâches restantes.  
- Planification des actions à réaliser aujourd'hui.  
- Objectifs à atteindre d’ici cette après-midi.  

---

## **Synthèse des avancées et objectifs :**

### **Monitoring :**  
- **État actuel :** Le serveur de monitoring est **fonctionnel**.  
- **Objectif pour cette après-midi :** Avoir une **version présentable** en monitorant **au moins une machine** et installer l'agent dans **chaque zone du réseau**.  
- **Documentation :** Mise à jour **à chaque avancement**.  

---

### **Web :**  
- **État actuel :**  
  - Tout fonctionne sous **HTTP**.  
  - **Proxy** et **reverse proxy** sont opérationnels.  
- **Objectif :** Passer l’ensemble en **HTTPS**.  
- **Documentation :** **Quasi complète**, pas de pression à ce niveau.

---

### **Infrastructure :**  
- **Échéance :** À terminer pour **jeudi soir**.  
- **Tâches restantes :**  
  - Implémenter les **VLANs** pour la **zone interne**.  
  - Créer un **DNS admin**.  
  - Ajuster les **règles du pare-feu**.  
  - Mettre en place un **bastion**.  
  - Mettre à jour le **schéma d’infrastructure**.  
  - **Ajouter un second SL3** à l’infrastructure (prévu pour demain matin).  
- **Gestionnaire de mots de passe :** Optionnel, sera fait **en dernier si le temps le permet**.  
- **Documentation :** Pas encore finalisée, mais **pas d’urgence** pour ce soir.

---

### **Active Directory :**  
- **Objectifs pour cette après-midi :**  
  - **File Server**.  
  - **Antivirus**.  
  - **GPO**.  
  - **FSMO**.  
- **Documentation :** **Quasi inexistante**, rédaction prévue .

---

## **Actions à venir :**  
- Finalisation de l’**Active Directory**.  
- Rédaction de la documentation **AD**.  
- Passage en **HTTPS** du site web.  
- Pas d'ajout du **deuxième SL3** à l’infrastructure par peur de problème.  
- Présentation d’une **première version fonctionnelle du monitoring**.  

---
# **Rapport de l'après midi – Jour 4 (06/02/2025)**
## **Ordre du jour :**  
- Mise en commun des avancées.  
- Définition des tâches restantes.  
- Planification des actions à réaliser ce soir et demain matin.  
- Objectifs à atteindre d’ici demain midi.  

---

## **Synthèse des avancées et objectifs :**

### **Monitoring :**  
- **État actuel :** Le serveur de monitoring est **fonctionnel**.  
- **Objectif pour demain midi :** Avoir une **version présentable** en monitorant **au moins une machine**.  
- **Documentation :** Mise à jour **à chaque avancement**.  
- **Prochaine étape :** Poursuivre la recherche sur le **déploiement du service**.

---

### **Web :**  
- **État actuel :**  
  - Tout fonctionne sous **HTTP**.  
  - **Proxy** et **reverse proxy** sont opérationnels.  
- **Objectif :** Passer l’ensemble en **HTTPS**.  
  - Problème : Il manque les **ressources records** au niveau du **DNS**.  
- **Planification :**  
  - **Aucune intervention ce soir**.  
  - Implémentation prévue **demain matin**.  
  - Objectif idéal : Terminer pour **demain midi** (incertitude).  
- **Documentation :** **Quasi complète**, pas de pression à ce niveau.

---

### **Infrastructure :**  
- **Avancées :** VPN totalement fonctionnel pour chaque équipe donnant les accès nécessaires aux bons déploiement de leurs services. Accès à internet sur toute l'infra et en VPN, Configuration du SL3 fonctionnel, il a été également implémenté dans l'infrastructure.
- **Échéance :** À terminer pour **jeudi soir**.  
- **Tâches restantes :**  
  - Implémenter les **VLANs** pour la **zone interne**.  
  - Créer un **DNS admin**.  
  - Ajuster les **règles du pare-feu**.  
  - Mettre en place un **bastion**.  
  - Mettre à jour le **schéma d’infrastructure**.  
  - **Ajouter un second SL3** à l’infrastructure (prévu pour demain matin).  
- **Gestionnaire de mots de passe :** Optionnel, sera fait **en dernier si le temps le permet**.  
- **Documentation :** Pas encore finalisée, mais **pas d’urgence** pour ce soir.

---

### **Active Directory :**  
- **Objectifs pour ce soir :**  
  - Finaliser la **liaison avec un serveur NTP externe**.  
  - Tester **DNS** et **DHCP**.  
- **Objectifs pour jeudi soir :**  
  - **File Server**.  
  - **Antivirus**.  
  - **GPO**.  
  - **FSMO**.  
- **Documentation :** **Quasi inexistante**, rédaction prévue **ce soir**.

---

### **Sécurité :**  
- **État actuel :** **Aucune documentation** disponible.  

---

## **Actions à venir :**  
- **Ce soir :**  
  - Finalisation de l’**Active Directory**.  
  - Rédaction de la documentation **AD**.  
- **Demain matin :**  
  - Passage en **HTTPS** du site web.  
  - Ajout du **deuxième SL3** à l’infrastructure.  
- **Demain midi :**  
  - Présentation d’une **première version fonctionnelle du monitoring**.  
- **D’ici jeudi soir :**  
  - Finalisation des tâches liées à **l’infrastructure et l’Active Directory**.  

---

# **Rapport du Matin – Jour 5 (07/02/2025)**

# **Tableau de Présence – Semaine du 03/02 au 07/02/2025**

| **Nom de l'Étudiant**  | **Lundi AM** | **Lundi PM** | **Mardi AM** | **Mardi PM** | **Mercredi AM** | **Mercredi PM** | **Jeudi AM** | **Jeudi PM** | **Vendredi AM** | **Vendredi PM** | **Points Présence** |
|------------------------|--------------|--------------|--------------|--------------|-----------------|-----------------|--------------|--------------|-----------------|-----------------|---------------------|
| HUYBRECHTS Louis       |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| VERVAEREN Lucien       |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| BIERMEZ Nicolas        |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| ZHENG Weili            |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| NEUT Hugo              |      ✅     |       ✅     |      ✅      |      ✅     |        ⚠️       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| POLLART Julien         |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| YANDO Noël             |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| NOPPE Hugo             |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| DERRUINE Gaspard       |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| DELIME Thibault        |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ❌       |     ❌      |      ❌      |                 |                 |                     |
| JACOBS Alexis          |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     | 
| ABRAHAM Louis          |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| LAROY Alex             |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| ADAM Edouard           |      ✅     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| DEVROIE Lilian         |      ⚠️     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| WASIQ Yassa            |      ⚠️      |      ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| LANNOYE Aurélien       |      ⚠️     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     |
| MONÉ CANADELL Fabian   |      ⚠️     |       ✅     |      ✅      |      ✅     |        ✅       |       ✅       |     ✅      |      ✅      |                 |                 |                     

---

### **Légende :**

- ✅ : Présent
- ❌ : Absent (non justifié)
- ⚠️ : Absent (justifié)

---
