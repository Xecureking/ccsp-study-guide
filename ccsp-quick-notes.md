# ISC2 CCSP Quick Exam-Day Triggers & Shared Responsibility Notes

> Part of the [CCSP Study Guide](./README.md). For the full 6-domain interactive cram sheet, see [XecureKing CCSP 1-Day Cheat Sheet](https://xecureking.com/resources/ccsp-cheat-sheets).

## Shared Responsibility Quick Map

| Layer | IaaS | PaaS | SaaS |
| :--- | :--- | :--- | :--- |
| **Data & Classification** | Customer | Customer | Customer |
| **IAM & User Access** | Customer | Customer | Customer (Shared Config) |
| **Application Code** | Customer | Customer | Provider |
| **Guest OS & Patching** | Customer | Provider | Provider |
| **Hypervisor & Virtualization** | Provider | Provider | Provider |
| **Physical Data Center** | Provider | Provider | Provider |

## Rapid Exam Triggers (Scenario -> Best Answer)

| Scenario Clue | Best Answer on the Exam |
| :--- | :--- |
| Securely deleting customer data on shared multitenant cloud SSDs | Cryptographic erasure (crypto-shredding) by destroying encryption keys |
| Who remains legally accountable for PII under GDPR in the cloud | Data Controller (the Cloud Customer), even when the CSP is the Data Processor |
| Best report to verify a CSP's controls operated effectively over time | SOC 2 Type II (review scope carve-outs and subservice organizations) |
| Standard specifically protecting PII in public cloud environments | ISO/IEC 27018 (ISO/IEC 27017 covers general cloud security controls) |
| Customer wants full cryptographic custody outside the CSP's KMS | Hold Your Own Key (HYOK) using external customer-controlled HSMs |
| Protecting data across unsanctioned Shadow IT SaaS apps | Cloud Access Security Broker (CASB) + DLP policies |
| Legal dispute requires halting automated deletion of cloud emails | Legal Hold (eDiscovery — ISO/IEC 27050) |

## Benchmark Your Readiness (Free)
- [Take the Free 20-Question CCSP CAT Diagnostic](https://xecureking.com/resources/ccsp)
