Regulations in the EU and USA where SBOM supports GRC — what each requires, and how SBOM helps.

## Summary

Only one law anywhere mandates an SBOM outright: the EU Cyber Resilience Act. Everything else creates obligations that an SBOM satisfies without naming it.

### The EU is tightening
- **CRA** — the first legally binding SBOM requirement in any jurisdiction: machine-readable, top-level dependencies, maintained through the support period. Main obligations from 11 Dec 2027; reporting from 11 Sept 2026.
- **NIS2** — requires supply-chain security measures (Art. 21(2)(d)) without naming SBOM; ENISA guidance and Implementing Regulation 2024/2690 point to requiring component information from suppliers.
- **Czechia (Act 264/2025, in force 1 Nov 2025)** — exceeds the directive on supply-chain security and adds "strategically significant services". This is the level at which the obligations take legal effect.
- **DORA** (since 17 Jan 2025) — centers on ICT third-party risk; SBOM supports the required component transparency.
- **AI Act** — does not mandate an SBOM, but its Annex IV technical-documentation duties for high-risk systems are precisely what an AIBOM would satisfy. Timeline under revision.

### The US is fragmented
- **EO 14028 + NTIA Minimum Elements** — still define the SBOM baseline (data fields, dependency depth, SPDX/CycloneDX/SWID). A 2025 update is out for public comment.
- **OMB M-26-05 (23 Jan 2026)** — rescinded the M-22-18 / M-23-16 attestation mandate. Self-attestation is no longer government-wide; agencies set their own risk-based assurance and may require an SBOM at their discretion.
- **FDA §524B** — the one hard gate: no complete SBOM, no premarket submission (Refuse-to-Accept since 1 Oct 2023).
- **HIPAA** — the proposed Security Rule update would require a versioned technology asset inventory (SBOM-adjacent), but it is not final.

### Why SBOM supports GRC
- **Governance:** an authoritative, machine-readable component inventory.
- **Risk:** continuous matching of that inventory against CVE and VEX data to prioritize real exposure.
- **Compliance:** one SBOM/VEX artifact set answers NIST SSDF (PS.3, PW.4, RV.1/RV.2), ISO 27001, SOC 2 and PCI DSS 4.0 (6.3.2), instead of rebuilding evidence for each audit.

## EU regulations

### Cyber Resilience Act (CRA) — Regulation (EU) 2024/2847
- **What it is:** horizontal cybersecurity legislation applying to any "product with digital elements" placed on the EU market. In force since 10 Dec 2024; main obligations apply from 11 Dec 2027, with vulnerability and incident reporting from 11 Sept 2026.
- **SBOM requirement:** the [first legally binding SBOM obligation in any jurisdiction](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) — manufacturers must draw up an SBOM in a commonly used, machine-readable format covering at least top-level dependencies (Annex I), maintained throughout the support period. Public disclosure is not required; SPDX and CycloneDX are the de-facto formats.
- **GRC angle:** establishes SBOM as a condition of market access in the EU, and underpins the mandated vulnerability handling and the 24-hour / 72-hour / 14-day incident reporting obligations.

