# ITIL 4 – Helpdesk Fundamentals

> Personal reference for the IT helpdesk roadmap.
> Last updated: 2027-01-02

---

## Core Concepts

### Incident vs Problem vs Service Request

| Dimension | Incident | Problem | Service Request |
|-----------|----------|---------|-----------------|
| Definition | Unplanned interruption or quality reduction | Root (or potential) cause of one or more incidents | Formal request for something standard |
| Trigger | Something stops working | Recurring or major incidents | User needs something new |
| Goal | Restore service ASAP | Find & eliminate root cause | Fulfill per policy |
| Timeframe | Minutes–hours (SLA-driven) | Days–weeks | Days (catalog-defined) |
| Example | Email server down | Memory leak causing weekly outages | New laptop for a hire |

> A problem can be raised even without an active incident — monitoring may detect it first.

### Change Enablement

The practice that **assesses risk, authorizes, and schedules** changes to services.

| Type | Risk | Authorization |
|------|------|---------------|
| Standard | Low, well-understood, repeatable | Pre-approved |
| Normal | Medium–high | Assessed then approved (CAB or delegated) |
| Emergency | Urgent (restore service during major incident) | Fast-tracked, reviewed afterward |

### Impact, Urgency & Priority

- **Impact** – how much of the business is affected (one user → department → whole company).
- **Urgency** – how quickly consequences escalate.

Priority = Impact × Urgency (matrix is org-defined, not mandated by ITIL 4):

| Impact ↓ / Urgency → | High | Medium | Low |
|----------------------|------|--------|-----|
| High | P1 | P2 | P3 |
| Medium | P2 | P3 | P4 |
| Low | P3 | P4 | P5 |

### SLA (Service Level Agreement)

A documented agreement between service provider and customer covering:

1. Services in scope
2. Targets per priority (e.g. 15-min first response for P1)
3. Measurement & reporting method
4. Responsibilities of both sides
5. Exclusions (planned maintenance, force majeure)
6. Remedies if a target is missed

---

## Sources

| Source | URL |
|--------|-----|
| ITIL 4 Change Enablement Practice Guide (official PDF) | [link](https://s3.amazonaws.com/thinkific/file_uploads/381835/attachments/491/75a/635/Change-enablement.pdf) |
| AWS Well-Architected – Change Enablement in ITIL 4 | [link](https://docs.aws.amazon.com/wellarchitected/latest/change-enablement-in-the-cloud/change-enablement-in-itil4.html) |
| IT Process Wiki – Service Level Management | [link]([https://wiki.en.it-processmaps.com/index.php/Service_Level_Management](https://web.archive.org/web/20261122151427/https://wiki.en.it-processmaps.com/index.php/Main_Page)) |
| YaSM Service Management Wiki | [link](https://yasm.com/wiki/en/index.php/Service_Level_Management) |
| The Knowledge Academy – Priority Matrix | [link](https://www.theknowledgeacademy.com/blog/incident-priority-matrix/) |
| Matrix42 – ITIL 4 Incident Management | [link](https://www.matrix42.com/en/incident-management) |
| PeopleCert – ITIL 4 Foundation (canonical glossary) | [link](https://www.peoplecert.org/) |   
