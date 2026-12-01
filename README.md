<img width="2720" height="2240" alt="architecture_reseau_mini_si" src="https://github.com/user-attachments/assets/556310cb-1506-4540-8f41-4dcbf69610b9" />
# 🛡️ Mini-SI d'Entreprise Durci, Supervisé et Restaurable

## À quoi sert ce projet ?

Ce dépôt documente la conception, le déploiement et l'exploitation d'un **Système d'Information (SI) d'entreprise complet** virtualisé sous **Proxmox VE** (optimisé sous contrainte matérielle stricte de 16 Go de RAM). 

Il reproduit une architecture de production réaliste intégrant la segmentation réseau, le filtrage périmétrique, la gestion centralisée des identités, le durcissement des systèmes, la détection d'intrusions, l'automatisation des déploiements et la reprise d'activité après sinistre. L'ensemble de l'infrastructure est pensé pour être auditable, résilient face aux cyberattaques et entièrement reproductible via l'Infrastructure as Code (IaC).

---

## Ce que l'on apprend en le mettant en place

La construction de cette infrastructure permet de maîtriser l'ensemble du cycle de vie d'un environnement système, réseau et sécurité :

* **Architecture & Segmentation Réseau :** Concevoir un plan d'adressage IP sans chevauchement, isoler les flux en 4 VLANs distincts (Management, Serveurs, Postes, Attaquant), appliquer une politique de filtrage stricte *deny-by-default* sous **OPNsense**, sécuriser les accès distants via **WireGuard** et déployer une sonde IDS **Suricata**.
* **Administration & Durcissement Windows (Active Directory) :** Déployer un domaine **Windows Server 2022** (AD DS, DNS, DHCP), structurer les Unités d'Organisation (OU) selon le principe du moindre privilège, appliquer des **GPO** de sécurité (référentiel CIS, désactivation SMBv1/NTLMv1, audit avancé), gérer les mots de passe administrateurs locaux avec **LAPS**, déployer une **PKI interne (AD CS)** et mesurer la réduction de la surface d'attaque avec **PingCastle**.
* **Services Linux & Sécurisation Applicative :** Déployer des services légers dans des conteneurs **LXC Debian 12** (serveur web, MariaDB, **GLPI**), sécuriser les accès SSH (clés Ed25519), chiffrer les communications en **HTTPS/LDAPS** via la PKI interne, interconnecter les applications à l'annuaire Active Directory et auditer le durcissement système avec **Lynis**.
* **Supervision, SIEM & Détection (Blue Team) :** Centraliser les journaux systèmes et **Sysmon** dans **Wazuh**, superviser la disponibilité et la consommation des ressources avec **Zabbix** et **Grafana**, et rédiger des règles de détection personnalisées corrélées au référentiel **MITRE ATT&CK**.
* **Automatisation & Réponse à Incident (SOAR / IaC) :** Industrialiser la configuration des machines avec **Ansible** (rôles idempotents et gestion des secrets via **Ansible Vault**), valider la qualité du code via un pipeline **CI GitHub Actions** (`ansible-lint`, `yamllint`) et automatiser la remédiation (création de ticket GLPI et blocage d'IP via l'API OPNsense sur alerte critique).
* **Tests d'Intrusion & Purple Team :** Exécuter des scénarios d'attaque réels depuis **Kali Linux** (reconnaissance, brute force, password spraying, Kerberoasting, injection SQL, persistance), mesurer le taux de couverture et les délais de détection, affiner les règles SIEM et rédiger des *write-ups* d'analyse d'incident.
* **Plan de Reprise d'Activité (PRA) :** Mettre en place une politique de sauvegarde chiffrée (`vzdump`), simuler une perte critique de service (contrôleur de domaine ou base de données) et mesurer en conditions réelles les indicateurs **RTO** (*Recovery Time Objective*) et **RPO** (*Recovery Point Objective*).
```[cite: 2, 3, 4, 5, 6, 7]