### NIS2 Directive — Directive (EU) 2022/2555
- **What it is:** a cybersecurity risk-management framework for essential and important entities across 18 critical sectors. The transposition deadline was 17 Oct 2024; it applies through national law.
- **SBOM requirement:** no explicit statutory requirement. However, Article 21(2)(d) mandates supply-chain security measures, and [ENISA guidance together with Implementing Regulation (EU) 2024/2690](https://codekeeper.co/articles/sbom-compliance-what-cra-nis2-and-dora-require) point to requiring "information describing the hardware and software components" from suppliers.
- **GRC angle:** SBOMs constitute the practical evidence auditors and regulators rely on when assessing supply-chain risk management.

### NIS2 in Czechia — Act No. 264/2025 Sb. (zákon o kybernetické bezpečnosti)
- **What it is:** the Czech transposition of NIS2, [in force since 1 Nov 2025](https://nukib.gov.cz/en/infoservis-en/news/2186-information-about-the-nis2-transposition-in-the-czech-republic/). It is a full re-codification — repealing the 2014 act rather than amending it — and extends scope to additional sectors and to public administration.
- **SBOM requirement:** not named. The act nonetheless **exceeds the NIS2 directive on supply-chain security**: regulated entities must ensure that their key suppliers and service providers also meet the requirements. It further introduces the category of **"strategically significant services"** — regulated services whose disruption could materially affect state security or public order.
- **GRC angle:** supplier and component transparency must be evidenced, and an SBOM is the practical artifact for doing so. This is the level at which the obligations take legal effect, rather than the directive in the abstract.

### DORA — Regulation (EU) 2022/2554
- **What it is:** digital operational resilience requirements for the EU financial sector. Applicable since 17 Jan 2025.
- **SBOM requirement:** the regulation centers on ICT third-party risk; SBOMs support the required component transparency and the ICT third-party risk register.
- **GRC angle:** assists financial entities in evidencing operational resilience and managing ICT supply-chain risk.

### EU AI Act — Regulation (EU) 2024/1689
- **What it is:** the EU's horizontal AI regulation, phased in from Aug 2024. High-risk systems (Annex III) carry the most substantial obligations — risk management, data governance, technical documentation, conformity assessment, registration and post-market monitoring. The timeline is subject to revision: a [provisional Omnibus VII agreement (7 May 2026)](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act) would defer high-risk Annex III obligations to 2 Dec 2027.
- **SBOM requirement:** none explicit — the AI Act does **not** mandate an SBOM or AIBOM by name. It does require **technical documentation (Annex IV)** and record-keeping for high-risk systems, covering the system, its components, its data and the development process.
- **GRC angle:** those documentation obligations correspond closely to what an **AIBOM** would provide. It represents the strongest regulatory driver for AIBOM despite not naming it, and is the instrument most directly relevant to this project.

## US regulations

### Executive Order 14028 and the NTIA Minimum Elements
- **What it is:** EO 14028, "Improving the Nation's Cybersecurity" (May 2021), directed the Department of Commerce and NTIA to define what an SBOM must contain. It remains in effect.
- **SBOM requirement:** the [NTIA "Minimum Elements for an SBOM"](https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom) (July 2021) set the baseline — the required data fields, the depth of dependency analysis, and the accepted formats (SPDX, CycloneDX, SWID). A 2025 update to the minimum elements is out for public comment.
- **GRC angle:** this is the reference definition on which US federal software procurement is built, and the baseline any SBOM should meet.

### OMB software-security memoranda (M-22-18 / M-23-16, rescinded by M-26-05)
- **What it was:** M-22-18 (Sept 2022) and M-23-16 required software producers selling to federal agencies to self-attest to secure development practices (NIST SSDF) using a common Secure Software Development Attestation Form, with an SBOM available to be requested.
- **Current status:** [OMB M-26-05 (23 Jan 2026)](https://www.whitehouse.gov/wp-content/uploads/2026/01/M-26-05-Adopting-a-Risk-based-Approach-to-Software-and-Hardware-Security.pdf) rescinded both memoranda. Self-attestation is no longer required government-wide; agencies now set their own risk-based assurance and may, at their discretion, use the attestation form, require an SBOM, or rely on NIST SP 800-218. EO 14028 itself is unchanged.
- **GRC angle:** SBOM remains one of the discretionary assurance options. The direction of travel is away from a single blanket form and toward substantive, auditable artifacts (SBOM and VEX) selected according to each agency's risk.

### FDA Section 524B — medical devices
- **What it is:** added by the Consolidated Appropriations Act, 2023 (signed Dec 2022) and effective 29 Mar 2023. It applies to "cyber devices."
- **SBOM requirement:** manufacturers must provide an [SBOM](https://www.fda.gov/medical-devices/digital-health-center-excellence/cybersecurity) covering the commercial, open-source and off-the-shelf components in premarket submissions (510(k), PMA, De Novo and others). Since 1 Oct 2023 the FDA issues Refuse-to-Accept notices for submissions lacking a complete SBOM.
- **GRC angle:** the clearest case in the US of SBOM as a condition of market access rather than guidance — no SBOM, no submission.

### HIPAA — healthcare
- **What it is:** the US health-data law; its Security Rule governs safeguards for electronic protected health information (ePHI).
- **SBOM requirement:** the current rule contains none. The proposed update ([NPRM published 6 Jan 2025](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information) — the most substantial revision since 2013) would require a technology asset inventory and network map covering every asset that touches ePHI, including its version and accountable owner, reviewed at least every 12 months, alongside risk analysis, MFA, encryption, biannual vulnerability scanning and annual penetration testing. SBOM appears as an emerging expectation rather than a firm requirement.
- **Status:** not final. The rulemaking has slipped and there is no confirmed final date, so this is direction of travel rather than current law.
- **GRC angle:** a versioned asset inventory sits very close to an SBOM; if the rule is finalized, an SBOM would be the natural way to produce and maintain that inventory for software.

## How SBOM maps to GRC frameworks

Even where no law requires it, an SBOM serves as reusable evidence across several GRC frameworks. The pattern is to produce the SBOM (and VEX) once in the release pipeline and reuse it across audits, rather than rebuilding the evidence each time.

### NIST SSDF (SP 800-218)
- The secure-development framework US federal guidance points to, and the one agencies may still require under M-26-05.
- SBOM is the artifact behind **PS.3** (archive each release with sufficient component evidence), a primary input to **PW.4** (inventory and reuse of third-party components), and to **RV.1 / RV.2** (identify and prioritize vulnerabilities in shipped components). — [NIST SP 800-218](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-218.pdf)

### ISO/IEC 27001
- The core information-security management standard; its controls cover asset inventory and supplier relationships.
- An SBOM provides the component-level inventory and supplier-transparency evidence auditors expect for software and third-party asset management.

### SOC 2
- Trust-services criteria covering change management and vendor/third-party risk.
- SBOMs evidence which components ship in each release and support ongoing third-party risk monitoring.

### PCI DSS 4.0
- Requirement 6.3.2 expects an inventory of bespoke and custom software together with the third-party and open-source components it incorporates.
- An SBOM is a direct means of producing and maintaining that inventory.

---
Source & discussion: [issue #2](https://github.com/RedHatResearch/sbom-security/issues/2)
