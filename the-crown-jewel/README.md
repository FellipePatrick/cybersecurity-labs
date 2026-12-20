# SOC Incident Investigation | The Crown Jewel

![Blue Team](https://img.shields.io/badge/Focus-Blue%20Team-2563eb)
![Wireshark](https://img.shields.io/badge/Tool-Wireshark-1679a7)
![Splunk](https://img.shields.io/badge/Tool-Splunk-000000)
![Environment](https://img.shields.io/badge/Environment-Lab-15803d)

**Network forensics · Security monitoring · Incident response**

[Português](#português) | [English](#english)

---

## Português

### Visão geral

Investigação de um incidente de segurança em um ambiente corporativo simulado, baseada no laboratório **A Joia da Coroa (The Crown Jewel)**, da plataforma TryHackMe. O cenário apresenta um alerta de conexão de saída associado a uma possível reverse shell, com ativos críticos representados por servidores GitLab e Jira.

O objetivo foi analisar evidências de rede e correlacionar registros de segurança para identificar comportamentos anômalos, reconstruir a atividade observada e propor ações defensivas.

### Ferramentas utilizadas

| Ferramenta | Aplicação |
| --- | --- |
| Wireshark | Análise de capturas de rede (PCAP), fluxos TCP, ARP e HTTP |
| Splunk | Pesquisa, agregação e correlação de eventos de segurança com SPL |
| TryHackMe | Ambiente controlado de treinamento em segurança |

### Metodologia de investigação

1. **Triagem do alerta:** revisão das conexões de rede para identificar o host interno associado à comunicação suspeita.
2. **Análise de comunicação externa:** identificação de uma conexão compatível com o alerta de Command and Control (C2).
3. **Investigação ARP:** comparação entre os anúncios do gateway e os endereços físicos observados, identificando pacotes associados a ARP Spoofing.
4. **Análise de aplicação:** avaliação de requisições HTTP e comparação de padrões de User-Agent nos registros do Jira.
5. **Exposição de dados:** identificação de credenciais transmitidas sem criptografia em uma requisição HTTP, sem reproduzir seu conteúdo sensível.
6. **Exfiltração:** análise dos logs DNS e identificação de consultas com padrões compatíveis com possível tunelamento DNS.

### Principais achados

| Achado | Evidência observada | Impacto potencial |
| --- | --- | --- |
| Comunicação C2 suspeita | Fluxo TCP de saída associado ao alerta | Controle remoto indevido de um endpoint |
| ARP Spoofing | Anúncios ARP inconsistentes com o gateway | Interceptação ou desvio do tráfego local |
| User-Agent anômalo | Valor incomum em eventos do Jira | Requisições potencialmente maliciosas |
| Credenciais expostas | Dados de autenticação em HTTP sem criptografia | Comprometimento de contas |
| Possível tunelamento DNS | Consultas com subdomínios atípicos | Transferência não autorizada de informações |

A correlação dos achados sustenta a hipótese de uma cadeia de comprometimento. As evidências disponíveis não quantificam o volume de dados efetivamente exfiltrados nem confirmam a obtenção de código-fonte.

### Recomendações de contenção e prevenção

| Prioridade | Ação recomendada |
| --- | --- |
| Imediata | Isolar o endpoint suspeito e preservar as evidências disponíveis. |
| Imediata | Invalidar e rotacionar credenciais potencialmente expostas, além de revisar sessões e acessos. |
| Alta | Restringir tráfego de saída não autorizado e investigar destinos suspeitos. |
| Alta | Revisar registros de autenticação e atividades do GitLab e Jira. |
| Alta | Investigar padrões anômalos de DNS e aplicar controles no resolvedor corporativo. |
| Preventiva | Exigir HTTPS, adotar MFA e revisar a segmentação de rede. |
| Preventiva | Avaliar proteção contra ARP Spoofing, como Dynamic ARP Inspection, quando suportada. |
| Preventiva | Criar alertas para anomalias de rede e revisar procedimentos de resposta a incidentes. |

### Competências desenvolvidas

- Triagem de alertas em SOC.
- Análise forense de tráfego de rede.
- Investigação de indicadores de comprometimento (IoCs).
- Correlação de logs e análise de anomalias.
- Avaliação de risco e recomendações de resposta a incidentes.

### Escopo e ética

Este projeto documenta exclusivamente um laboratório educacional autorizado. Não representa um incidente real investigado em uma empresa. Por responsabilidade e respeito às regras da plataforma, não são publicados credenciais, respostas completas, arquivos brutos ou capturas que revelem o gabarito.

---

## English

### Overview

A security incident investigation in a simulated corporate environment, based on the **The Crown Jewel** TryHackMe lab. The scenario features a suspicious outbound connection alert associated with a possible reverse shell and critical GitLab and Jira assets.

The objective was to analyze network evidence, correlate security logs, identify anomalous behavior, reconstruct the observed activity and propose defensive response measures.

### Tools

| Tool | Purpose |
| --- | --- |
| Wireshark | PCAP, TCP flow, ARP and HTTP analysis |
| Splunk | Security event searching, aggregation and correlation using SPL |
| TryHackMe | Controlled cybersecurity training environment |

### Investigation methodology

1. **Alert triage:** reviewed network connections to identify the internal host associated with suspicious activity.
2. **Outbound communication:** identified a connection consistent with the Command and Control (C2) alert.
3. **ARP investigation:** compared gateway advertisements and observed MAC addresses to identify ARP spoofing activity.
4. **Application analysis:** reviewed HTTP requests and unusual User-Agent patterns in Jira logs.
5. **Data exposure:** identified authentication data transmitted over unencrypted HTTP without reproducing sensitive values.
6. **Exfiltration investigation:** reviewed DNS logs and identified query patterns consistent with possible DNS tunneling.

### Key findings

| Finding | Observed evidence | Potential impact |
| --- | --- | --- |
| Suspicious C2 communication | Outbound TCP flow associated with the alert | Unauthorized remote endpoint control |
| ARP spoofing | Inconsistent gateway ARP advertisements | Local traffic interception or redirection |
| Anomalous User-Agent | Unusual value in Jira events | Potentially malicious requests |
| Credential exposure | Authentication data in unencrypted HTTP | Account compromise |
| Possible DNS tunneling | Atypical DNS subdomains | Unauthorized information transfer |

The combined evidence supports a suspected compromise chain. The available evidence does not establish the volume of data successfully exfiltrated or confirm that source code was obtained.

### Containment and mitigation recommendations

| Priority | Recommended action |
| --- | --- |
| Immediate | Isolate the suspected endpoint and preserve available evidence. |
| Immediate | Revoke and rotate potentially exposed credentials and review active sessions. |
| High | Restrict unauthorized outbound traffic and investigate suspicious destinations. |
| High | Review GitLab and Jira activity and authentication logs. |
| High | Investigate anomalous DNS patterns and apply corporate resolver controls. |
| Preventive | Enforce HTTPS, implement MFA and review network segmentation. |
| Preventive | Evaluate ARP spoofing protections such as Dynamic ARP Inspection where supported. |
| Preventive | Improve network anomaly alerting and incident response procedures. |

### Skills demonstrated

- SOC alert triage
- Network traffic forensics
- Indicator of compromise investigation
- Log correlation and anomaly analysis
- Risk assessment and incident response recommendations

### Scope and ethics

This project documents authorized educational lab activity only. It does not represent a real-world corporate incident investigation. Credentials, complete challenge answers, raw files and screenshots exposing solution details are intentionally excluded.

---

**Focus:** Blue Team | Security Operations | Network Forensics | Incident Response
