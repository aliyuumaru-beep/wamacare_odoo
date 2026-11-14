# MODULE_REGISTRY.md — WamaCare Odoo Module Registry

**Date:** 2026-11-13 | **Status:** ACTIVE — custom addons re-verified against `custom_addons/` on 2026-11-13; planning matrix TBC (Phase 12, KNOWN_ISSUES #35)

---

## Module Matrix

| Module Name | Technical Name | Purpose | Required | Type | Status | Notes |
|------------|---------------|---------|---------|------|--------|-------|
| Contacts | `contacts` | Beneficiaries, donors, vendors, partners | YES | Community | TBC | Core — must be first |
| Discuss | `mail` | Internal messaging, chatter | YES | Community | TBC | Base dependency |
| Project | `project` | Programme and activity management | YES | Community | TBC | Core NGO workflow |
| Purchase | `purchase` | LPO / procurement workflow | YES | Community | TBC | Nigerian procurement norm |
| Accounting | `account` | Invoices, bills, journals | YES | Community | TBC | Financial management |
| Analytic Accounting | `analytic` | Per-programme budget tracking | YES | Community | TBC | Donor/grant tracking |
| HR | `hr` | Employee records, departments | YES | Community | TBC | Staff management |
| Expenses | `hr_expense` | Staff expense claims | YES | Community | TBC | Programme expense tracking |
| Inventory | `stock` | Assets and equipment tracking | OPTIONAL | Community | TBC | If medical supply tracking needed |
| Maintenance | `maintenance` | Equipment register (ambulance, ultrasound) | OPTIONAL | Community | TBC | Preferred for fixed assets |
| Calendar | `calendar` | Field activity scheduling | OPTIONAL | Community | TBC | Programme calendar |
| Approvals | `approvals` | LPO and expense approval flows | OPTIONAL | Community | TBC | May be covered by purchase settings |
| Documents | `documents` | Attachment and document management | OPTIONAL | Community | TBC | Beneficiary consent forms, reports |
| Website/Portal | `website` | Beneficiary/partner self-service | NO | Community | — | Not required for CBO |
| Payroll | `hr_payroll` | Full payroll processing | OPTIONAL | Community | TBC | Assess after Phase 6 |

---

## Modules NOT to Install

| Module | Reason |
|--------|--------|
| Healthcare/EMR modules | WamaCare is NOT a clinic — no patient records |
| Pharmacy/POS modules | Not applicable |
| Manufacturing (MRP) | No production workflow |
| Sales (CRM→Sales) | CBOs generally don't sell — use `purchase` side only |
| E-commerce | Not required |
| Unknown third-party modules | Require explicit operator approval |

---

## Confirmed Installed — Phase 5 (2026-05-29)

Fresh Community database `wamacare_local` — 63 modules installed.

**NGO Core modules confirmed:**
| Module | Technical Name | Status |
|--------|---------------|--------|
| Contacts | `contacts` | INSTALLED |
| Project | `project` | INSTALLED |
| Purchase | `purchase` | INSTALLED |
| Accounting | `account`, `account_payment` | INSTALLED |
| Analytic Accounting | `analytic` | INSTALLED |
| HR | `hr`, `hr_skills`, `hr_org_chart` | INSTALLED |
| Expenses | `hr_expense` | INSTALLED |
| Maintenance | `maintenance`, `hr_maintenance` | INSTALLED |
| Calendar | `calendar` | INSTALLED |
| Product | `product`, `uom` | INSTALLED |
| Project+Purchase bridge | `project_purchase`, `project_account` | INSTALLED |
| Spreadsheet/Dashboard | `spreadsheet`, `spreadsheet_dashboard` | INSTALLED |

**Note:** Enterprise dump (284 modules) was NOT restored — incompatible with Community Edition.
See DECISION_LOG DEC-007 for full explanation.

---

## Custom Addons

Re-verified against `custom_addons/` on 2026-11-13 (DEC-009 governance reconciliation).

| Module | Version | Origin | Purpose | Status |
|--------|---------|--------|---------|--------|
| `wamacare_safeguarding` | 17.0.1.0.0 | WamaCare (custom) | Safeguarding cases, beneficiary access restriction (Phase B: BEN-007 to SAFE-006) | IN REPO, commit `8912d6a` (2026-06-01) |
| `wamacare_impact` | 17.0.1.0.0 | WamaCare (custom) | Impact/KPI tracking (Phase C: ME-005, ME-006, EXEC-004, EXEC-005) | IN REPO, commit `c293947` (2026-06-02) |
| `accounting_pdf_reports` | 17.0.1.3 | Odoo Mates (third party, LGPL-3) | Accounting PDF reports | IN REPO since `07e1843`; approval not on record (KNOWN_ISSUES #36) |
| `om_account_accountant` | 2.0.2 | Odoo Mates (third party, LGPL-3) | Accounting menus for Community | as above |
| `om_account_asset` | 17.0.1.0.3 | Odoo Mates (third party, LGPL-3) | Asset management | as above |
| `om_account_budget` | 17.0.1.0 | Odoo Mates (third party, LGPL-3) | Budget management (patched in `4569b63`) | as above |
| `om_account_daily_reports` | 17.0.1.1 | Odoo Mates (third party, LGPL-3) | Daily accounting reports | as above |
| `om_account_followup` | 17.0.2.0.4 | Odoo Mates (third party, LGPL-3) | Customer follow-up | as above |
| `om_fiscal_year` | 17.0.1.2 | Odoo Mates (third party, LGPL-3) | Fiscal years | as above |
| `om_recurring_payments` | 1.0.0 | Odoo Mates (third party, LGPL-3) | Recurring payments | as above |

Installation state in `wamacare_local` is not re-verified here (no live-database access in this change).

---

*Registry re-verified against `custom_addons/` on 2026-11-13. Phase 5 (database creation) completed on 2026-05-29; the installed list is in "Confirmed Installed" above. The planning matrix at the top still shows TBC; reconciling it is a Phase 12 task (KNOWN_ISSUES #35).*
