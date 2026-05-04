<div align="center">

<img src="banner.svg" alt="PhishNet" width="900" />

# 🛡️ PhishNet

### Real-time URL threat intelligence — built like a production security tool.

_Multi-source threat aggregation · zero-leak API keys · sub-second verdicts._

<br/>

[![Live Demo](https://img.shields.io/badge/▶_LIVE_DEMO-Open_App-00FF41?style=for-the-badge&labelColor=000000)](https://phishnet-v3.vercel.app/)
[![Hire Me](https://img.shields.io/badge/💼_HIRE_ME-Book_a_Call-111?style=for-the-badge)](https://www.cal.eu/devansh)

<br/>

![Next.js 14](https://img.shields.io/badge/Next.js_14-black?logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38bdf8?logo=tailwind-css&logoColor=white)
![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?logo=virustotal&logoColor=white)
![Deployed on Vercel](https://img.shields.io/badge/Vercel-black?logo=vercel)

</div>

---

## 🚀 Try it live

> **🔗 [https://phishnet-v3.vercel.app/](https://phishnet-v3.vercel.app/)** — paste any URL, get a real-time threat verdict cross-checked across multiple intelligence sources.

---

## 📸 At a glance

<table>
  <tr>
    <td width="50%"><b>Home</b><br/><img src="screenshots/Home.png" alt="Home" /></td>
    <td width="50%"><b>Initializing</b><br/><img src="screenshots/intializing.png" alt="Initializing" /></td>
  </tr>
  <tr>
    <td><b>Analysis</b><br/><img src="screenshots/analysis.png" alt="Analysis" /></td>
    <td><b>Domain Analysis</b><br/><img src="screenshots/domain%20anaylsis.png" alt="Domain Analysis" /></td>
  </tr>
  <tr>
    <td><b>Geolocation</b><br/><img src="screenshots/geolocation.png" alt="Geolocation" /></td>
    <td><b>Domain Not Found</b><br/><img src="screenshots/domain%20not%20exist.png" alt="Domain Not Found" /></td>
  </tr>
</table>

---

## 🧠 Why this exists

Phishing remains the #1 initial attack vector in over 90% of breaches. Most "URL scanner" tools online either lock real features behind paywalls or expose API keys in their frontend code.

PhishNet is a portfolio case study in shipping a **production-grade security tool the right way** — every threat-intel API key is server-side, every URL is validated before fetch, and every verdict is the aggregate of multiple independent threat sources cross-checked in parallel.

This is the engineering bar I bring to client work.

---

## 🏛 Architecture — one URL, end to end

```mermaid
sequenceDiagram
    autonumber
    participant U as Browser
    participant E as Vercel Edge (Cache)
    participant S as Next.js Server Route
    participant V as URL Validator
    participant VT as VirusTotal API
    participant GSB as Google Safe Browsing
    participant GEO as Geoapify (IP geo)
    participant R as Risk Aggregator

    U->>E: POST /api/scan { url }
    E-->>U: 🟢 Cache hit → return cached verdict
    Note right of E: Cache miss path ⬇
    E->>S: Forward request
    S->>V: Validate URL (scheme, host, no SSRF vectors)
    V-->>S: ✅ Pass — public http(s) only
    par Parallel threat-intel lookups
        S->>VT: Submit URL hash
        VT-->>S: 70+ AV engine verdicts
    and
        S->>GSB: Threat list query
        GSB-->>S: Match / no-match
    and
        S->>GEO: Resolve IP → location
        GEO-->>S: Country · ASN · ISP
    end
    S->>R: Aggregate weighted signals
    R-->>S: Risk score + per-source indicators
    S-->>E: Verdict + cache headers
    E-->>U: Response (browser never sees keys)
```

**Key invariants enforced by this flow:**
- API keys for all threat-intel sources never reach the browser bundle.
- Server-side URL validation blocks SSRF before any outbound fetch.
- Parallel threat lookups → response time bound by the slowest source, not the sum.
- Edge cache layer protects free-tier quotas and gives instant repeat verdicts.

---

## 🛡 Production engineering details

| Concern | Implementation |
|---|---|
| **API key isolation** | All threat-intel APIs (VirusTotal, Google Safe Browsing, Geoapify, IPify) proxied server-side. Zero secrets in client bundle. |
| **SSRF protection** | URL scheme + host validation pipeline before any outbound call. Blocks `file://`, internal IP ranges, link-local addresses. |
| **Parallel enrichment** | All threat sources called concurrently — total response bound by slowest source, not sum. |
| **Edge caching** | Verdicts cached at edge with TTL tuned to threat-intel freshness. Sub-second repeat lookups. |
| **Risk aggregation** | Weighted scoring across sources; per-indicator breakdown returned for transparency. |
| **Type safety** | Strict TypeScript end-to-end. API contracts typed at server and client. |
| **No PII storage** | Scan results not persisted; privacy by design. |
| **Threat-intel breadth** | 70+ AV engines (VirusTotal) + Google Safe Browsing + DNS/IP enrichment + geolocation. |

---

## ✨ What it does

| | Capability | Detail |
|---|---|---|
| ⚡ | **Real-time scanning** | Verdict in under 2s for cold lookups, sub-second on cache hits |
| 🛡 | **Multi-source verdict** | VirusTotal (70+ engines) + Google Safe Browsing cross-check |
| 📍 | **Geolocation enrichment** | IP → country, region, ASN, ISP via Geoapify / IPify |
| 🌐 | **DNS / WHOIS context** | Registrar, A-record, TTL, ASN |
| 📊 | **Aggregated risk score** | Weighted across sources with granular per-indicator breakdown |
| 🧩 | **Modular threat feeds** | New sources pluggable without touching the core engine |
| 🐳 | **Container-ready** | Dockerized for portable deployment |

---

## 🧰 Stack

<div align="center">

**Next.js 14 (App Router)** · **TypeScript** · **Tailwind CSS** · **Vercel Edge**

Threat intel APIs: VirusTotal · Google Safe Browsing · Geoapify · IPify

</div>

---

## 🔭 What I'd do differently at scale

Honest engineering notes for a production deployment:

- **Add tier-2 threat feeds** — PhishTank, AlienVault OTX, AbuseIPDB for cross-validation.
- **Replace edge cache with Redis + stale-while-revalidate** for cross-region consistency.
- **ML classifier** trained on URL morphology to catch zero-day phishing kits before threat feeds list them.
- **Per-user rate limiting** with auth + per-tenant API quotas.
- **Webhook + batch endpoint** for SOC integration (bulk URL scanning).
- **Audit log + structured telemetry** (OpenTelemetry traces per scan) for SIEM ingestion.

---

## 👋 About the builder

<div align="center">

<h3>Hi, I'm <b>Devansh Mishra</b>.</h3>

<p>I build <b>production-grade security tools, infrastructure, and AI-augmented systems</b> — solo, end to end.</p>

<p>PhishNet is one of several case studies. I bring DevOps and DevSecOps discipline to product work most freelancers ship without it.</p>

</div>

### 💡 What I build for clients

- 🛡 **Security tools & threat-intel platforms** — Next.js + multi-API integration, ISC2-CC certified
- 🛠 **Production-grade internal tools & dashboards** — shipped solo in 1–3 weeks
- 🔒 **DevSecOps CI/CD pipelines** — Trivy, SonarQube, Terrascan, OWASP gates
- ☁ **Cloud infrastructure** — AWS EKS, Terraform, Helm, ArgoCD GitOps
- 🤖 **AI-augmented automation** — LLM workflows, agentic pipelines

### ⚡ Why hire me vs. another freelancer

- I ship products **and** the infra they run on — fewer vendors, fewer handoffs.
- Security and compliance discipline included by default, not as upsell.
- Work hours overlap **US Eastern evenings · UK/EU afternoons · UAE evenings**.
- Fixed-price engagements available for well-scoped work.

### 📅 Let's talk

| | |
|---|---|
| 📅 **Book a 15-min intro call** | [www.cal.eu/devansh](https://www.cal.eu/devansh) |
| 💼 **LinkedIn** | [linkedin.com/in/dev-ice](https://www.linkedin.com/in/dev-ice) |
| 🐙 **GitHub** | [github.com/dev-comett](https://github.com/dev-comett) |
| 🔗 **Other case study** | [ToolsHub — multi-API dashboard](https://github.com/Dev-comett/ToolsHub-v2-Showcase) |

---

<div align="center">

### Like what you see?

**[▶ Open Live Demo](https://phishnet-v3.vercel.app/)** &nbsp;·&nbsp; **[📅 Book a Call](https://www.cal.eu/devansh)**

<sub>_Available for freelance security engineering · Remote · Fixed-price or retainer_</sub>

</div>
