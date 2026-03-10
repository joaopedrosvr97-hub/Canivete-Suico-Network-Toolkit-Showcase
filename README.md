# 🔪 Canivete Suíço – Network Toolkit
> **The Swiss Army Knife for Network Engineering & System Maintenance.**

<p align="center">
  <img src="https://img.shields.io/github/actions/workflow/status/joaopedrosvr97-hub/Canivete-Sui-o-Python-Toolkit/ci-publish.yml?style=for-the-badge&logo=github-actions&label=CI/CD" alt="CI/CD Status">
  <img src="https://img.shields.io/github/stars/joaopedrosvr97-hub/Canivete-Sui-o-Python-Toolkit?style=for-the-badge&logo=github&color=gold" alt="GitHub Stars">
</p>

---

<table align="center" border="0">
  <tr>
    <td align="center" width="250">
      <img src="docs/icon.ico" width="180"><br>
      <sub><b>v0.5.0 "Enterprise Edition"</b></sub>
    </td>
    <td>
      <h3>🛡️ Framework de Diagnóstico Avançado</h3>
      <p>
        Uma solução modular de <b>Enterprise Architecture</b> projetada para profissionais de TI que exigem precisão. 
        O Toolkit combina auditoria de rede, monitoramento em tempo real e <i>System Hardening</i> em uma única interface.
      </p>
      <p>
        <a href="#-request-source-access"><b>Solicitar Acesso</b></a> • 
        <a href="#-interface-modules"><b>Módulos</b></a> • 
        <a href="#-roadmap"><b>Roadmap</b></a> • 
        <a href="#-devops--quality-engineering"><b>DevOps</b></a>
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Stable-32CD32?style=flat-square&logo=checkmarx">
  <img src="https://img.shields.io/badge/Python-3.9+-yellow?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey?style=flat-square&logo=windows">
  <img src="https://img.shields.io/badge/Architecture-Modular%20src--layout-orange?style=flat-square">
  <img src="https://img.shields.io/badge/License-Proprietary-red?style=flat-square">
</p>

---

## 🔐 Request Source Access (Acesso para Estudo)

Este repositório funciona como uma **Vitrine Tecnológica (Showcase)**. O código-fonte integral é disponibilizado para recrutadores, estudantes e entusiastas de cibersegurança mediante solicitação, visando networking e troca de conhecimento técnico.

**Como solicitar o acesso ao repositório privado:**
1. Conecte-se comigo no **[LinkedIn](https://www.linkedin.com/in/joão-pedro-dos-santos-719424268)**.
2. Envie uma mensagem com o assunto: *"Acesso Canivete Suíço - [Seu Nome]"*.
3. O convite para visualização do código será enviado via GitHub.

---

## 🚀 Overview

O **Canivete Suíço Network Toolkit** centraliza múltiplos utilitários essenciais para o dia a dia de infraestrutura em uma **interface unificada moderna**, permitindo análise profunda do estado do sistema e da rede em segundos.

- **Diagnóstico Preciso:** Troubleshooting de conectividade e latência.
- **Manutenção Automática:** Reparo de integridade de SO (SFC/DISM).
- **Monitoramento Real-time:** I/O de rede e métricas de hardware.

---

## 📸 Enterprise Dashboard Preview

<table align="center">
<tr>
<td align="center">
<img src="docs/interface_v4.png" width="800"><br>
<b>Main Diagnostic Dashboard</b>
</td>
</tr>
</table>

<table align="center">
<tr>
<td align="center">
<img src="docs/config_v4.png" width="400"><br>
<b>OS Management & Maintenance</b>
</td>
<td align="center">
<img src="docs/main_gui_v4.png" width="400"><br>
<b>Network Intelligence Interface</b>
</td>
</tr>
</table>

---

## 🏗️ System Architecture

O projeto utiliza a convenção moderna `src-layout`, separando rigorosamente a lógica de negócio da camada de interface, o que garante escalabilidade e facilita a criação de testes unitários.

## 🏗️ System Architecture # Release Notes – v0.5.0



The project follows the modern `src-layout` convention, cleanly separating production code from tests and documentation. This structure ensures reliable packaging, easy scalability, and professional dependency management.



```
📦 Python-Toolkit
┣ 📂 .github/workflows       # CI/CD — Linting, Testing & Multi-Platform Build
┣ 📂 docs                    # Technical Documentation & Architecture Diagrams
┣ 📂 src
┃ ┗ 📂 canivete              # Core Package Namespace
┃   ┣ 📂 core                # Business Logic Layer
┃   ┃ ┣ 🔍 sniffer.py        # Packet capture & DNS traffic audit engine
┃   ┃ ┣ 🌐 network.py        # Subnet scanner & connectivity diagnostics
┃   ┃ ┣ 📊 traffic.py        # Real-time network I/O metrics & bandwidth analysis
┃   ┃ ┣ 🛡️  ids.py            # Heuristic Intrusion Detection (Beta)
┃   ┃ ┣ 🔎 fingerprint.py    # MAC/Vendor-based device asset identification
┃   ┃ ┣ 🔧 system.py         # OS hardening, SFC/DISM repair automation
┃   ┃ ┣ 🔐 security.py       # Security validation & hardening utilities
┃   ┃ ┣ 📑 report_gen.py     # Compliance & diagnostic report generator
┃   ┃ ┗ 📤 export.py         # Structured log & audit data exporter
┃   ┣ 🖥️  gui.py              # Modern Dashboard Interface (CustomTkinter)
┃   ┣ ⌨️  cli.py              # DevOps-friendly CLI for scripting & automation
┃   ┗ __main__.py            # Unified application entry point
┣ pyproject.toml             # PEP 517 build config & dependency management
┗ README.md
```



---

## 🧩 Module Intelligence Map



Each module was designed with a specific **enterprise use case** in mind:



| Module | Technical Function | Corporate Value |

|---|---|---|

| `sniffer.py` | DNS traffic capture & analysis | Detect **Shadow IT**, audit browsing destinations, identify unauthorized services |

| `fingerprint.py` | MAC/Vendor asset identification | Automated **device inventory** — no manual auditing required |

| `traffic.py` | Real-time network I/O monitoring | Identify **bandwidth bottlenecks** and interface saturation instantly |

| `ids.py` | Heuristic anomaly detection *(Beta)* | Early-stage **intrusion detection** and behavioral alerting |

| `network.py` | Subnet scan & connectivity diagnostics | Full **network mapping** and active host discovery |

| `system.py` | OS integrity & hardening automation | Reduce **downtime** with automated SFC/DISM repair routines |

| `security.py` | Security validation & hardening checks | Proactive **vulnerability mitigation** at the OS level |

| `report_gen.py` | Compliance report generation | Structured output for **audit trails** and post-incident review |

| `export.py` | Log & data export engine | **Compliance-ready** reporting for ITSM and SIEM integration |



---

## 🛠️ Technical Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Core Language** | Python 3.9+ | Modular, cross-platform backend |
| **GUI Framework** | CustomTkinter | Modern, responsive dashboard with dynamic theming |
| **Network Engine** | Scapy + Psutil + Npcap | Deep packet inspection & traffic metrics collection |
| **System Integration** | Win32 API / Unix Subprocesses | Low-level OS interaction for diagnostics & repair |
| **Build & Packaging** | pyproject.toml (PEP 517) | Clean, reproducible builds; installable via `pip` |
| **DevOps / CI-CD** | GitHub Actions | Automated linting, unit tests, and cross-platform builds |

---