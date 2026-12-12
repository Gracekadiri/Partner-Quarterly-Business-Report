# Resolving KPI Discrepancies, Data Quality Gaps and Uncontrolled Access to Sensitive Data

A healthcare data governance project covering KPI standardisation, data quality management and role-based access to patient data, aligned to the Nigeria Data Protection Act (NDPA) 2023.

---

## Problem Statement

Departments regularly reported different figures for the same operational metrics. In monthly management reporting, Nursing and Medical Records gave different bed occupancy rates for the same period, making it hard for leadership to know which numbers to trust for staffing, bed planning and budgeting.

Underlying issues included:

- KPI definitions were unwritten and had no named owners.
- Recurring data errors were corrected manually each month without addressing the cause.
- Access to patient records was not matched to job roles.

**Stakeholders:** Executive management, Head of Nursing, Head of Medical Records, Finance, Data Protection Officer.

---

## Objectives

1. Establish one approved definition and a named owner for each core KPI.
2. Standardise business terms and data fields across departments.
3. Define data quality rules and a process for raising, resolving and closing data issues.
4. Restrict access to patient data by role, in line with the NDPA 2023.
5. Assign clear accountability for maintaining these standards.

---

## Data Source

Monthly departmental reports and patient admission records from a healthcare organisation. This is a composite, anonymised case study: the organisation is not named, and all figures and records have been changed to protect confidentiality.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Excel | Worked KPI calculations, dictionaries and access matrix |
| Markdown / GitHub | Documentation and version control |
| Canva | Project visuals |

---

## Approach

| Phase | Activity | Output |
|---|---|---|
| 1. Audit | Compared departmental reports to identify KPIs reported differently | List of conflicting KPIs |
| 2. Analysis | Applied both bed occupancy methods to the same records to isolate the cause | Worked calculation |
| 3. Agreement | Consulted both departments, approved one definition and communicated it to staff | Decision log, staff announcement |
| 4. Standards | Documented business terms, KPIs and data fields | Glossary, KPI dictionary, data dictionary |
| 5. Data quality | Defined rules with owners and an issue management process | Data quality rules, issue SOP |
| 6. Access and privacy | Mapped record access to role needs and assessed practice against the NDPA 2023 | Access matrix, NDPA checklist |
| 7. Ownership | Assigned responsibility for maintaining each standard | RACI matrix |

---

## Key Findings

| Area | Finding |
|---|---|
| KPI definitions | Nursing reported [92%] bed occupancy and Medical Records reported [78%] for the same month. Nursing used open, staffed beds as the denominator; Medical Records used all beds, including closed ones. |
| Edge cases | Same-day discharges were counted differently across departments, which also affected Average Length of Stay. |
| Data quality | Missing discharge dates and similar errors were corrected manually each month, with no record of the cause. |
| Access | Billing staff could view full clinical records not required for their role. |

---

## Business Recommendations

1. Adopt the approved KPI definitions and owners before monthly leadership reports are published.
2. Log and resolve data issues through the issue SOP, fixing causes at the point of entry.
3. Apply role-based access to patient data and review permissions quarterly.
4. Close the gaps identified in the NDPA 2023 checklist.
5. Maintain all standards through the owners named in the RACI matrix.

---

## Outcomes

- Nursing and Medical Records report the same bed occupancy rate ([85%]) from the same data.
- [X] core KPIs have an approved definition and a named owner.
- Every role has a documented level of access to patient data.

---

## Preview

![Bed occupancy: before and after standardisation](images/bed_occupancy.png)

---

## Files in this Repository

| File | Contents |
|---|---|
| `01_definitions.md` | Business glossary, KPI dictionary and data dictionary |
| `02_bed_occupancy_case_study.md` | Reporting conflict, worked calculation, decision log and staff announcement |
| `03_data_quality.md` | Data quality rules and issue management SOP |
| `04_access_and_privacy.md` | Role-based access matrix and NDPA 2023 checklist |
| `05_roles_raci.md` | RACI matrix for data ownership and maintenance |
| `images/` | Project visuals |

---

## Contact

For questions about this project or support with similar challenges:

- **Email:** [your email]
- **LinkedIn:** [your LinkedIn URL]
- **Portfolio:** [your website URL]
