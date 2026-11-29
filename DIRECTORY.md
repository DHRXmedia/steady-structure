# DGX Technologies — Repository Directory

> **Purpose:** Central navigation index for the DGX Technologies corporate planning repository.  
> **Repository:** [DHRXmedia/steady-structure](https://github.com/DHRXmedia/steady-structure)  
> **Default branch:** `main`

This repository is the working source of truth for DGX Technologies' corporate foundation, operating-brand architecture, business planning, and future supporting documentation.

## Current root documents

| Document | Purpose | Status |
|---|---|---|
| [DGX_TECHNOLOGIES_CORPORATE_STRUCTURE.md](./DGX_TECHNOLOGIES_CORPORATE_STRUCTURE.md) | Founding philosophy, parent-company identity, operating brands, intended structure, shared services, strategy, and roadmap | **Created** |
| [DIRECTORY.md](./DIRECTORY.md) | Repository index and documentation map | **Created** |

## Planned repository structure

The following is the intended organization as the documentation library grows. A section marked **Planned** is a documentation destination, not a claim that its folder or files have already been created.

```text
steady-structure/
|
|-- DGX_TECHNOLOGIES_CORPORATE_STRUCTURE.md
|-- DIRECTORY.md
|-- README.md                                      [Planned]
|
|-- corporate/                                     [Planned]
|   |-- CORPORATE_GOVERNANCE.md
|   |-- OWNERSHIP_AND_ENTITY_STRATEGY.md
|   |-- CORPORATE_POLICIES.md
|   |-- RISK_AND_COMPLIANCE.md
|   \-- CORPORATE_HISTORY.md
|
|-- brands/                                        [Planned]
|   |-- DHRX_INFRASTRUCTURE/
|   |   |-- BRAND_OVERVIEW.md
|   |   |-- SERVICE_CATALOG.md
|   |   |-- TARGET_MARKETS.md
|   |   |-- CAPABILITY_STATEMENT.md
|   |   \-- BUSINESS_DEVELOPMENT_PLAN.md
|   |
|   |-- DKM_INTERACTIVE/
|   |   |-- BRAND_OVERVIEW.md
|   |   |-- SERVICE_CATALOG.md
|   |   \-- DEVELOPMENT_ROADMAP.md
|   |
|   |-- DHD_INDUSTRIAL/
|   |   |-- BRAND_OVERVIEW.md
|   |   |-- SERVICE_CATALOG.md
|   |   \-- DEVELOPMENT_ROADMAP.md
|   |
|   \-- DH_DESIGNS/
|       |-- BRAND_OVERVIEW.md
|       |-- SERVICE_CATALOG.md
|       \-- DEVELOPMENT_ROADMAP.md
|
|-- business-development/                          [Planned]
|   |-- MARKET_RESEARCH.md
|   |-- PROCUREMENT_STRATEGY.md
|   |-- CONTRACT_PIPELINE.md
|   |-- PARTNERSHIPS_AND_SUBCONTRACTING.md
|   \-- PRICING_AND_PROPOSALS.md
|
|-- operations/                                    [Planned]
|   |-- PROJECT_DELIVERY_FRAMEWORK.md
|   |-- QUALITY_ASSURANCE.md
|   |-- DOCUMENT_CONTROL.md
|   |-- TECHNOLOGY_AND_SYSTEMS.md
|   \-- RESOURCE_AND_STAFFING_PLAN.md
|
|-- finance/                                      [Planned]
|   |-- STARTUP_BUDGET.md
|   |-- FINANCIAL_MODEL.md
|   |-- CASH_FLOW_AND_CONTROLS.md
|   \-- INSURANCE_AND_RISK_COSTS.md
|
|-- legal-and-compliance/                          [Planned]
|   |-- ENTITY_FORMATION_CHECKLIST.md
|   |-- REGISTRATIONS_AND_CERTIFICATIONS.md
|   |-- CONTRACTING_REQUIREMENTS.md
|   \-- PROFESSIONAL_LICENSING.md
|
|-- portfolio/                                    [Planned]
|   |-- PROJECT_INDEX.md
|   |-- DEMONSTRATION_PROJECTS.md
|   \-- CASE_STUDY_STANDARDS.md
|
\-- resources/                                   [Planned]
    |-- SOFTWARE_AND_TOOLING.md
    |-- EQUIPMENT_AND_FIELD_SERVICES.md
    |-- REFERENCE_MATERIALS.md
    \-- GLOSSARY.md
```

## Directory conventions

### 1. Root

Keep only high-level, company-wide documents in the repository root. The corporate structure charter and this index belong here.

### 2. Corporate

Use for parent-company identity, governance, ownership planning, corporate policies, and company-wide decisions.

### 3. Brands

Give each operating brand its own documentation area. Brand documents should define that brand's identity, services, customers, capabilities, and growth plan without duplicating parent-company governance.

### 4. Business development

Use for market research, procurement strategy, opportunity tracking, proposal standards, pricing, and strategic partnerships. Keep live opportunity records current and identify source dates.

### 5. Operations

Use for repeatable project delivery, quality assurance, document control, staffing, technology, and shared operating procedures.

### 6. Finance

Use for budgets, financial assumptions, forecasts, cash-flow planning, and internal financial controls. Do not commit credentials, account numbers, or confidential banking information to the repository.

### 7. Legal and compliance

Use for formation checklists, registrations, certifications, contract requirements, insurance considerations, and professional licensing research. Legal documents and sensitive records should be stored only when repository access and confidentiality controls are appropriate.

### 8. Portfolio

Use for project indexes, demonstration projects, case-study standards, and approved examples of work. Clearly label concept work and demonstrations; do not represent them as client commissions.

### 9. Resources

Use for software, hardware, equipment, reference material, terminology, and technical standards.

## Documentation standards

- Use Markdown (`.md`) for planning documents and indexes.
- Use descriptive, consistent, uppercase filenames with underscores.
- Link new documents from this index when they are added.
- Distinguish **Approved**, **Working Draft**, **Planned**, and **Archived** material where status matters.
- Include an owner or responsible role, last-reviewed date, and status in documents that require ongoing maintenance.
- Date time-sensitive research and verify procurement, regulatory, and pricing information before acting on it.
- Do not commit passwords, API keys, private customer data, protected project information, or confidential financial records.
- Avoid duplicate sources of truth. Link to the authoritative document instead of copying content into multiple files.
- Keep company-wide decisions in the corporate area and operating-brand decisions in the relevant brand area.

## Change management

When a new document or folder is created:

1. Confirm its purpose and authoritative owner.
2. Place it in the appropriate section.
3. Add it to this index with a short description and status.
4. Link related documents where useful.
5. Update this index whenever paths or document names change.

**Index maintenance rule:** If the repository structure changes, update `DIRECTORY.md` in the same change whenever practical.
