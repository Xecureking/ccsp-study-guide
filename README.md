# ISC2 CCSP Study Guide, Cloud Data Lifecycle & Quick-Reference Notes

Concise, practitioner-written study notes, refreshed 6-domain weights, Cloud Data Lifecycle summaries, and shared responsibility tables for the **ISC2 CCSP (Certified Cloud Security Professional)** certification.

---

## Exam Snapshot & Official Experience Rules

| Metric | Official ISC2 Value |
| :--- | :--- |
| **Exam Format** | 100 – 150 Questions (CAT) / 125 Questions • 3 Hours (180 Minutes) |
| **Passing Score** | 700 / 1000 across all 6 domains combined |
| **Experience Requirement** | 5 years cumulative paid IT experience (3 years in information security + 1 year in 1+ CCSP domains) |
| **CISSP Waiver** | Holding an active **CISSP** in good standing waives the **entire 5-year CCSP experience requirement** |

---

## 6 Cloud Domains & Official Weights (Refreshed Outline)

| Domain | Topic Area | Weight | Core Focus |
| :--- | :--- | :---: | :--- |
| **Domain 1** | Cloud Concepts, Architecture and Design | 17% | NIST cloud traits, IaaS/PaaS/SaaS shared responsibility, secure cloud design |
| **Domain 2** | Cloud Data Security | **20%** | 6-phase Cloud Data Lifecycle, crypto-shredding, KMS/BYOK/HYOK, DLP, IRM |
| **Domain 3** | Cloud Platform and Infrastructure Security | 17% | Hypervisor isolation, SDN/VPC segmentation, containers, cloud BC/DR |
| **Domain 4** | Cloud Application Security | 16% | Secure SDLC, CI/CD gating, SAST/DAST/IAST/SCA, API gateways, SAML/OIDC |
| **Domain 5** | Cloud Security Operations | 17% | Multitenant forensics limits, SIEM/SOAR, OS hardening, change & patch control |
| **Domain 6** | Legal, Risk and Compliance | 13% | GDPR, ISO/IEC 27017 & 27018, SOC 2 Type II carve-outs, CSA STAR, SLAs |

---

## The 6-Phase Cloud Data Lifecycle (Domain 2 — Highest Weight)

| Phase | Key Security Controls |
| :--- | :--- |
| **1. Create** | Data classification, ownership assignment, tagging, and labeling at birth |
| **2. Store** | Encryption at rest (AES-256), KMS/BYOK/HYOK key custody separated from storage, access controls |
| **3. Use** | DLP, confidential computing / TEEs, memory protection, IRM/DRM |
| **4. Share** | TLS 1.3 in transit, API gateways, CASB, tokenization/masking, contractual controls |
| **5. Archive** | Long-term integrity checks (hashing), off-site/immutable backups, legal hold enforcement |
| **6. Destroy** | **Cryptographic erasure (crypto-shredding)** — destroy the encryption keys since multitenant SSDs cannot be physically shredded |

---

## High-Confusion Look-Alike Pairs

| Pair | Exact Difference on the Exam |
| :--- | :--- |
| **SOC 2 Type I vs. SOC 2 Type II** | Type I checks control design at a single point in time; Type II verifies operating effectiveness over 6–12 months (best for cloud vendor assurance). |
| **ISO/IEC 27017 vs. ISO/IEC 27018** | 27017 = cloud-specific security controls; 27018 = protecting Personally Identifiable Information (PII) in public clouds. |
| **Data Controller vs. Data Processor** | Controller (the Cloud Customer) decides why and how PII is processed and stays legally accountable; Processor (the CSP) processes data on behalf of the Controller. |
| **Portability vs. Interoperability** | Portability = moving data/apps to another CSP easily (avoids lock-in); Interoperability = systems working together across clouds via open APIs. |
| **BYOK vs. HYOK** | BYOK imports customer keys into the CSP’s KMS; HYOK keeps keys entirely inside customer-controlled HSMs outside the CSP. |

---

## Free Interactive Practice & Deep-Dive Guides (No Login Required)

- [Free 20-Question CCSP Adaptive CAT Diagnostic](https://xecureking.com/resources/ccsp) — 30-minute timed diagnostic with instant 700/1000 estimate and 6-domain proficiency report.
- [CCSP 1-Day Before Exam Cheat Sheet (All 6 Domains)](https://xecureking.com/resources/ccsp-cheat-sheets) — Complete 24-hour final review covering all 6 domains, contracts, and rapid triggers.
- [CISSP vs. CCSP: Which Certification Should You Take First?](https://xecureking.com/blog/cissp-vs-ccsp-which-certification-first)
- [Cloud Data Lifecycle & Crypto-Shredding: CCSP Domain 2 Guide](https://xecureking.com/blog/cloud-data-lifecycle-crypto-shredding-ccsp)
- [CCSP Certification Guide & 8-Week Study Plan](https://xecureking.com/blog/ccsp-certification-guide-study-plan)

---

## Contributing

Pull requests adding verified cloud security notes, standards updates, or errata corrections are welcome.

*Disclaimer: Independent open-source educational notes maintained by [XecureKing](https://xecureking.com). Not affiliated with, sponsored by, or endorsed by ISC2, Inc.*
