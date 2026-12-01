# Honorare — Project

## What it is

A SaaS platform for medical payment control, focused on UNIMED. It is not an EMR, a scheduler, or a clinic-management system. It is a **running account (conta-corrente) between a physician and the health-plan operator**: it predicts what the physician should be paid and reconciles that against what was actually paid.

## Customer

A single billing company that manages payment control for physicians — mostly surgeons and anesthesiologists who see UNIMED patients. Today it runs on Excel spreadsheets.

The customer is the billing company. Physicians are **end users** with their own login to view their payments and reports.

## The problem it solves

A physician who works with a health plan has no clear view of:

- How much they will be paid for each procedure (complex rules: porte, apartamento surcharge, access route, urgency, role)
- What has already been paid vs. what is still outstanding
- When the operadora applied a glosa unfairly (an opportunity to dispute)

The billing company does this control by hand in spreadsheets today. Honorare automates it.

## MVP scope

1. **Multi-level authentication** (Google OAuth 2.0, passwordless — SaaS admin, TenantAdmin and Médico; multi-tenant with isolation by `TenantId` and `MedicoId`)
2. **Manual data entry** (no OCR in the MVP — manual input, same as the current spreadsheet)
3. **Payment calculation** (engine with UNIMED rules — indispensable; it is what determines the VL CORRETO of each procedure)
4. **Recording amounts paid** directly per guia item (manually or via CSV import)
5. **Recurso generation** (a formatted PDF per physician/period listing guias with a discrepancy, the VL CORRETO, the amount paid, the amount to claim, and a note — this is the product's central deliverable)
6. **Physician portal** (PWA) to view pending guias and notes
7. **Glosa auditing**, with discrepancy identification

**Observação field:** every guia has a free-text `Observacao` field, filled in by the admin and visible to the physician. It records the justification for the discrepancy (e.g. "Paid below the agreed amount; billed as outpatient when it was a C-section"). This field is highlighted in the generated recurso.

## Out of scope for the MVP

- OCR / automatic extraction from photos (phase 2 — entry via a photo of the guia)
- Native Flutter app (PWA was chosen; Flutter as a phase 2 if it proves justified)
- Automatic SaaS subscription billing (manual in the MVP)
- Multiple customers / billing companies (the multi-tenant structure is in place, but initial operation is single-customer)
- Operadoras other than UNIMED with automatic calculation (the pluggable structure is ready via `IPricingRuleSet`; convênios without a negotiated table use `NullRuleSet` — status and notes only, no expected-value calculation)

## Expected volume

100–500 guias/month at the current customer.

## Realistic timeline

12–16 focused weeks for a complete MVP (backend + admin + basic physician PWA).
Cutting scope brings this to 6–10 weeks if needed (see `NEXT_STEPS.md`).

## Team and tooling

- Solo development (most likely)
- Claude Code as the assistant
- Monorepo repository

## Critical stakeholders

- **Current customer** (billing company): product decisions, workflow validation
- **The customer's physicians**: PWA users, UX validation
- **Operadoras (UNIMED)**: the counterparty; the system must be correct against their rules to produce valid disputes

## Critical open items (non-code)

- [x] Check the "Honorare" trademark at INPI (classes 9, 35, 36, 42) — available
- [ ] Register the `.com.br`, `.app.br`, `.med.br` domains — available, purchase pending
- [ ] Obtain 15–20 real, already-paid UNIMED guias to validate the calculation engine
- [ ] Define the customer contract: limitation of liability, LGPD (controller vs. processor)
