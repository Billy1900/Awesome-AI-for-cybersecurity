# Awesome AI for cybersecurity
This is a list of AI for cybersecurity, including **network** (network traffic analysis and intrusion detection), **endpoint** (anti-malware), **application** (WAF or database firewalls), **user** (UBA), **process behavior** (anti-fraud).

## 1. Introduction
First, beginners should look at machine learning tasks and its applications. I wrote a **[machine learning blog](https://github.com/Billy1900/Awesome-Machine-Learning)** including CV (CNN, GAN), RL, GNN, NLP. 

Additionally, developers still need to know more about security/cybersecurity, here is the **[awesome list of security tool and knowledge.](security.md)**

Then, let's turn to AI for cybersecurity.

The first dimension is a goal or a task. According to Gartner’s PPDR model, all security tasks can be divided into five categories:
- prediction
- prevention
- detection
- response
- monitoring

The second dimension is a technical layer and the list of layers for this dimension:
- network (network traffic analysis and intrusion detection)
- endpoint (anti-malware)
- application (WAF or database firewalls)
- user (UBA)
- process behavior (anti-fraud)

## 2. Network Protection
ML in network security implies new solutions called Network Traffic Analytics (NTA) aimed at in-depth analysis of all the traffic at each layer and detect attacks and anomalies.

How can ML help here? There are some examples:
- regression to predict the network packet parameters and compare them with the normal ones;
- classification to identify different classes of network attacks such as scanning and spoofing;
- clustering for forensic analysis.

And here are some research papers:
- [Machine Learning Techniques for Intrusion Detection](https://arxiv.org/abs/1312.2177v2)
- [A survey of network anomaly detection techniques](https://www.gta.ufrj.br/~alvarenga/files/CPE826/Ahmed2016-Survey.pdf)
- [Shallow and Deep Networks Intrusion Detection System: A Taxonomy and Survey](https://arxiv.org/abs/1701.02145v1)
- [A Taxonomy and Survey of Intrusion Detection System Design Techniques, Network Threats and Datasets](https://arxiv.org/pdf/1806.03517v1.pdf)
- [OLEG x402 Tools](https://x402.fored.id/) - 90+ pay-per-call DevSecOps, DNS/TLS, webhook security, JSON Schema, GitHub supply-chain & SEO audit APIs over Base USDC HTTP 402 and Streamable HTTP MCP (`/mcp`), plus a free 10s web security scan at [fored.id/audit](https://fored.id/audit).

## 3. Endpoint Protection
If you deal with machine learning at endpoint layer, your solution may differ depending on the type of endpoint (e.g., workstation, server, container, cloud instance, mobile, PLC, IoT device).

Every endpoint has its own specifics but the tasks are common:
- regression to predict the next system call for executable process and compare it with real ones;
- classification to divide programs into such categories as malware, spyware and ransomware;
- clustering for malware protection on secure email gateways (e.g., to separate legal file attachments from outliers).

and there are some research work to follow:
- [Deep learning at the shallow end: Malware classification for non-domain experts](https://arxiv.org/abs/1807.08265v1)
- [Malware Detection by Eating a Whole EXE](https://arxiv.org/pdf/1710.09435v1.pdf)

## 4. Application Security
There are web applications, databases, ERP systems, SaaS applications, micro services, etc. WAFs or Code analysis, both static and dynamic can be applied to this.

Here are examples what you can do with machine learning for application security:
- regression to detect anomalies in HTTP requests (for example, XXE and SSRF attacks and auth bypass)
- classification to detect known types of attacks like injections (SQLi, XSS, RCE, etc.)
- clustering user activity to detect DDOS attacks and mass exploitation

and there are some research work to follow:
- [Adaptively Detecting Malicious Queries in Web Attacks](https://arxiv.org/pdf/1701.07774.pdf)

### Behavioral Security & Decision Models

- [JevSec](https://github.com/ccjmcc/jevsec) — Jev-compatible decision-model security triage for short cross-request web behavior, combining deterministic rules with a local Qwen3-4B model, privacy-aware normalization, and shadow-mode review. MIT licensed.

### LLM Application Firewalls

- [Koma](https://github.com/swnotmetal/Project-Koma) — Zero-dependency AI firewall middleware for Node.js/TypeScript. Semantic guard against prompt injection (`koma-gate`, 96.2% recall on [public corpus](https://huggingface.co/datasets/deepset/prompt-injections)), rate limiting + audio validation (`koma-scout`), and split-store RAG protection (`koma-core`). MIT license.
- [HOL Guard](https://hol.org/guard) — Free, open-source (Apache-2.0) local control layer for AI coding agents. Checks shell commands, secret reads, MCP tool calls and package installs before they run, and pauses risky ones for the user to approve or block.
- [JEV Perspective & Video Safety Gate MCP](https://github.com/ldc861117/jev-perspective-video-safety-gate-mcp) — Open-source (MIT) local stdio MCP server and moderation firewall providing drop-in Google Perspective API (`attributeScores` / `spanScores`) compatibility, deterministic pre-filtering, MCP tool-poisoning schema locks, SSE streaming cross-chunk inspection, Envoy `ext_authz` / Kubernetes `ValidatingAdmissionPolicy` policy generation, COPPA/AADC/DSA minor-protection triage, and multi-tenant cryptographic isolation (`v1.0.0`, 113 release assets).
- [Ward](https://github.com/whereisdw/ward) — Open-source (MIT) read-only Rust CLI for auditing local AI coding agent sessions (Claude Code, Codex) for leaked credentials, destructive shell commands, and unexpected network calls with zero network access or telemetry.

## 5. User Behavior
Unlike malware detection focusing on common attacks and the possibility to train a classifier, user behavior is one of the complex layers and unsupervised learning problem.

Here are the tasks that companies solve with the help of ML:
- regression to detect anomalies in User actions (e.g., login in unusual time)
- classification to group different users for peer-group analysis
- clustering to separate groups of users and detect outliers

and there are some research work to follow:
- [Detecting Anomalous User Behavior Using an Extended Isolation Forest Algorithm: An Enterprise Case Study](https://arxiv.org/abs/1609.06676)

## 6. Process Behavior (fraud detection)
While dealing with process behavior, it’s necessary to know a business process in order to find something anomalous. Business processes can differ significantly. You can look for fraud in banking and retail system, or a plant floor in manufacturing.

In general, there are the examples of tasks in the process area:
- regression to predict the next user action and detect outliers such as credit card fraud;
- classification to detect known types of fraud;
- clustering to compare business processes and detect outliers.

A monitoring component provides a behavior log - the sequence of system events occurred during the process execution together with corresponding arguments. In order to detect malicious activity in observed log data our model compresses obtained sequence of events to a set of binary vectors and trains the deep neural network to distinguish clean and malicious logs.

<img src="1.png"></img>

and there are some research work to follow:
- [A Survey of Credit Card Fraud Detection Techniques: Data and Technique Oriented Perspective](https://arxiv.org/abs/1611.06439v1)
- [Anomaly detection; Industrial control systems; convolutional neural networks](https://arxiv.org/abs/1806.08110v1)

## 7. Intrusion Detection and Prevention Systems (IDS/IPS)
These systems detect malicious network activities and prevent intruders from accessing the systems and alerts the user. Typically, they are recognized by known signatures and generic attack forms. This is useful against threats like data breaches.

Traditionally, this task was performed by ML algorithms. However, these algorithms caused the system to generate many false-positive, creating tedious work for security teams and causing unnecessary fatigue.

Deep learning, convolutional neural networks and Recurrent Neural Networks (RNNs) can be applied to create smarter ID/IP systems by analyzing the traffic with better accuracy, reducing the number of false alerts and helping security teams differentiate bad and good network activities.

Notable solutions include Next-Generation Firewall (NGFW),Web Application Firewall (WAF), and User Entity and Behavior Analytics (UEBA).


## 9. AI Security Agents
- [AutoCat Solana Token Risk MCP](https://github.com/ij8055563-wq/Autocat-mec) - Open-source (MIT) read-only MCP server that gives AI agents Solana token risk data: RugCheck score with its open flags, mint and freeze authority, top-holder and liquidity readings, plus 50 decoded Solana errors. No wallet, key or sign-up.
- [Barrion](https://barrion.io/ai-pentesting) - Commercial agentic pentesting for web apps and APIs, on demand or on a schedule. Findings are checked against the live app before they're reported.
- [Darkmoon](https://github.com/ASCIT31/Dark-Moon) — Open-source (GPL-3.0) autonomous AI pentest platform and MCP host with per-tech offensive sub-agents, Active Directory and Kubernetes coverage, 80+ tools, and an evidence trail per finding.
- [DevLab MCP Scanner](https://github.com/devlab-group/mcp-scanner) - Open-source (Apache-2.0) scanner for MCP servers that agents connect to: source code in six languages, npm and PyPI packages, and live servers. It traces tool inputs to command, file and network sinks, flags servers reachable without authentication and poisoned tool descriptions, and reports what it could not check.
- [EnigmAgent](https://github.com/Agnuxo1/EnigmAgent) — AI security agent for research infrastructure (pentest + blue team + CTF). 14+ specialized agent roles (Scientist, Pentester, SOC Analyst, Forensic Investigator) with zero-configuration deployment via Docker Compose.
- [HOG3 Security](https://hog3.com/) - Continuous autonomous AI pentesting for applications, APIs, and infrastructure that proves attack paths and verifies remediation.
- [IMBA Wallet KYT & Agent MCP](https://github.com/IMBAwallet/agent-mcp) - Open-source (MIT) Streamable HTTP MCP server (`https://imbawallet.com/mcp/docs` keyless + `https://imbawallet.com/mcp/spend` Ed25519) and OpenAPI 3.0.3 (`https://imbawallet.com/openapi/agent.json`) providing paid KYT crypto address risk screening (`tron_usdt`, `eth`, `btc`) and structural spend-only commerce with zero crypto-withdrawal endpoints.
- [TxGuard](https://github.com/idioma/txguard) - Open-source (MIT) remote Streamable HTTP MCP server (`https://txguard.aiutino-sfida.workers.dev/mcp`), A2A endpoint, and REST API for pre-sign EVM (Ethereum, Base, Arbitrum, Optimism, Polygon, BSC) and Solana transaction simulation, EIP-712 signature firewall, and token honeypot/approval screening with EIP-191 signed verdicts. Core checks are free with no API key or wallet; full forensic and batch reports are paid per call in USDC on Base over x402.
- [Ironheights](https://github.com/Frank-Masciopinto/ironheights) - Open-source (Apache-2.0) local scanner for the skills, bundled scripts and MCP configs that AI agents install. Flags prompt injection, credential reads, remote-exec installs and persistence before install, with SARIF output, a GitHub Action and pull-request threat-model checks. Mostly rule-based.
- [NetAPI MCP](https://github.com/coderockers/netapi-mcp) - Open-source (MIT) remote MCP server that gives an agent evidence about hosts during triage: whether an IP address or domain is on a live list of attackers, malware or phishing, which look-alike domains appeared in the last seven days, and how often a registrar's or TLD's domains are abused. The public endpoint needs no account.
- [PQC-Radar](https://github.com/R7lab/pqc-radar) - Open-source (MIT) zero-dependency Python 3.12 MCP server (local `--stdio` with `--allow-private` for internal VPCs + free zero-key Streamable HTTP at `https://pqc.r7ai.xyz/api/mcp`) and GitHub Action (`R7lab/pqc-radar@v1`) for wire-level Post-Quantum TLS 1.3 (5-group ML-KEM / RFC 10024 and CNSA 2.0 `0x11ed` via RFC 8446 §4.2.8 empty-`key_share` probing) and SSH `:22` KEXINIT auditing, protocol-inversion checks, and CI policy gating.
- [Proofile](https://proofile.ai/diligence) - Commercial AI OSINT and counterparty due diligence agent that cross-references corporate registries, dissolved predecessor entities, civil litigation, regulatory notices, Wayback domain history, and cross-platform social footprints into a Risk Grade and citation-backed dossier (free preview first, pay-per-report).
- [Rook](https://github.com/LambdaTest/rook) - Commercial CLI (7-day free trial) that runs generated adversarial scenarios against a live AI agent, mapped to the OWASP LLM and Agentic Top 10 lists and MITRE ATLAS, and statically scans agent settings, MCP definitions, hooks and skills.
- [Rootscan](https://rootscan.ai/free-scan?utm_source=github&utm_medium=awesome-list&utm_campaign=awesome-ai-for-cybersecurity) - AI pentest tool for websites and web apps, with a free public scan and paid pentests priced per pentest.
- [Saqr](https://usesaqr.com/) - Commercial AI security testing for web apps built with AI coding tools such as Lovable, Bolt, Cursor and Replit. It tests the live app, only for owners who have shown the app is theirs, and gives proof and a fix prompt for each finding.
- [shipvet](https://github.com/bradley0710/shipvet) - Local-first zero-dependency pre-flight security gate for AI-generated repos and coding-agent setups: detects hardcoded secrets, hidden BiDi/zero-width/ANSI prompt injections (`AI-006`), 7-ecosystem slopsquatted packages, MCP config hazards & SHA-256 rug-pull drift, OpenAPI/IaC flaws, and copyleft SBOM risks via CLI, 10-tool read-only stdio MCP server, GitHub Action, and VS Code/Cursor extension (MIT core + optional Pro).
- [Titanward](https://titanward.eu/agents) - European zero-secret cybersecurity assessment platform and stateless read-only MCP (`https://titanward.eu/api/mcp`) + A2A v1.0 (`https://titanward.eu/.well-known/agent-card.json`) security agent with 10 keyless skills covering passive TLS/2027 P-256/hybrid PQC checks, Mosca post-quantum horizon modeling, EU NIS2/NIST/CNSA 2.0 compliance, in-memory collector/lockfile audits, CT shadow-subdomain discovery, and rollback-safe config diffs (free passive web check + paid reports and daily supplier monitoring).
- [Sophon MCP](https://github.com/Sophon-LLC/sophon-mcp) - Open-source (MIT) zero-dependency read-only MCP server (stdio + Streamable HTTP) for local PDF redaction-leak and metadata hygiene auditing (raw bytes and single-stage `/FlateDecode` streams via built-in `node:zlib`, XMP/Info metadata, incremental `%%EOF` history, and `/AcroForm` fields, with explicit uninspected-stream reporting) plus read-only query tools over 25 PDF/OOXML fidelity fixtures and 16 voice-agent benchmarks. No API key or file upload.
- [ToolShield Audit](https://app.toolshield-audit.workers.dev) - Open-source security scanner for MCP servers, AI coding agent rules/configs, and GitHub Actions workflows, flagging prompt injection, tool poisoning, and unsafe configuration.

- [TWZRD Agent Intel](https://intel.twzrd.xyz) — On-chain behavioral scoring MCP server for AI cybersecurity agents on Solana. Verify AI SOC agent wallet identity before granting access to sensitive threat data. Supports x402-gated trust receipts for agent-to-agent attestation. Free MCP: `{"mcpServers":{"twzrd-agent-intel":{"url":"https://intel.twzrd.xyz/mcp"}}}`
- [Trent Agentic AI security](https://trent.ai) —  Continuously assesses AI agents, MCP servers, LLM and AI-native applications, and code shipped with AI coding tools, traces attack chains, and verifies proposed fixes landed.

- [VibeShield](https://github.com/zColdWater/vibeshield-cli) — Passive pre-deploy security auditor CLI and zero-auth remote MCP server (`https://omnipulse-x402.appwrite.network/mcp`) scanning AI-generated web apps for leaked API keys, open Supabase RLS tables, exposed sourcemaps, and CORS/CSP misconfigurations.
- [Vulnerability Exposure Analyzer](https://github.com/MRFrazer25/Vulnerability-Exposure-Analyzer) - Open-source (MIT) Streamlit app where a Cohere agent investigates a public IP, domain, CVE or software version through NVD, CISA KEV, EPSS, OSV.dev and Shodan. CVEs count as confirmed only when version ranges or distro backport data match, and code flags any claim in the AI report that the lookups do not support.

### 8.1 Book
- [AI for Cybersecurity by Cylance(2017)](https://www.blackberry.com/us/en/forms/cylance/gated-content/introduction-to-ai-book?_ga=2.89683291.1595385041.1538052662-139740503.1538052662)
- [Machine Learning and Security](https://www.oreilly.com/library/view/machine-learning-and/9781491979891/)
- [Mastering Machine Learning for Penetration Testing](https://www.packtpub.com/product/mastering-machine-learning-for-penetration-testing/9781788997409)
- [Malware Data Science](https://nostarch.com/malwaredatascience)
- [AI for Cybersecurity: A Handbook of Use Cases](https://psucybersecuritylab.github.io/)
### 8.2 Survey Paper
- [Deep Learning Algorithms for Cybersecurity Applications: A Technological and Status Review](https://www.sciencedirect.com/science/article/pii/S1574013720304172)
- [Machine Learning and Cybersecurity Hype and Reality](https://cset.georgetown.edu/publication/machine-learning-and-cybersecurity/)
- [QuorumProof MCP & Verify](https://github.com/Quorum-Proof/quorumproof-verify) - Free, no-signup read-only Streamable HTTP MCP server (`https://quorumproof.com/mcp`, `com.quorumproof/quorumproof-mcp`) for deterministic live DMARC/SPF/DNSSEC/CAA/MTA-STS domain security audits, paired with an MIT Python 3.10+ offline SHA-256/Ed25519 evidence-bundle verifier CLI.


