# Healthcare Data Analysis and Insights

## Project overview

This project uses customer profiles, medical examinations, and hospitalization data to explore health characteristics, medical history, and healthcare charges. The three source sheets are combined by Customer ID into the `Healthcare` sheet. Analysis sheets contain PivotTable summaries and charts, and a `Dashboard` sheet presents the workbook overview.

## Workbook structure

### Source and consolidated data

- **Customer Names**: Customer ID, Title, First Name, and Last Name.
- **Medical Examinations**: BMI, HbA1C, Heart Issues, Any Transplants, Cancer history, NumberOfMajorSurgeries, smoker, Weight Status, and Diabetes Status.
- **Hospitalisation Details**: Customer ID, children, charges, Hospital tier, City tier, State ID, Date of Birth, and Age.
- **Healthcare**: 2,335 consolidated customer records and the 17 requested analysis fields.

### Analysis sheets

- **Age&Healthcarecharges**: Average BMI and HbA1C by age band, plus average healthcare charges by age band.
- **AgeBmiHba1c**: Sum of BMI and HbA1C by age band. For trend comparisons, average values or patient-level correlation are more interpretable than sums because the age bands contain different numbers of customers.
- **CancerHistory**: Cancer-history field count by smoking status. The current summary counts records in each smoking group, but does not split the counts into Cancer History = Yes and No. Use a cross-tab of Smoking Status and Cancer History to answer the distribution question.
- **Transplants**: Total major surgeries and average HbA1C by transplant history.
- **ChargeamongWtnDiabetes**: Average charges by Weight Status and Diabetes Status.
- **ChargesofHsptltrStates**: Average charges by Hospital tier within State ID.
- **Dashboard**: Workbook dashboard with chart visuals and Weight Status and Diabetes Status slicers.

## Data definitions

- **Weight Status**: BMI below 18.5 = Underweight; 18.5–24.9 = Normal Weight; 25.0–29.9 = Overweight; 30.0 or above = Obesity.
- **Diabetes Status**: HbA1C below 5.7 = Normal; 5.7–6.4 = Prediabetes; 6.5 or above = Diabetes.
- **Age**: Calculated from Date of Birth using 8 June 2023 as the collection date in the project brief.
- **Charges**: US dollars.
- **State ID**: Coded state identifiers rather than state names.

## Cleaning and transformation notes

The project brief asks for `?` counts in Medical Examinations and Hospitalisation Details, missing-value handling, name splitting, surgery-count conversion, consistent Heart Issues and smoker labels, derived health categories, Date of Birth and Age, and currency formatting.

In the supplied workbook, no literal `?` markers were found in either medical or hospitalization data. The source Hospitalisation Details sheet already has Date of Birth and Age instead of separate year, month, and date columns. Therefore, the month/year fill rules cannot be checked from this copy of the workbook.

Heart Issues contains both `yes` and `No`; standardize capitalization to `Yes` and `No` before grouping. Smoker values are `Yes` and `No`. The derived category fields are populated, with labels `Normal weight` and `Pre Diabetes` in this workbook.

## Data quality items to review

- Hospitalisation Details has 2,343 rows, including six rows whose Customer ID is `Missing ID` and two additional IDs (`id2444` and `id3444`) that are not present in the 2,335-row Healthcare table. Resolve these records or document why they are excluded before relying on joined summaries.
- Two hospitalization records have State ID `Unknown`.
- The Healthcare table has 2,335 populated rows across the 17 analysis columns.
- The CancerHistory summary currently reports the count of records by smoking status (1,847 non-smokers and 488 smokers), not the count of cancer-history Yes/No within each smoking group. Rebuild this PivotTable as a smoker-by-cancer-history cross-tab before interpreting cancer distribution.
- The age-band averages show descriptive patterns. They do not calculate a formal correlation coefficient. For Pearson correlation, calculate `CORREL(Age, BMI)`, `CORREL(Age, HBA1C)`, and `CORREL(Age, Charges)` from the customer-level rows.
- The two slicers are present, but their workbook connections reference PivotTable3. In Excel, use **Slicer → Report Connections** to confirm or extend connections to every PivotTable that should respond.

## Using and refreshing the workbook

1. Open the workbook in Excel and inspect the `Healthcare` table before using analysis outputs.
2. Correct or resolve the data quality items above.
3. Rebuild the CancerHistory cross-tab with Smoking Status and Cancer History, using a record count.
4. For each chart or PivotTable, verify the aggregation matches the question: average charges for charge comparisons; sum of surgeries and average HbA1C for transplant comparisons; averages or correlation for age relationships.
5. If source data changes, update the source tables and Healthcare table, then select **Data → Refresh All**. Confirm PivotTable ranges, charts, and slicer report connections include the updated records.

Group averages are descriptive. They can be affected by sample size and other patient differences and do not establish causation.

## Source and reference date

Source: user-provided `healthcare (1).xlsx` workbook and the accompanying project brief. Age calculations use 8 June 2023 as the reference date.
