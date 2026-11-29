# Matrice de Flux Réseau (Politique Deny-by-Default)

Ce document recense l'ensemble des flux réseau autorisés et bloqués sur le pare-feu **OPNsense** de l'infrastructure. Conformément à la politique **Deny-by-Default**, tout flux non explicitement mentionné ci-dessous est rejeté par la règle finale `Deny All` de chaque interface.

## Architecture des VLANs

* **VLAN10_MGMT** (`10.10.10.0/24`) : Réseau d'administration et supervision (ex. `10.10.10.11` - Serveur Zabbix).
* **VLAN20_SERVEURS** (`10.10.20.0/24`) : Serveurs d'infrastructure (ex. `10.10.20.10` - Windows Server / AD).
* **VLAN30_POSTES** (`10.10.30.0/24`) : Postes clients utilisateurs (ex. `10.10.30.13` - Client Windows).
* **VLAN40_ATTAQUANT** (`10.10.40.0/24`) : Zone isolée dédiée aux tests d'intrusion (Kali Linux).
* **WAN** : Accès externe / Internet et terminaison VPN WireGuard.

---

## Matrice des flux autorisés

| Interface (Source) | Source | Destination | Port | Protocole | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WAN** | `Any` (Externe) | `WAN address` | `51820` | `UDP` | **Pass** | Connexion entrante au tunnel VPN WireGuard pour l'administration distante sécurisée |
| **WireGuard (VPN)** | `Réseau VPN` | `VLAN10_MGMT network` | `443, 80, 22` | `TCP` | **Pass** | Accès distant aux interfaces d'administration et de supervision (OPNsense, Zabbix) via le tunnel chiffré |
| **VLAN10_MGMT** | `10.10.10.11` | `10.10.20.10` | `10050` | `TCP` | **Pass** | Interrogation de l'agent Zabbix sur le serveur (`VLAN20`) par le serveur Zabbix (`VLAN10`) |
| **VLAN10_MGMT** | `10.10.10.11` | `10.10.30.13` | `10050` | `TCP` | **Pass** | Interrogation de l'agent Zabbix sur le poste client (`VLAN30`) par le serveur Zabbix (`VLAN10`) |
| **VLAN20_SERVEURS** | `10.10.20.10` | `10.10.10.11` | `10051` | `TCP` | **Pass** | Remontée active des métriques et logs Zabbix Trapper vers le serveur de supervision |
| **VLAN20_SERVEURS** | `VLAN20_SERVEURS network` | `VLAN30_POSTES network` | `*` (Tous) | `Any` | **Pass** | Communication des serveurs vers les postes clients |
| **VLAN30_POSTES** | `VLAN30_POSTES network` | `10.10.20.10` | `*` (Tous) | `Any` | **Pass** | Accès des postes clients aux services du serveur (`10.10.20.10` : AD, DNS, partages) |
| **VLAN30_POSTES** | `10.10.30.13` | `10.10.10.11` | `10051` | `TCP` | **Pass** | Remontée active de l'agent Zabbix du poste client vers le serveur Zabbix |
| **VLAN30_POSTES** | `VLAN30_POSTES network` | `VLAN20_SERVEURS network` | `*` (Tous) | `Any` | **Pass** | Accès des postes clients au réseau des serveurs |
| **LAN** | `LAN network` | `*` (Any) | `*` (Tous) | `IPv4/IPv6` | **Pass** | Règle d'administration locale par défaut (anti-lockout) |

---

## Règles de cloisonnement et blocage (Deny-by-Default)

| Interface (Source) | Source | Destination | Port | Protocole | Action | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN40_ATTAQUANT** | `VLAN40_ATTAQUANT network` | `VLAN10_MGMT network` | `*` | `Any` | **Block** | Isolation stricte : interdiction d'accéder au réseau d'administration depuis Kali |
| **VLAN40_ATTAQUANT** | `VLAN40_ATTAQUANT network` | `Any` | `*` | `Any` | **Block** | Règle finale *Deny All* : blocage de tout trafic sortant non autorisé depuis la zone attaquant |
| **VLAN10_MGMT / 20 / 30** | `Any` | `Any` | `*` | `Any` | **Block** | Règle finale *Deny All* appliquée en bas de chaque interface VLAN |
