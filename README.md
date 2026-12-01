<img width="2720" height="2240" alt="architecture_reseau_mini_si" src="https://github.com/user-attachments/assets/556310cb-1506-4540-8f41-4dcbf69610b9" />
# 🛡️ Mini-SI d'Entreprise Durci, Supervisé et Restaurable

## À quoi sert ce projet ?

Ce dépôt documente l'architecture, le déploiement et l'exploitation d'un **Système d'Information (SI) d'entreprise complet** virtualisé sous **Proxmox VE**. 

Il reproduit un environnement de production réaliste répondant aux exigences des équipes d'infrastructure et de sécurité : cloisonnement réseau strict, filtrage périmétrique, gestion centralisée des identités et des accès, durcissement des systèmes, détection d'intrusions, automatisation des déploiements et reprise d'activité après sinistre. L'ensemble de l'infrastructure est conçu pour être auditable, résilient face aux cybermenaces et entièrement reproductible via l'Infrastructure as Code (IaC).

---

## Prérequis techniques

Pour déployer et reproduire cette infrastructure dans des conditions optimales, les éléments suivants sont nécessaires :

* **Environnement de virtualisation :** Un serveur ou poste hôte sous **Proxmox VE**.
* **Images systèmes & modèles (ISO / LXC) :**
  * Pare-feu : **OPNsense**.
  * Systèmes Windows : **Windows Server 2022** et **Windows 10/11** (versions d'évaluation officielles).
  * Conteneurs & Linux : Modèle LXC **Debian 12**.
  * Sécurité & Supervision : **Wazuh** (serveur SIEM) et **Kali Linux** (poste d'audit et de simulation d'attaques).
* **Outils d'automatisation et de versioning :** Un poste d'administration équipé de **Git**, **Ansible** (avec `ansible-lint` et `yamllint`) et d'un éditeur de schémas d'architecture (**draw.io** ou **Mermaid**).
* **Connaissances de base :** Notions fondamentales en adressage IP/VLAN, administration système Linux/Windows et manipulation de lignes de commande.

---

## Ce que l'on apprend en le mettant en place (Compétences recherchées en entreprise)

La réalisation de ce projet développe des savoir-faire directement transposables en environnement de production pour des postes d'**Administrateur Systèmes et Réseaux**, d'**Ingénieur Infrastructure** ou d'**Analyste SOC / Cybersécurité** :

* **Architecture Réseau & Sécurité Périmétrique :**
  * Concevoir un plan d'adressage IP structuré et segmenter un SI en 4 zones de confiance distinctes (**VLANs** : Management, Serveurs, Postes, Attaquant) afin de limiter la propagation latérale en cas de compromission.
  * Appliquer une politique de filtrage stricte *deny-by-default* sous **OPNsense** à partir d'une matrice de flux documentée et justifiée.
  * Sécuriser les accès distants d'administration via un tunnel VPN **WireGuard** et déployer une sonde de détection d'intrusion réseau (IDS) **Suricata** avec analyse des alertes.

* **Administration Active Directory, Durcissement & PKI :**
  * Déployer et structurer un domaine **Windows Server 2022** (AD DS, DNS, DHCP) en appliquant le principe du moindre privilège (séparation des comptes d'administration et utilisateurs, Unités d'Organisation par rôle).
  * Mettre en conformité le parc via des **GPO** alignées sur les bonnes pratiques **CIS** (politiques de mots de passe, verrouillage de compte, désactivation des protocoles obsolètes SMBv1/NTLMv1, audit avancé).
  * Éliminer le risque lié aux mots de passe locaux partagés grâce au déploiement de **LAPS** et déployer une infrastructure à clés publiques interne (**AD CS**) pour chiffrer les échanges métiers (HTTPS, LDAPS).
  * Conduire des audits de sécurité **PingCastle** avant et après durcissement pour mesurer concrètement la réduction de la surface d'attaque.

* **Déploiement de Services Linux & Intégration SSO/LDAP :**
  * Administrer des services applicatifs légers et isolés sous conteneurs **LXC Debian 12** (serveur web, base de données MariaDB, outil de gestion de parc et de ticketing **GLPI**).
  * Sécuriser les accès d'administration Linux (authentification par clés **Ed25519**, durcissement SSH, pare-feu local), raccorder les applications à l'annuaire Active Directory via **LDAPS** et valider la posture de sécurité avec l'outil d'audit **Lynis**.

* **Observabilité, SIEM & Détection d'Incidents (Blue Team) :**
  * Centraliser et corréler les journaux d'événements systèmes et **Sysmon** dans le SIEM **Wazuh** pour disposer d'une visibilité complète sur l'activité du domaine et des serveurs Linux.
  * Superviser la disponibilité, les performances et les seuils critiques de l'infrastructure via **Zabbix** et **Grafana** (alerting sur ressources et état des services).
  * Écrire des règles de détection personnalisées cartographiées sur le référentiel **MITRE ATT&CK** pour identifier les attaques courantes (brute force, password spraying, Kerberoasting, élévation de privilèges, modification de GPO, injection SQL).

* **Automatisation (IaC), CI/CD & Réponse Automatisée (SOAR) :**
  * Industrialiser le déploiement et le durcissement des serveurs avec **Ansible** via des rôles modulaires et idempotents, tout en protégeant les données sensibles avec **Ansible Vault**.
  * Garantir la qualité et la maintenabilité du code d'infrastructure grâce à une intégration continue (**GitHub Actions** avec `ansible-lint` et `yamllint`).
  * Développer des scripts de réponse automatisée (*SOAR*) capables, dès la détection d'une alerte critique dans Wazuh, de créer un ticket d'incident dans **GLPI** et de bloquer automatiquement l'IP attaquante sur le pare-feu via l'**API OPNsense** (avec gestion de liste blanche).

* **Validation Offensive & Démarche Purple Team :**
  * Simuler des scénarios d'attaque réalistes depuis **Kali Linux** (reconnaissance Nmap, force brute Hydra, Kerberoasting, mouvements latéraux, persistance) pour éprouver l'efficacité réelle des défenses.
  * Mesurer le taux de couverture **MITRE ATT&CK** et les délais de détection (*Mean Time to Detect*), corriger les angles morts des règles SIEM et rédiger des rapports d'analyse d'incident (*write-ups*) exploitables par une équipe sécurité.

* **Continuité d'Activité & Résilience (PRA) :**
  * Définir et appliquer une politique de sauvegarde automatisée et chiffrée (`vzdump`).
  * Réaliser des exercices de crise en conditions réelles (destruction volontaire d'un contrôleur de domaine ou d'une base de données critique) afin de valider les procédures de restauration et de mesurer objectivement les indicateurs **RTO** (*Recovery Time Objective*) et **RPO** (*Recovery Point Objective*).
```[cite: 2, 3, 4, 5, 6, 7]
