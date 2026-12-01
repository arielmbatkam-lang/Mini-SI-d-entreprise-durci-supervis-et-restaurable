# Matrice des flux – Mini-SI

Politique : **Deny-by-Default**, tout flux non listé est bloqué et journalisé.
Plan d'adressage : MGMT 10.10.10.0/24, SERVEURS 10.10.20.0/24, POSTES 10.10.30.0/24, ATTAQUANT 10.10.40.0/24.

## Matrice synthétique (ligne = source, colonne = destination)

| Source ↓ / Dest. → | MGMT | SERVEURS | POSTES | ATTAQUANT | Internet |
|---|---|---|---|---|---|
| **MGMT** | intra-VLAN | Zabbix .11 → AD .10 : 10050/TCP | Zabbix .11 → 10.10.30.13 : 10050/TCP | ✗ | ✓ |
| **SERVEURS** | AD .10 → Zabbix .11 : 10051/TCP | intra-VLAN | ✓ (tout) | ✗ | ✓ |
| **POSTES** | 10.10.30.13 → Zabbix .11 : 10051/TCP | → AD .10 : tout | intra-VLAN | ✗ | ✓ |
| **ATTAQUANT** | ✗ | ✗ | ✗ | intra-VLAN | ✓ |
| **WAN** | → Zabbix .11 : 80/TCP (HTTP) | ✗ | ✗ | ✗ | – |

## Détail des règles

| # | Interface | Source | Destination | Proto/Port | Action | Justification |
|---|---|---|---|---|---|---|
| 1 | VLAN10_MGMT | VLAN10 net | !RFC1918_prive | * | Pass | Accès Internet uniquement |
| 2 | VLAN20_SERVEURS | VLAN20 net | !RFC1918_prive | * | Pass | Accès Internet uniquement |
| 3 | VLAN30_POSTES | VLAN30 net | !RFC1918_prive | * | Pass | Accès Internet uniquement |
| 4 | VLAN40_ATTAQUANT | VLAN40 net | !RFC1918_prive | * | Pass | Accès Internet uniquement |
| 5 | WAN | WAN net | 10.10.10.11 | TCP/80 | Pass | Interface web Zabbix |
| 6 | VLAN10_MGMT | 10.10.10.11 | 10.10.20.10 | TCP/10050 | Pass | Zabbix → agent AD |
| 7 | VLAN20_SERVEURS | 10.10.20.10 | 10.10.10.11 | TCP/10051 | Pass | Agent actif → Zabbix |
| 8 | VLAN30_POSTES | VLAN30 net | 10.10.20.10 | * | Pass | Postes → AD |
| 9 | VLAN30_POSTES | 10.10.30.13 | 10.10.10.11 | TCP/10051 | Pass | Agent actif → Zabbix |
| 10 | VLAN10_MGMT | 10.10.10.11 | 10.10.30.13 | TCP/10050 | Pass | Zabbix → agent poste |
| 11 | VLAN20_SERVEURS | VLAN20 net | VLAN30 net | * | Pass | À justifier ou restreindre |
| – | * | * | * | * | **Block + log** | Deny-by-Default |
