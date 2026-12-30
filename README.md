# Healthcare Analytics Dashboard — Power BI

A six-page Power BI report over a hospital's operational data: patients, visits, departments, billing, pharmacy and staff. Every page is filtered by a **Year** and **Month** slicer, and the pharmacy page adds a **disease_category** slicer, so the same report works as both a year-in-review and a single-month operating view.

The report is built around the questions a hospital operator actually asks: where the money comes from and where it leaks, which departments carry the load, what is being prescribed for what, and who is on shift.

![Hospital Overview](docs/screenshots/01-hospital-overview.png)

## The questions it answers

- **How big is the operation?** 29K patients, 45K visits and $1.684bn billed income across the selected period, with the yearly and monthly trend behind those totals.
- **Do we have beds?** 145 available against 270 occupied, shown next to the totals so capacity is read in the same glance as demand.
- **Which departments drive volume and revenue?** Visits, average length of stay and billed revenue per department, ranked side by side.
- **Who is paying?** Insurance against patient payable, the revenue source (room, procedure, test, drug) and the payment method split.
- **What are we treating and prescribing?** Disease categories by patient volume, the most prescribed drugs, and the medication mix inside each diagnosis group.
- **Is the workforce shaped right?** Staff by department, by shift, by role and by experience level.

## The six pages

### 1. Hospital Overview
The one-page answer to "how are we doing". Three KPI cards (Total Patients 29K, Total Visits 45K, Total Income $1.684bn), bed availability 145 available vs 270 occupied, and patients by gender (male 15.92K, female 13.48K). The body of the page carries Visits by Department (Surgery, Emergency, Pediatrics, Internal Medicine, Orthopedics), a 2020–2025 visits trend and a monthly income trend in the $130M–$150M band.

### 2. Patient Activity
Who the patients are and what they come in with. Average days in hospital **5.16** and insurance coverage **61.23%** as the two headline cards; patients by age group (Senior down to Young Adult), the major patient cities, and a disease-category distribution where infectious cases lead, followed by surgical, then respiratory, cardiac and pediatric, with neurological, orthopaedic, trauma, renal, haematological and endocrine groups behind them.

![Patient Activity](docs/screenshots/02-patient-activity.png)

### 3. Department Activity
Where the load sits. Average days in hospital by department (ICU far above the rest, at roughly double every other department), billed revenue by department (Surgery $377M, Emergency $330M, Pediatrics $316M, Internal Medicine $290M, Orthopedics $223M, ICU $149M) and staff distribution by department (Radiology 56 down to Pediatrics 33).

![Department Activity](docs/screenshots/03-department-activity.png)

### 4. Payment Analysis
The money page. Total income, insurance covered (976.88M) and patient payable (707.37M) as cards, a revenue source breakdown that is dominated by room charges with procedure, test and drug well behind, the bill coverage split, revenue by payment method (insurance, cash, card, upi) and a treemap of revenue by department that repeats the department ranking from page 3 in share-of-total form.

![Payment Analysis](docs/screenshots/04-payment-analysis.png)

### 5. Pharmacy Analytics
Prescribing behaviour. Top prescribed drugs by prescription count (Nostrum leading, then Officis, Sint, Minus, Maxime and the rest of the list), a radar profile of the eight medication categories (analgesic, antacid, antibiotic, antidiabetic, antihypertensive, antipyretic, steroid, vitamin), and a 100% stacked bar showing the medication mix inside each disease category. The disease_category slicer lets this page be read one diagnosis at a time.

![Pharmacy Analytics](docs/screenshots/05-pharmacy-analytics.png)

### 6. Staff Overview
The workforce page. Total staff 500, total doctors 98, total nurses 109; staff allocation by department (Radiology highest, Pediatrics lowest), staff distribution by shift, composition by role (Admin 94, Nurse 109, Pharmacist 101, Doctor 98, Technician 98) and an experience distribution by role across Senior, Expert, Mid and Junior.

![Staff Overview](docs/screenshots/06-staff-overview.png)

