# Plan d'action : Projet Infrastructure Ymmo
Ce plan d'action détaille les étapes nécessaires à la mise en place de l'infrastructure réseau et système pour le groupe Ymmo, reliant le siège d'Aix-en-Provence aux 12 agences nationales.

## Phase 1 : Conception & Design
**L'étape de réflexion avant le déploiement technique.**

- [ ] Schéma d'architecture réseau : Modélisation des zones (LAN Siège, LAN Agences, DMZ pour les serveurs Web/DB).

- [ ] Plan d'adressage IP : Calcul des sous-réseaux (Subnetting) pour le siège et les 12 agences afin d'éviter les chevauchements d'IP dans les tunnels VPN.

- [ ] Choix technologiques : Sélection de l'hyperviseur (VirtualBox, VMware, Proxmox) et de la solution de routage (pfSense, OPNsense ou Windows Server).

## Phase 2 : Services Réseaux & Sécurité
**Mise en place des fondations de communication sécurisées.**

- [ ] Configuration du Routeur/Pare-feu : Définition des règles de filtrage (ACL) et du NAT.

- [ ] Tunnel VPN IPSec : Configuration d'une liaison site à site entre le siège et une agence "témoin".

- [ ] Services de base :

    - Configuration du DHCP pour l'attribution dynamique des IP.

    - Configuration du DNS interne pour la résolution de noms de domaine.

## Phase 3 : Infrastructure Windows Server & AD
**Centralisation de la gestion des identités et des accès.**

- [ ] Installation de Windows Server : Promotion du serveur en tant que Contrôleur de Domaine (AD DS).

- [ ] Structure de l'Active Directory : Création de l'arborescence des Unités d'Organisation (OU) par pôles :

    - Direction, Commercial, Communication, RH/Juridique, IT.

- [ ] Stratégies de groupe (GPO) :

    - Automatisation du montage des lecteurs réseau.

    - Application des restrictions de sécurité sur les postes de travail.

## Phase 4 : Serveur de Fichiers & Matrice de Droits
**Mise en œuvre de la politique d'accès aux données.**

- [ ] Création de l'arborescence : Mise en place des dossiers racines sur le serveur de fichiers.

- [ ] Permissions NTFS & Partage : Application de la matrice de droits (Lecture/Écriture vs Lecture seule) selon les groupes AD.

- [ ] Tests d'étanchéité : Vérification stricte des accès (ex: s'assurer que le pôle Commercial n'a aucun accès au dossier RH).

## Phase 5 : Services Avancés & Finalisation
**Pérennisation et surveillance de l'infrastructure.**

- [ ] Stratégie de Sauvegarde : Définition d'un plan de protection des données (méthode 3-2-1).

- [ ] Supervision : Mise en place d'alertes pour monitorer l'état de santé des serveurs et du réseau.

- [ ] Solution Cloud : Rédaction d'une proposition pour une migration hybride (Azure/AWS) pour la haute disponibilité.

## Phase 6 : Documentation & Démonstration
**Finalisation des livrables pour le client.**

- [ ] Rédaction technique : Compilation du guide de configuration, du plan d'adressage et de la liste du matériel.

- [ ] Préparation de la Démo :

    - 1 VM Serveur (Siège).

    - 1 à 2 VM Clients (Agence/Siège).

    - 1 VM Routeur pour simuler l'interconnexion.