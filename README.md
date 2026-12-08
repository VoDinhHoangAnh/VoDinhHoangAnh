<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0F172A,50:164E63,100:0891B2&amp;height=145&amp;section=header" width="100%" alt="Decorative cybersecurity portfolio banner" />

# Võ Đình Hoàng Anh

**Cybersecurity Research · Security Engineering · Applied Machine Learning**

*From endpoint security telemetry to evidence-driven vulnerability prioritization.*

[![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Research-0E7490?style=for-the-badge&logo=hackthebox&logoColor=white)](#featured-research)
[![Security Engineering](https://img.shields.io/badge/Security-Engineering-334155?style=for-the-badge&logo=shield&logoColor=white)](#research-architecture)
[![Machine Learning](https://img.shields.io/badge/Applied-Machine%20Learning-0E7490?style=for-the-badge&logo=python&logoColor=white)](#technology-stack)

**[Featured Research](#featured-research) · [Architecture](#research-architecture) · [Technology](#technology-stack) · [Research Recognition](#research-recognition)**

</div>

---

## About me

I work at the intersection of cybersecurity research and software engineering, with a focus on **endpoint security, vulnerability risk prioritization, and applied machine learning**.

My goal is to build security systems that transform technical observations into actionable, explainable decisions — grounded in reproducible evidence rather than unsupported claims.

## Featured research

<div align="center">

<h2>AegisPulse / CYRP</h2>

<strong>AI-assisted endpoint security and vulnerability prioritization platform</strong>

<br /><br />

![Research prototype](https://img.shields.io/badge/Project-Academic%20Research%20Prototype-0E7490?style=flat-square)
![Repository](https://img.shields.io/badge/Repository-Private-475569?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Endpoint%20Security-0369A1?style=flat-square)

</div>

**The challenge:** identifying vulnerabilities is only the first step. Security teams must also determine which findings deserve attention first, especially when remediation resources are limited.

**The research:** CYRP explores the integration of endpoint observations, vulnerability intelligence, contextual information, and machine-learning-assisted scoring to support relative vulnerability risk prioritization.

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>01 / Endpoint security</strong>
      <br /><br />
      Wazuh-based security monitoring, endpoint telemetry, and inventory integration.
    </td>
    <td width="50%" valign="top">
      <strong>02 / Vulnerability intelligence</strong>
      <br /><br />
      CVE and CVSS information as inputs to structured vulnerability assessment.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>03 / Machine learning</strong>
      <br /><br />
      Experimental XGBoost inference and percentile-based relative risk ranking.
    </td>
    <td valign="top">
      <strong>04 / Security platform engineering</strong>
      <br /><br />
      Backend APIs, persistent vulnerability records, and web-based presentation of findings.
    </td>
  </tr>
</table>

### Research architecture

The following diagram illustrates the **high-level research workflow**, not the complete deployment topology.

```mermaid
flowchart TD
    A["Endpoint security telemetry"] --> B["Wazuh monitoring & assessment"]
    B --> C["CYRP data integration"]
    D["Vulnerability intelligence"] --> C
    C --> E["XGBoost scoring & relative ranking"]
    E --> F["Risk prioritization results"]
    C --> G["Structured data & history"]
    F --> H["Web interface"]
    G --> H
```

> [!IMPORTANT]
> **Research integrity.** The current AI risk score is an experimental, uncalibrated model output, not a verified probability of exploitation or attack. Percentiles describe relative rank within a reference distribution. The platform is an academic research prototype, not a production-ready security product.

## Technology stack

<div align="center">

**Security & research**

![Wazuh](https://img.shields.io/badge/Wazuh-Endpoint%20Security-0E7490?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-ML%20Inference-B45309?style=for-the-badge)

**Application & data engineering**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-171717?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-164E63?style=for-the-badge&logo=react&logoColor=61DAFB)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-334155?style=for-the-badge&logo=prisma&logoColor=white)

</div>

## Research recognition

- Award-recognized student scientific research project.
- Participation in an international scientific conference.

Official award and conference details are not listed pending verification. Conference participation does not imply paper acceptance or publication.

## Engineering principles

| Principle | Approach |
| :--- | :--- |
| **Evidence first** | Distinguish implemented functionality, validated results, hypotheses, and limitations. |
| **Security by design** | Protect credentials, endpoint data, and unpublished research assets. |
| **Reproducibility** | Favor traceable methods, documented assumptions, and verifiable evaluation. |
| **Practical engineering** | Build maintainable systems and communicate their real operational boundaries. |

---

<div align="center">

**Research with evidence. Engineer with security. Build with purpose.**

[![GitHub](https://img.shields.io/badge/GitHub-VoDinhHoangAnh-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/VoDinhHoangAnh)

<sub>CYRP source code remains private. This profile shares only a high-level research overview.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0F172A,50:164E63,100:0891B2&amp;height=85&amp;section=footer" width="100%" alt="" />

</div>
