# Troubleshooting Methodology

> Structured approach to diagnosing and resolving incidents.
> Part of the IT helpdesk roadmap.

---

## The 6 Steps

| # | Step | What you do | Key output |
|---|------|-------------|------------|
| 1 | **Detect & Log** | Capture the report (phone, email, portal, monitoring). Record time, user, service, symptoms. | Incident record with unique ID |
| 2 | **Categorise & Prioritise** | Assign category (e.g. Network > VPN) and priority from the impact × urgency matrix. | Category + priority → SLA clock starts |
| 3 | **Initial Diagnosis** | Check knowledge base, known errors, recent changes. Try a documented fix. Form a hypothesis. | "I can fix this" or "I need to escalate" |
| 4 | **Investigate & Escalate** | If not resolved at L1, transfer to the right specialist group (functional) or notify management (hierarchical). | Escalated ticket with full context |
| 5 | **Resolve & Recover** | Apply fix or workaround. Verify service is restored from the user's perspective, not just the monitor. | Service restored, resolution noted |
| 6 | **Close & Review** | Confirm with the user, set closure category, close the ticket. Flag recurring/major incidents to problem management. | Closed record + knowledge captured |

> ITIL 4 does not mandate a fixed sequence — these six stages are what most service desks run. Adapt to your context.

---

## Asking Good Questions (Step 3 in practice)

The first-line agent's job is to **form a quick hypothesis** and gather enough detail to either fix it or hand off cleanly. Good questions:

### Scope
- "Gäller felet bara dig eller flera användare?" *(Is it just you or multiple users?)*
- "Vilken tjänst/programvara är det som inte fungerar?"
- "Påverkar det hela organisationen eller bara din avdelning?"

### Timeline
- "Har det fungerat tidigare? När fungerade det sist?"
- "När upptäckte du problemet?"
- "Har något ändrats nyligen (uppdatering, ny enhet, ny användare)?"

### Symptoms
- "Vad exakt händer? Vilket meddelande/felkod ser du?"
- "Kan du beskriva stegen som leder till felet?"
- "Fungerar det ibland eller alltid felaktigt?"

### Context
- "Vilken enhet/nätverk använder du just nu?"
- "Har du provat att starta om programmet/enheten?"
- "Fungerar det på en annan enhet eller nätverk?"

### Escalation triggers
- Multiple users affected → raise priority, consider major incident
- Recurring pattern → link to a problem record
- Recent change correlated → check change schedule

---

## Escalation Types

| Type | When | Example |
|------|------|---------|
| **Functional** | You need specialist expertise | L1 → Network team, DBA, vendor |
| **Hierarchical** | SLA is at risk or business impact is high | Notify service owner / management |

Escalate **before** the SLA is breached, not after.

---

## Sources

| Source | URL |
|--------|-----|
| SMC Consulting – Incident Management (ITIL 4) | [link](https://www.smcconsulting.be/incidents-itsm) |
| Matrix42 – ITIL 4 Incident Management | [link](https://www.matrix42.com/en/incident-management) |
| InfraOn – ITIL Incident Management Best Practices | [link](https://infraon.io/blog/itil-incident-management-best-practices-tools/) |
| ITOC360 – Incident Management Process | [link](https://www.itoc360.com/incident-management-process/) |
| The Knowledge Academy – ITIL Incident Management | [link](https://www.theknowledgeacademy.com/blog/itil-incident-management/) |
| PeopleCert – ITIL 4 Foundation (canonical glossary) | [link](https://www.peoplecert.org/) |   
