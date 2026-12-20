# NIS2 SME supply-chain checklist

**Audience:** EU SME suppliers that receive NIS2 security questionnaires from larger customers, and SMEs that may themselves fall in scope of national NIS2 law.

**Legal baseline:** Directive (EU) 2022/2555 (NIS2), Article 21 (cybersecurity risk-management measures) and Article 23 (incident reporting). In the Netherlands, NIS2 is implemented by the Cyberbeveiligingswet (Cbw), in force since 15 August 2026.

**How to use:** Tick each item when you have a current document, setting, or named owner. Add a short evidence note (file name, system, date).

## Disclaimer

This document is a practical reference checklist published by KlaarKracht. It is not legal advice, and it is not a formal audit, certification, or conformity assessment.

NIS2 is a directive. Member States implement it in national law, and sector rules can add detail. Always check the current official texts for your country. Using this checklist does not create a client relationship with KlaarKracht or Cinder B.V.

## 1. Scope and customer pressure

- [ ] We have checked whether our organisation is an essential or important entity under national NIS2 law (sector, size, and service type).
- [ ] If we are out of statutory scope, we have still listed customers that are in scope and that send supplier questionnaires.
- [ ] We have named an internal owner for NIS2 and supply-chain security answers.
- [ ] Management has approved the information-security approach and reviews it at least yearly (NIS2 Article 20 management duties, where in scope).
- [ ] We keep a register of NIS2 questionnaires received, the deadline, the sender, and the answer version sent.

## 2. The ten Article 21(2) measures

NIS2 Article 21(2) requires an all-hazards approach. At a minimum, measures must cover the ten areas below. For an SME, "appropriate and proportionate" still means you can show what you do, who owns it, and what evidence exists.

### 2.1 Article 21(2)(a): policies on risk analysis and information system security

- [ ] We have a short written information-security policy approved by management.
- [ ] We keep a risk register covering confidentiality, integrity, and availability of key systems.
- [ ] Risks have an owner, a likelihood and impact score, and a treatment decision.
- [ ] The risk assessment is reviewed after major changes and at least yearly.

### 2.2 Article 21(2)(b): incident handling

- [ ] We have a written incident procedure (detect, contain, recover, learn).
- [ ] Staff know how to report a suspected incident, including outside office hours.
- [ ] We keep an incident log with dates, impact, actions, and lessons learned.
- [ ] If we are in NIS2 scope, we can meet the Article 23 reporting clock: early warning within 24 hours of becoming aware of a significant incident, incident notification within 72 hours, and a final report within one month.
- [ ] We know which national CSIRT or authority receives reports in our Member State.

### 2.3 Article 21(2)(c): business continuity, backup, disaster recovery, and crisis management

- [ ] Critical systems and data are backed up on a defined schedule (a 3-2-1 pattern is a common SME baseline).
- [ ] At least one backup copy is offline or immutable against ransomware.
- [ ] We have tested a restore in the last 12 months and kept the result.
- [ ] We have target recovery times (RTO) and recovery points (RPO) for critical services.
- [ ] We have a short crisis contact list (management, IT, key suppliers, customers).

### 2.4 Article 21(2)(d): supply chain security

- [ ] We keep a register of direct ICT suppliers and service providers (cloud, MSP, software, payroll, website).
- [ ] Critical suppliers have a contract or data-processing agreement that covers security duties.
- [ ] We check supplier security posture before onboarding and at renewal (for example ISO/IEC 27001, SOC 2, or a completed questionnaire).
- [ ] We know where customer data is stored and whether it leaves the EU/EEA.
- [ ] We can answer a customer questionnaire without overstating controls we do not have.

### 2.5 Article 21(2)(e): acquisition, development, and maintenance, including vulnerability handling

- [ ] New software and cloud services go through a simple security check before use.
- [ ] Operating systems, browsers, and business applications are patched on a defined cycle.
- [ ] We track known vulnerabilities on internet-facing systems.
- [ ] We have a way to receive and act on vulnerability reports.
- [ ] Unsupported software is identified and either replaced or isolated.

### 2.6 Article 21(2)(f): assessing whether measures work

- [ ] We periodically check that stated controls actually operate (access reviews, backup tests, patch reports).
- [ ] Findings become actions with an owner and a due date.
- [ ] Management sees a short status of open security actions.

### 2.7 Article 21(2)(g): basic cyber hygiene and training

- [ ] Staff receive security awareness training at hire and at least yearly.
- [ ] Training covers phishing, password hygiene, device locking, and reporting of suspicious messages.
- [ ] We have rules for public AI tools and for sharing customer data.
- [ ] We keep a training attendance or completion record.

### 2.8 Article 21(2)(h): cryptography and encryption

- [ ] Laptops and phones that hold business data use full-disk encryption.
- [ ] Data in transit to customers and cloud services uses current TLS.
- [ ] We have a simple rule for when extra encryption is required (for example USB media or email attachments with personal data).
- [ ] Encryption keys and recovery codes are stored securely, with a named owner.

### 2.9 Article 21(2)(i): human resources security, access control, and asset management

- [ ] We keep an inventory of laptops, servers, cloud tenants, and critical applications.
- [ ] Each user has a unique account. Shared admin accounts are avoided or tightly controlled.
- [ ] Access follows least privilege and is reviewed when people join, change role, or leave.
- [ ] Leavers lose access on the last working day, or within 24 hours.
- [ ] Joiners and leavers are recorded.

### 2.10 Article 21(2)(j): multi-factor authentication and secured communications

- [ ] MFA is enabled for email, VPN, remote access, cloud admin, and finance systems.
- [ ] Admin accounts use MFA without exception.
- [ ] We use secured channels for sensitive voice, video, or text where the risk requires it.
- [ ] We have a fallback contact method if the main email or phone system is down.

## 3. SME supplier questionnaire readiness

Use this block when a customer sends a NIS2 or supply-chain security questionnaire.

- [ ] We can describe our legal entity, sites, and the service we deliver to that customer.
- [ ] We can map our answers to the ten Article 21(2) measures above.
- [ ] We can attach or point to: security policy, incident procedure, backup procedure, access-control rules, and supplier register.
- [ ] We state honestly where a control is planned rather than in place, with a date.
- [ ] We know which answers contain confidential detail and send them through the customer's agreed channel.
- [ ] A named person reviews the questionnaire before it is sent.
- [ ] We keep a copy of the submitted answers and the evidence pack.

## 4. Evidence pack to keep ready

- [ ] Information-security policy (1 to 3 pages is enough for many SMEs)
- [ ] Risk register and last review date
- [ ] Incident log and reporting contacts
- [ ] Backup configuration and last restore test
- [ ] Asset and account inventory
- [ ] MFA screenshot or admin export (without secrets)
- [ ] Training record
- [ ] Supplier register and sample contract clauses
- [ ] Patch or vulnerability report for the last quarter

## Full toolkit (optional)

For a macro-free Excel evidence workbook, 38 sample questionnaire answers, and Word policy templates, see the KlaarKracht EU NIS2 Supply Chain Compliance Kit: [https://klaarkracht.nl/en/nis2-supply-chain/](https://klaarkracht.nl/en/nis2-supply-chain/)

Dutch Cbw edition: [https://klaarkracht.nl/nis2-cbw/](https://klaarkracht.nl/nis2-cbw/)

Catalog: [https://klaarkracht.nl/tools/](https://klaarkracht.nl/tools/)
