# SOC Detection Engineering Lab (Wazuh SIEM + KQL/DQL)

A containerized Security Operations Center (SOC) lab built with **Docker**, **Wazuh SIEM**, and a **Kali Linux (`kali-vm`)** endpoint. Demonstrates end-to-end log ingestion, custom MITRE ATT&CK detection rule engineering, and threat hunting using DQL/KQL queries.

## Architecture
- **SIEM:** Wazuh Manager & Dashboard (`single-node-wazuh.manager-1`) running in Docker
- **Endpoint:** `kali-vm` container forwarding `/var/log/auth.log` via Wazuh Agent
- **Validation:** Live attack simulations mapped to MITRE ATT&CK techniques

## Custom Detection Rules (`rules/local_rules.xml`)
| Rule ID | Level | Description | MITRE ATT&CK |
| :--- | :---: | :--- | :--- |
| `100001` | 10 | Custom SOC Rule: Sudo command executed | `T1548.003` (Sudo and Sudo Caching) |
| `100002` | 12 | Custom SOC Rule: Potential SSH brute-force (3+ failed attempts in 60s) | `T1110` (Brute Force) |
| `100003` | 10 | Custom SOC Rule: Reconnaissance tool (`nmap`) activity detected | `T1046` (Network Service Discovery) |

## Threat Hunting Queries
See [`kql-queries/hunting_queries.kql`](kql-queries/hunting_queries.kql) for KQL and Wazuh DQL queries mapped to each custom rule.

## Screenshots
See [`screenshots/`](screenshots/) for Threat Hunting → Events captures showing custom alerts.
