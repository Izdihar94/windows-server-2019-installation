# 🖥️ Laboratoire d’Infrastructure Windows Server 2019

## 🎯 Objectif du projet
Ce projet présente la mise en place d’une infrastructure complète sous VMware Workstation Pro, comprenant :

- L’installation et la configuration d’un serveur Windows Server 2019  
- L’installation d’un poste client Windows  
- La création d’un domaine Active Directory  
- La création d’Unités d’Organisation (OU)  
- La création d’utilisateurs  
- La mise en place d’un dossier partagé accessible depuis le client  
- Les tests de connexion et d’accès réseau  

Ce laboratoire reproduit les tâches essentielles d’un administrateur systèmes & réseaux.

---

## 🧩 Architecture du laboratoire

VMware Workstation Pro
│
├── Windows Server 2019 (Contrôleur de domaine)
│     ├── AD DS
│     ├── DNS
│     ├── OU + utilisateurs
│     └── Dossier partagé
│
└── Windows 10 (Poste client)
└── Intégré au domaine **entreprise.local**

---

## ⚙️ Étapes réalisées

### 🔧 1. Installation et configuration du serveur Windows Server 2019
- Création de la machine virtuelle  
- Installation du système  
- Configuration IP statique  
- Renommage du serveur  
- Installation des rôles AD DS et DNS  
- Promotion en contrôleur de domaine  
  → Domaine créé : **entreprise.local**

---

### 🖥️ 2. Installation et configuration du poste client Windows
- Création de la VM Windows 10  
- Installation du système  
- Configuration réseau  
- Intégration du poste client au domaine **entreprise.local**  
- Test de connexion avec un utilisateur du domaine  

---

### 🧱 3. Active Directory
- Création d’Unités d’Organisation (OU)  
- Création d’utilisateurs dans les OU  
- Organisation hiérarchique du domaine  
- Vérification des connexions depuis le poste client  

---

### 📁 4. Mise en place d’un dossier partagé
- Création d’un dossier partagé sur le serveur  
- Attribution des droits NTFS  
- Attribution des droits de partage  
- Accès au dossier depuis le poste client  
- Test d’écriture/lecture  

---

## 📸 Captures d’écran
Les captures d’écran du projet se trouvent dans le dossier :  
`/Projet de laboratoire`

---

## 📚 Ressources incluses
- Notes de configuration  
- Mémos techniques  
- Checklists d’installation  
- Captures d’écran détaillées  

---

## 👩‍💻 Auteur
**Izdihar**  
Ingénieure Systèmes & Réseaux — Portfolio IT
**Izdihar**  
Administratrice Systèmes & Réseaux — Portfolio IT
