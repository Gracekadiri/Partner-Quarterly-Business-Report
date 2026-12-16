# Partner Quarterly Business Report (QBR)

One Power BI report that shows five partner businesses their utilization, estimated savings and ROI, with each partner seeing only its own data.

> All data is synthetic. Partner names, members and figures are fictional.

![Partner QBR](docs/cover.png)

**[Watch the 1-minute demo](LINK-TO-LINKEDIN-POST)**: an admin login sees all five partners; two test partner logins each see only their own.

## Problem statement

A direct primary care organization charges partner businesses a monthly membership fee for each covered member. Every quarter it reports back to each partner, and each partner wants to know two things:

1. **Are our people using it?**
2. **Is this saving us money?**

Building a separate report for every partner is slow to maintain. Sharing one report as it is would let any partner open the Partner filter and see the others' data. And if a partner's monthly payroll file arrives incomplete, the report would quietly show wrong numbers.

## Objectives

- Answer both partner questions in a two-page report.
- Serve all five partners from one report, with each partner seeing only its own data.
- Define every KPI clearly so partners and the organization read the numbers the same way.
- Stop the report from refreshing on incomplete eligibility data.

## Data source

Synthetic data generated with Python ([generate_data.py](data/generate_data.py)): 16 CSV files covering January 2025 to September 2026 for five partners. The files are stored in Google Drive, and the Power BI semantic model refreshes from there.

The eligibility file has one missing partner-month on purpose (Desert Sun Distribution, August 2026) to test the data completeness check.

## Tools and technologies

Power BI Desktop, Power BI Service, DAX, Power Automate, Google Drive, Python (synthetic data generation)

## Approach

### 1. Metric definitions first

Before building any visuals, I wrote a [data dictionary](docs/Data%20Dictionary.pdf) covering every KPI's calculation, source and assumptions. Counts such as enrolled members are taken at quarter end, so every figure on the page adds up.

| KPI | Definition |
|---|---|
| Estimated savings | Avoided outside care costs + lower prescription prices + included lab tests |
| Avoided outside care costs | Each clinic visit valued at the typical cost of the care the member would otherwise have used |
| Return on investment | Estimated savings ÷ membership investment |
| Engagement rate | Members with at least one visit in the quarter ÷ covered members at quarter end |

### 2. Data model

Star schema built from the CSV files:

- **Facts:** FactVisits, FactPrescriptions, FactLabs, FactMemberMonths, FactEligibility
- **Dimensions:** DimDate, DimEmployer (partners), DimLocation, DimMember, DimProvider, DimVisitReason, DimMedication, DimLabTest
- **Reference:** BenchmarkAvoidedCare, Targets
- **Security:** UserAccess

<img width="1726" height="861" alt="Data model" src="https://github.com/user-attachments/assets/95580a37-d656-4e76-8d65-d3af6a00f6e1" />

### 3. Row-level security

Dynamic row-level security lets one report serve every partner:

- A **UserAccess** table links each sign-in to a partner (EmployerID).
- One **Employer** role filters the data by whoever is signed in.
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

**Testing:** the report was published to Power BI Service and shared through a Power BI app. Two test partner accounts were assigned to the Employer role and signed in separately. Each saw only its own partner's data, while the admin account saw all five.

### 4. Data completeness check

A scheduled Power Automate flow runs on the 5th of each month, the day after partners' payroll files arrive. It replaces the scheduled refresh in Power BI Service.

1. It reads the eligibility file from Google Drive.
2. It checks that every partner has a row for each of the latest three months.
3. If nothing is missing, it refreshes the Power BI dataset.
4. If anything is missing, it holds the refresh and emails the list of missing partner-months.

![Power Automate flow](docs/flow.png)

![Alert email](docs/alert_email.png)

**Testing:** the flow was run on the eligibility file with Desert Sun's August row missing. It found the gap, skipped the refresh and sent the alert.

## Dashboard preview

| Page | Answers | Main visuals |
|---|---|---|
| **Utilization** | Are our people using it? | Eligible staff, staff enrolled, engagement rate against a 70% target, which members used care, visits by quarter, visit reasons, how care was received |
| **Savings & ROI** | Is this saving us money? | Membership investment, estimated savings, return on investment, cost per member against an insurance benchmark, where the savings came from, top prescriptions by savings |

<img width="876" height="435" alt="utilization" src="https://github.com/user-attachments/assets/909462b0-9f07-43a1-be51-3f7a8e63d264" />

<img width="874" height="438" alt="savings_roi" src="https://github.com/user-attachments/assets/7128525a-350c-473c-8bed-faeab4f0d92f" />

## Key findings (Q3 2026)

- **Partners saved more than they spent.** Across all five partners, $368K in memberships produced an estimated $678K in savings, a 1.84x return. That is below the 2.0x target, so the value story holds but has room to grow.
- **Most of the value came from avoided outside care.** About two thirds of savings came from clinic visits that replaced specialist, ER, urgent care and other outside visits.
- **Engagement is above target, but families lag.** 72.9% of covered members used care against a 70% target. Staff used it most; children were least likely to use care.
- **Results differ by partner.** Summit Logistics returned 1.94x, while Front Range Beverage returned 1.63x, the lowest of the five, partly because its telehealth visits dropped sharply.
- **Visits fell slightly from Q2,** mainly from fewer acute illness visits, which is consistent with a seasonal pattern rather than a drop in engagement.

## Business recommendations

- **Review Front Range Beverage's telehealth drop before its next review.** Its telehealth visits fell from 104 to 28 while other partners held steady. Check for an access or awareness issue (for example, a change in its staff communications) and set a target to bring its return back toward the 1.8x average.
- **Encourage family use of care.** Children are the least engaged group. Promoting child check-ups and preventive visits through partners' benefits communications could lift engagement and add avoided outside care costs.
- **Push members to the clinic before urgent care or the ER.** Avoided outside care drives most of the savings, so reminding members about same-day visits and 24/7 call and text access is the most direct route toward the 2.0x target.
- **Watch the visit dip next quarter instead of reacting now.** The Q3 decline came mainly from fewer acute illness visits, which looks seasonal. If visits stay down in Q4, investigate.

## Outcomes

- **One report instead of five.** A single report serves all five partners, so a change is made once rather than in five copies.
- **Access verified with live logins.** Each test partner login saw only its own data; the admin login saw all five.
- **Incomplete data stopped before it reached partners.** The completeness check caught the missing partner-month, held the refresh and sent an alert.
- **Every KPI documented** in the data dictionary, with its calculation, source and assumptions.

## Files in this repository

```
data/     Synthetic CSV files and generate_data.py, the script that created them
dax/      Core DAX measures and the three row-level security rules
docs/     Data dictionary (PDF), report preview (PDF), the .pbix file and screenshots
```

---

Built by Grace Kadiri · [LinkedIn](LINK-TO-YOUR-PROFILE)
