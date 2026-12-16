# Partner Quarterly Business Report (QBR)

A Power BI report for five partner businesses, with row-level security, documented KPIs and an automated data completeness check.

**[Watch the 1-minute demo](LINK-TO-LINKEDIN-POST)**: an admin login sees all five partners; two test partner logins see only their own.

> All data is simulated to reflect real-world partner reporting. No real patient or partner data was used.

## Problem statement

A direct primary care organization charges partner businesses a monthly fee for every covered member. At the end of every quarter it reports back to them, and they all want answers to two questions:

1. **Are our people using it?**
2. **Is this saving us money?**

The report also had to address three issues:

- Separate reports for five partners are slow to maintain, but sharing one report as it is would let any partner open the Partner filter and see the others' data.
- Savings and ROI can be calculated in different ways, so the KPIs needed agreed definitions.
- If a partner's monthly eligibility file arrives incomplete, the report would quietly show wrong numbers.

## Objectives

- Answer both partner questions in a two-page report.
- Serve all five partners from one report, without any partner seeing another's data.
- Define every KPI so partners and the organization read the numbers the same way.
- Stop the report from refreshing on incomplete eligibility data.

## Data source

16 CSV files generated with Python ([generate_data.py](data/generate_data.py)), covering January 2025 to September 2026 for five partners. The files are stored in Google Drive, and the Power BI semantic model refreshes from there.

The eligibility file has one missing partner-month on purpose (Desert Sun Distribution, August 2026) to test the data completeness check.

## Tools and technologies

Power BI Desktop, Power BI Service, Power Query, DAX, Power Automate, Google Drive, Python

## Approach

### 1. Metric definitions

Before building any visuals, I wrote a [data dictionary](data_dictionary.md) covering every KPI's calculation, source and assumptions. Counts such as enrolled members are taken at quarter end, so every figure on the page adds up.

### 2. Data model

Star schema built from the CSV files:

- **Facts:** FactVisits, FactPrescriptions, FactLabs, FactMemberMonths, FactEligibility
- **Dimensions:** DimDate, DimEmployer (partners), DimLocation, DimMember, DimProvider, DimVisitReason, DimMedication, DimLabTest
- **Reference:** BenchmarkAvoidedCare, Targets
- **Security:** UserAccess

<img width="1726" height="861" alt="Data model" src="https://github.com/user-attachments/assets/95580a37-d656-4e76-8d65-d3af6a00f6e1" />

### 3. Row-level security

Dynamic row-level security lets one report serve every partner:

- A **UserAccess** table links each sign-in email to a partner (EmployerID).
- An **Employer** role filters the data by whoever is signed in.
- An **Admin** role has no filter and sees all partners.

```dax
-- Employer role, filter on DimEmployer
VAR UserEmployers =
    SELECTCOLUMNS (
        FILTER ( UserAccess, UserAccess[UserEmail] = USERPRINCIPALNAME () ),
        "EmployerID", UserAccess[EmployerID]
    )
RETURN
    [EmployerID] IN UserEmployers
```

The same rule is applied to **DimMember**. **DimLocation** keeps the public clinics and only the partner's own onsite clinic. All three rules are in the [dax folder](dax/).

**Testing:** I published the report to Power BI Service and shared it through a Power BI app. Two test partner accounts were assigned to the Employer role and signed in separately. Summit Logistics saw only its own data (1.94x ROI), Front Range Beverage saw only its own (1.63x), and the admin account saw all five.

### 4. Data completeness check

A scheduled Power Automate flow checks the eligibility file before the report refreshes. On the 5th of every month, the day after the files arrive, the flow:

1. Reads the eligibility file from Google Drive.
2. Checks that all five partners have a row for the latest three months (15 checks).
3. If nothing is missing, refreshes the Power BI dataset.
4. If anything is missing, holds the refresh and emails the list of missing partner-months.

The flow replaces the scheduled refresh in Power BI Service, so the report only refreshes when the data is complete.
   
![Power Automate flow](docs/flow.png)

**Testing:** I ran the flow on the eligibility file with Desert Sun's August row missing. It found the gap, skipped the refresh and sent this alert:

![Alert email](docs/alert_email.png)

## Key findings (Q3 2026)

- **Partners saved more than they spent.** $368K in memberships produced an estimated $678K in savings, a 1.84x return. That is below the 2.0x target.
- **Most of the value came from avoided outside care.** About two thirds of savings came from clinic visits that replaced specialist, ER, urgent care and other outside visits.
- **Engagement is above target, but families lag.** 72.9% of covered members used care against a 70% target. Staff used it most; children were least likely to use care.
- **Results differ by partner.** Summit Logistics returned 1.94x, while Front Range Beverage returned 1.63x, the lowest of the five, partly because its telehealth visits dropped from 104 to 28.
- **Visits fell slightly from Q2,** mainly from fewer acute illness visits, which looks seasonal rather than a drop in engagement.

## Business recommendations

- Review Front Range Beverage's telehealth drop before its next review. Its telehealth visits fell from 104 to 28 while other partners held steady. Check for an access or awareness issue, such as a change in its staff communications.
- Encourage family use of care through partners' benefits communications, for example by promoting child check-ups and preventive visits. Children are the least engaged group.
- Remind members to use same-day clinic visits and 24/7 call and text access before going to urgent care or the ER. Avoided outside care is the main lever for reaching the 2.0x target.
- Monitor visit volumes in Q4. The Q3 dip looks seasonal; if it continues, investigate.

## Outcomes

- A single report serves all five partners, so changes are made in one place.
- Row-level security was tested with live logins: test partners saw only their own data and the admin saw all five.
- The completeness check caught the missing partner-month and held the refresh.
- Every KPI is documented with its calculation, source and assumptions.

## Dashboard preview

| Page | Answers | Main visuals |
|---|---|---|
| **Utilization** | Are our people using it? | Eligible staff, staff enrolled, engagement rate against a 70% target, which members used care, visits by quarter, visit reasons, how care was received |
| **Savings & ROI** | Is this saving us money? | Membership investment, estimated savings, ROI against a 2.0x target, cost per member against an insurance benchmark, where the savings came from, top prescriptions by savings |

<img width="876" height="435" alt="Utilization page" src="https://github.com/user-attachments/assets/909462b0-9f07-43a1-be51-3f7a8e63d264" />
 <img width="844" height="434" alt="image" src="https://github.com/user-attachments/assets/8041628b-fb8b-42bb-8672-d4665af4d769" />


<img width="874" height="438" alt="Savings and ROI page" src="https://github.com/user-attachments/assets/7128525a-350c-473c-8bed-faeab4f0d92f" />

## Limitations

- All data is synthetic, so the findings show how the report works, not real client results.
- Savings and ROI are estimates based on the benchmark costs and assumptions in the data dictionary.

## Files in this repository

```
data/     CSV files and generate_data.py, the script that created them
dax/      Core DAX measures and the three row-level security rules
docs/     Report preview (PDF), and screenshots
data_dictionary.md   Every KPI's calculation, source and assumptions
```

## About this project

Built independently as a self-directed project. I designed and built the data model, DAX measures, report, row-level security and Power Automate flow. I used Claude (AI) as a guide during the build and to write the data generation script.

---

Grace Kadiri · [LinkedIn](https://www.linkedin.com/in/grace-kadiri/)
