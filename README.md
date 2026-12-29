## Hi there 👋

<!--
**simaziying/simaziying** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
# Simaye  · 司马晔 (ziying 司马子婴)

## Independent Security Researcher

**Deep Code. Real Findings. Responsible Disclosure.**

I specialize in source-level security research, with a focus on database
internals, protocol reverse engineering, and data infrastructure security.
I read request-handling and persistence layers line by line, validate
every candidate finding through controlled experiments in an isolated
lab, and deliver reproducible technical evidence. My work focuses on
widely deployed data infrastructure and complex software systems.

## What I Bring

- **Deep code analysis.** I trace findings to the exact faulty code path
  in request-handling and persistence layers.
- **Reproducible findings.** Every candidate is tested in an isolated lab
  against a controlled baseline, re-tested in independent sessions, and
  reported only when the result is stable, with a reproducible PoC.
- **Root-cause reports your engineers can use.** Each report covers
  affected versions, source-level root cause, impact assessment, and
  reproduction steps written so your team can follow them on their own.
- **End-to-end disclosure.** I stay with an engagement from the first
  report through fix validation and the public advisory.
- **Independent validation environment.** All verification runs on
  self-owned lab systems; vendor systems and third-party data are never
  touched.

## Research Capabilities

- Source code security auditing: manual, line-level audit of server-side
  request handling and persistence layers
- Database security research: storage engines, query processing,
  replication and cluster protocols
- Protocol reverse engineering: wire protocols and RPC layers
- Vulnerability root cause analysis: from an observed anomaly to the
  faulty code path
- Security patch verification: re-testing fixed builds against the
  original attack path

## Research Methodology

1. **Target selection.** Widely deployed data-infrastructure products
   with real-world attack surface.
2. **Deep audit.** Systematic, line-by-line examination of request
   handling, parsing, persistence, and other security-critical code
   paths.
3. **Controlled validation.** Each candidate finding is tested against a
   controlled baseline in an isolated lab and re-tested in separate
   sessions. Findings are reported only when results are stable and
   reproducible.
4. **Coordinated disclosure.** The full technical report goes to the
   vendor; details stay private until a fixed release ships.

Findings from this process arrive with the faulty code path, a working
reproduction, and evidence you can check yourself.

## Engagement Deliverables

| Stage | Deliverables |
|---|---|
| **Reporting** | Technical report with affected versions, source-level root cause, impact assessment, and a reproducible PoC with documented dependencies, executable in an isolated environment |
| **Verification support** | Environment notes, parameter clarification, and log evidence while your team reproduces the finding |
| **Fix validation** | Re-test of the patched build against the original attack path, confirmed before any advisory is drafted |
| **Disclosure support** | Advisory draft for your review, CVSS scoring input, credit handling as you prefer, and confidentiality until the coordinated release date |

## Pricing

Pricing is based on effective business logic lines of code, excluding
blank lines, comments, generated code and third-party dependencies. Rates
are tiered: each tier applies only to the lines that fall within it, and
the minimum engagement is USD 500.

![Source Code Security Audit: Volume Pricing](Pricing_Tiers_EN.png)

## Working With

I work with software vendors, product security teams (PSIRT), security
engineering teams, and infrastructure developers on independent security
research and vulnerability analysis. Independent research complements
internal security reviews and automated scanning with a source-level
perspective.

## Disclosure & Recognition

- ORCID: [0009-0004-1008-6626](https://orcid.org/0009-0004-1008-6626)
- I do not publicly disclose the vendors or organizations I work with
  unless they explicitly ask for it. Publication is always a coordinated,
  mutually agreed step.

## Security Collaboration

I welcome contact from:

- Vendors who received a report from me, or whose products fall within
  my research focus
- Product security teams considering an independent source-level review
- Fellow researchers interested in methodology and disclosure practice

**Contact:** simaziying@gmail.com
**ORCID:** [0009-0004-1008-6626](https://orcid.org/0009-0004-1008-6626)

## Disclosure Policy

- Coordinated disclosure only; details stay private until the fix ships
- Lab-only verification; no testing against vendor infrastructure
- No stress testing; minimal, targeted requests
- Synthetic data only; test instances destroyed after verification