## How the KPIs are defined

| KPI | What it measures | Value as displayed |
| --- | --- | --- |
| Total Patients | Patients with at least one visit in the selected period | 29K |
| Total Visits | Visit records in the selected period | 45K |
| Total Income | Billed amount for the selected period | $1.684bn |
| Bed Availability | Beds by current status | 145 available / 270 occupied |
| Avg Days in Hospital | Average length of stay per visit | 5.16 |
| Insurance Coverage % | Share of the bill covered by insurance | 61.23% |
| Insurance Covered / Patient Payable | The split of billed revenue between payer and patient | 976.88M / 707.37M |

The DAX for these lives in a dedicated measures table in the `.pbix`, kept separate from the data tables so the model stays readable.

## Data

The source is the public **[Hospital HMIS Dataset for Healthcare Analytics](https://www.kaggle.com/datasets/shalakagangurde/hospital-hmis-dataset-for-healthcare-analytics)** on Kaggle, published by Shalaka Gangurde under the MIT licence: a relational hospital management dataset covering patients, admissions, billing, pharmacy, staff and beds across 2020–2025. The author describes it as synthetic data built for analytics, dashboards and operational insight.

Values in this report are exactly as provided by that dataset; nothing was generated for the dashboard.

## Data model

A fact table, **Hospital Visits**, holds one row per visit. It is joined to dimension tables for **patient**, **department**, **employee**, **bed**, **disease**, **drug**, **prescription**, **billing** and **billing_details**, with **staff_assignment** linking staff to departments. Year and Month come from the visit and billing dates, which is why a single slicer pair filters every page.

Keeping the visits in one fact table is what makes the pages comparable: the same filter changes the money, the length of stay and the patient counts together, so a department that looks expensive on page 3 can be checked against its length of stay and its staff count without leaving the report.

## Why these visuals

- **Cards** for the three or four numbers an operator checks first, so the page opens with an answer instead of a chart.
- **Horizontal bars** for anything ranked by department: the labels stay readable and the ranking is unambiguous.
- **Line charts** for the two trends, because the shape over time is the message, not the individual months.
- **Donuts** only where the split is genuinely two- or four-part (gender, bed status, payment method) and the proportion is the point.
- **Radar** for the medication category profile, since eight categories compared on one measure read faster as a shape than as eight bars.
- **100% stacked bar** for medication mix by diagnosis, where the question is composition inside each group rather than absolute volume.
- **Treemap** for revenue share by department, which shows how much of the total the top two departments really take.

## Limitations

- The data is a public, synthetic HMIS dataset published for analytics practice, so the report shows what the analysis says about that data rather than a real hospital's performance. Every number is the dataset's own.
- Two custom visual packages (WordCloud and Sunburst) are bundled inside the `.pbix` that no page uses. They can be removed to keep the file lean.
- No drill-through to patient level, no row-level security, and no refresh schedule. The PDF and the screenshots are static exports rather than a published report.

## What I would do next

1. Consolidate the KPIs into one documented measure set, with a single definition per metric validated against the source tables.
2. Break staffing down by shift and compare it against visits by time of day.
3. Turn bed occupancy into a percentage card and add bed status by department.
4. Add drill-through from a department to its patients and visits, so a spike can be explained inside the report.
5. Add a proper date table, mark it as a date table, and build month-over-month and year-over-year measures on top of it.
6. Publish to the Power BI Service with scheduled refresh and department-level row-level security.

## Repository contents

```
Healthcare-Analytics-Dashboard.pbix   the report (open with Power BI Desktop, free)
docs/Healthcare-Analytics-Dashboard.pdf   static export of all six pages
docs/screenshots/                     one PNG per page
README.md
```

The `.pbix` needs Power BI Desktop to open and interact with. The PDF and the screenshots show the report as it looks with no slicer selection applied.

---

Rofaida Ashraf · [github.com/rofaidaashraf5-blip](https://github.com/rofaidaashraf5-blip)
