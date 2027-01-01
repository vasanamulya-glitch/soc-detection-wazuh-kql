# SOC Detection Engineering Lab (Wazuh SIEM + KQL/DQL)

A containerized Security Operations Center (SOC) lab built with **Docker**, **Wazuh SIEM**, and a **Kali Linux (`kali-vm`)** endpoint[span_3](start_span)[span_3](end_span). Demonstrates end-to-end log ingestion, custom MITRE ATT&CK detection rule engineering, and threat hunting using DQL/KQL queries[span_4](start_span)[span_4](end_span).

## Architecture
- **SIEM:** Wazuh Manager & Dashboard (`single-node-wazuh.manager-1`) running in Docker[span_5](start_span)[span_5](end_span)
- **Endpoint:** `kali-vm` container forwarding `/var/log/auth.log` via Wazuh Agent[span_6](start_span)[span_6](end_span)
- **Validation:** Live attack simulations mapped to MITRE ATT&CK techniques[span_7](start_span)[span_7](end_span)

## Custom Detection Rules (`rules/local_rules.xml`)
| Rule ID | Level | Description | MITRE ATT&CK |
| :--- | :---: | :--- | :--- |
| `100001` | 10 | Custom SOC Rule: Sudo command executed | `T1548.003` (Sudo and Sudo Caching)[span_8](start_span)[span_8](end_span) |
| `100002` | 12 | Custom SOC Rule: Potential SSH brute-force (3+ failed attempts in 60s) | `T1110` (Brute Force)[span_9](start_span)[span_9](end_span) |
| `100003` | 10 | Custom SOC Rule: Reconnaissance tool (`nmap`) activity detected | `T1046` (Network Service Discovery)[span_10](start_span)[span_10](end_span) |

## Threat Hunting Queries
See [`kql-queries/hunting_queries.kql`](kql-queries/hunting_queries.kql) for KQL and Wazuh DQL queries mapped to each custom rule[span_11](start_span)[span_11](end_span).

## Screenshots
See [`screenshots/`](screenshots/) for Threat Hunting → Events captures showing custom alerts[span_12](start_span)[span_12](end_span).
