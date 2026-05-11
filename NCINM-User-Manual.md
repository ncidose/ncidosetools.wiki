# NCINM 3
_**NCI Dosimetry System for Nuclear Medicine**_

Current documented release: **NCINM3.20260501**

[Screenshot placeholder: NCINM3 main window overview]

---

## Introduction

The **National Cancer Institute Dosimetry System for Nuclear Medicine (NCINM)**
is a reference internal dosimetry program developed by the National Cancer
Institute (NCI) for estimating organ absorbed doses and effective dose from
nuclear medicine procedures.

NCINM3 uses pre-calculated S values and predefined biokinetic data to calculate
organ doses for selected computational human phantoms. It supports
population-based dose evaluation, benchmarking, and research workflows. It is
not intended for patient-specific clinical decision support.

---

## Calculation Workflow

| Step | Description |
|---|---|
| 1 | Select the phantom library, sex, and age group |
| 2 | Select a radionuclide or radiopharmaceutical |
| 3 | Enter administered activity |
| 4 | Review or edit the source-region table |
| 5 | Review the target-organ dose output table |
| 6 | Optionally select source-region rows and click **Export S Values** |

---

## 1. Phantom Selection

NCINM3 supports two phantom libraries:

- **NCI phantoms**
- **ICRP phantoms**

Each library has its own tab. Select the desired phantom library first, then
choose the patient's sex and age group.

The age radio-button captions shown in the GUI are:

- 0
- 1
- 5
- 10
- 15
- 35

The 35-year selection corresponds to the adult phantom.

The phantom display updates automatically when the phantom library, sex, or age
selection is changed.

[Screenshot placeholder: NCI phantom tab with sex and age controls]

[Screenshot placeholder: ICRP phantom tab with sex and age controls]

---

## 2. Radionuclides And Radiopharmaceuticals

NCINM3 provides two calculation pathways.

### 2.1 Radionuclide Tab

Use the **Radionuclide** tab when source-region residence times or cumulated
activities are known and will be entered manually.

Select the radionuclide from the popup menu, then enter source-region residence
times or cumulated activities in the source-region table.

[Screenshot placeholder: Radionuclide tab and popup menu]

### 2.2 Radiopharmaceutical Tab

Use the **Radiopharmaceutical** tab when predefined biokinetic data should be
loaded automatically.

When a radiopharmaceutical is selected, NCINM3 identifies the matching
radionuclide from the leading radionuclide name in the radiopharmaceutical text
and automatically loads the corresponding source-region residence-time data.

[Screenshot placeholder: Radiopharmaceutical tab and popup menu]

---

## 3. Administered Activity

Administered activity can be entered in **MBq** or **mCi**. The two fields are
linked:

- Entering MBq and pressing Enter updates mCi using `1 mCi = 37 MBq`
- Entering mCi and pressing Enter updates MBq

The default activity is:

| Unit | Default |
|---|---:|
| MBq | 3700 |
| mCi | 100 |

[Screenshot placeholder: Administered activity inputs]

---

## 4. Source-Region Biokinetic Data

The source-region table has column headers:

| Column | Purpose |
|---|---|
| Source | Source organ or region |
| Resid Time h | Residence time in hours |
| Cum Act MBq-s | Cumulated activity in MBq-s |

For radionuclide-based calculations, users enter residence time or cumulated
activity manually. NCINM3 converts between them using:

```text
cumulated activity (MBq-s) = administered activity (MBq) x residence time (h) x 3600
```

For radiopharmaceutical-based calculations, source-region residence times are
loaded automatically after the radiopharmaceutical is selected.

Rows with non-zero residence time are shaded automatically. If the residence
time is changed back to zero, the row returns to the default background.

For S-value export, select one or more source-region rows in this table. There
is no separate S-value export column.

[Screenshot placeholder: Source-region table with shaded non-zero rows]

---

## 5. Target-Organ Dose Output

The target-region output table has column headers:

| Column | Purpose |
|---|---|
| Target | Target organ or tissue |
| Mass g | Target-organ mass in grams |
| Dose mGy | Absorbed dose in mGy |
| Dose/Act mGy/MBq | Absorbed dose per administered activity |

NCINM3 calculates dose from S values, administered activity, and source-region
residence time. Effective dose is reported in the final row.

[Screenshot placeholder: Target-organ dose output table]

---

## 6. Export S Values

To export S values:

1. Select one or more source-region rows in the source-region table.
2. Click **Export S Values**.
3. Save the generated CSV file.

The exported file contains S values in `mGy/MBq-s` for the selected source
regions and the currently selected phantom. The CSV columns are `Source Region`,
`Target Region`, and `S Value (mGy/MBq-s)`.

---

## 7. Clear Tables

Click **Clear Tables** to reset administered activity to the default values,
clear source-region residence times and cumulated activities, clear dose output,
and refresh the phantom display.
