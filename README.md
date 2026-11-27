<!--
  GitHub profile README for h0rnet-1101 (H0RNET).
  Theme: H0RNET "Black & Amber" — mirrors h0rnet.eu.
-->

<div align="center">

<img src="assets/h0rnet-logo.png" width="260" alt="H0RNET" />

<h2>Security Engineer &nbsp;·&nbsp; AI &amp; Agent Security &nbsp;·&nbsp; Penetration Testing</h2>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1000&color=FFB020&center=true&vCenter=true&width=680&lines=I+build+LLM+agents+and+then+try+to+break+them.;What+can+the+agent+reach%3F+Who+decides%3F;A+finding+nobody+can+fix+is+a+complaint." alt="I build LLM agents and then try to break them." />

<br/>

[![Website](https://img.shields.io/badge/h0rnet.eu-FFB020?style=for-the-badge&logo=firefoxbrowser&logoColor=07080A)](https://h0rnet.eu)
[![Email](https://img.shields.io/badge/info@h0rnet.eu-14171C?style=for-the-badge&logo=maildotru&logoColor=FFB020)](mailto:info@h0rnet.eu)
[![Open to work](https://img.shields.io/badge/Open_to-remote_roles-2FD08A?style=for-the-badge&labelColor=07080A)](mailto:info@h0rnet.eu)

</div>

---

### `~/whoami`

```bash
name     : mario  ·  "h0rnet" / "blackkat"
base     : Stuttgart region, Germany  ·  EU citizen  ·  remote
focus    : AI & agent security · penetration testing · detection & monitoring
favourite: Python 🐍
certs    : CLLMSE · eJPT · CEH   (ISC2 CC in progress)
languages: Croatian · English (C1) · German (B1–B2) · Italian (B1–B2)
```

I started in network and system security and social-engineering testing in Croatia, then ran networks as an administrator in Germany. For the last five years I led a team at a large construction company, and in my own time I kept doing security work, mostly on LLM agents. I build them and then try to break them.

When I look at a system I ask three things: **what can this agent or integration reach, how would someone abuse it** (prompt injection, a key with too much scope, leaked credentials), **and which control stops that.** I like to prove a finding with a working PoC and then write the fix.

---

### `~/projects`

> Built in my own time. The repositories are private; I'm happy to do a live walkthrough.

<table>
<tr>
<td width="50%" valign="top">

#### 👁️ CAT EYE
**AI security operations platform**

14 LLM agents investigate incidents, but they can only *propose* actions. A deterministic policy engine and a human decide what actually runs.

- Agent permissions: contract-bound agents, read-only tenant-scoped data, tool allow-lists, re-check at approval time
- Detection: own Sigma evaluator, threshold/sequence rules, parsers for auditd, Sysmon, Zeek, Suricata
- Hardened MCP server: per-call key checks, per-tool permissions, rate limits, DNS-rebinding protection, full audit
- Signed Linux/Windows sensors, hash-chained audit log, SBOM + cosign-signed releases

`Python` `FastAPI` `PostgreSQL` `Redis` `NATS` `React` `Docker`

</td>
<td width="50%" valign="top">

#### 🏗️ BAUARBEITER·AI
**Local-first AI agent for construction estimating**

Built from what I did by hand for five years on construction sites: estimating, quotes, site measurement (*Aufmaß*) and post-calculation.

- The LLM never calculates: all math in a `Decimal` engine
- Grounding check rejects any number that didn't come from a tool
- Missing data is flagged (`FEHLT`), never guessed
- Document and MCP content is treated as data, never as instructions; nothing leaves without human approval

`Python` `FastAPI` `llama.cpp` `React` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🌐 Browser MCP Bridge
**Letting AI agents drive a real browser, safely**

- Off by default; the user connects it explicitly
- One token and one tab group per agent; agents only touch tabs they opened
- Host allowlist on every action; loopback-only binding
- Password fields never returned; uploads only from approved directories

`Node.js` `MCP` `Chromium MV3` `CDP`

</td>
<td width="50%" valign="top">

#### 🐝 FLARY &amp; LOCALY
**AI agents for pentesting and local models**

- **FLARY:** terminal agent for *authorised* pentests: scope gate that refuses out-of-scope targets, approval between phases, findings ledger. Also used to test LLM guardrails across providers.
- **LOCALY:** local agent on llama.cpp where every plugin, MCP server and skill is off by default; when it's off, the model doesn't even see its tools.

`TypeScript` `llama.cpp`

</td>
</tr>
</table>

**🔬 h0rnet.eu lab:** web/API (OWASP WSTG), network, wireless and Active Directory pentesting in my own lab. Findings rated with CVSS v3.1 and mapped to MITRE ATT&CK. OSINT, DFIR exercises, YARA and Sigma rules.

---

### `~/python` 🐍

Python is my favourite language and the one I build everything serious in. My two main projects together have **~68,000 lines of Python**.

```python
# simplified from CAT EYE: deterministic core, the LLM only proposes
def decide(action: ProposedAction, policy: Policy) -> Decision:
    level = policy.impact_level(action)        # L0–L3, never decided by the model
    if level >= L3 or action.is_destructive:
        return Decision.require_human(action)  # machines never approve
    return Decision.allow(action) if policy.allows(action) else Decision.deny(action)
```

| What | How |
|---|---|
| **Backends & APIs** | FastAPI, async, Pydantic, SQLAlchemy + Alembic, PostgreSQL/pgvector, Redis, NATS |
| **Security tooling** | Sigma/YARA engines, log parsers (auditd, Sysmon, Zeek, Suricata), Ed25519 signing, hash-chained audit logs, recon & PoC scripts |
| **AI / LLM** | agent runtimes, tool calling, MCP servers, grounding validators, OpenAI / Anthropic / llama.cpp backends |
| **Exact math** | `decimal.Decimal` calculation engine with a safe formula parser (no `eval`) |
| **Quality** | uv workspaces, pytest (unit, integration, headless E2E), ruff, mypy, bandit, pip-audit, Nuitka builds |

---

### `~/certifications`

| | Certification | Issuer |
|---|---|---|
| 2026 | **CLLMSE**: Certified LLM Security Expert | Red Team Leaders |
| 2026 | **eJPT**: Junior Penetration Tester · [verify](https://certs.ine.com/186403342) | INE |
| 2026 | Getting Started with Cybersecurity | IBM SkillsBuild |
| 2017 | **CEH**: Certified Ethical Hacker | EC-Council |
| in progress | ISC2 Certified in Cybersecurity (CC) | ISC2 |

---

### `~/arsenal`

![Python](https://img.shields.io/badge/Python_🐍_favourite-FFB020?style=flat-square&logo=python&logoColor=07080A)
![TypeScript](https://img.shields.io/badge/TypeScript-07080A?style=flat-square&logo=typescript&logoColor=FFB020)
![Node.js](https://img.shields.io/badge/Node.js-07080A?style=flat-square&logo=nodedotjs&logoColor=FFB020)
![Bash](https://img.shields.io/badge/Bash-07080A?style=flat-square&logo=gnubash&logoColor=FFB020)
![Linux](https://img.shields.io/badge/Linux-07080A?style=flat-square&logo=linux&logoColor=FFB020)
![Kali](https://img.shields.io/badge/Kali_Linux-07080A?style=flat-square&logo=kalilinux&logoColor=FFB020)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-07080A?style=flat-square&logo=burpsuite&logoColor=FFB020)
![nmap](https://img.shields.io/badge/nmap-07080A?style=flat-square&logo=nmap&logoColor=FFB020)
![Wireshark](https://img.shields.io/badge/Wireshark-07080A?style=flat-square&logo=wireshark&logoColor=FFB020)
![Docker](https://img.shields.io/badge/Docker-07080A?style=flat-square&logo=docker&logoColor=FFB020)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-07080A?style=flat-square&logo=postgresql&logoColor=FFB020)
![Git](https://img.shields.io/badge/Git-07080A?style=flat-square&logo=git&logoColor=FFB020)

<sub>Also: Metasploit · Impacket · BloodHound · Nuclei · ZAP · Sigma · YARA · Sysmon · Zeek · Suricata · Volatility · Autopsy · Prometheus/Grafana · OpenTelemetry</sub>

<sub>Methods: OWASP Top 10 / WSTG · PTES · NIST SP 800-115 · MITRE ATT&CK · CVSS v3.1 · ISO 27001 / NIS2 basics</sub>

---

### `~/stats`

<div align="center">

[![Followers](https://img.shields.io/github/followers/h0rnet-1101?style=for-the-badge&logo=github&logoColor=FFB020&label=Followers&labelColor=07080A&color=14171C)](https://github.com/h0rnet-1101)
![Profile views](https://komarev.com/ghpvc/?username=h0rnet-1101&style=for-the-badge&color=FFB020&label=PROFILE+VIEWS)

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=h0rnet-1101&theme=black-ice&hide_border=true&background=07080A&ring=FFB020&fire=FF8A1E&currStreakLabel=FFB020&sideLabels=C9CFD7&dates=5C646F&stroke=23272F" alt="Contribution streak" />

</div>

---

<div align="center">

**Looking for a remote role in AI security, penetration testing or security engineering.**

[h0rnet.eu](https://h0rnet.eu) · [info@h0rnet.eu](mailto:info@h0rnet.eu)

<sub>🐝 Authorised testing only · © 2026 H0RNET</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFB020,40:14171C,100:07080A&height=90&section=footer" alt="" width="100%" />

</div>
