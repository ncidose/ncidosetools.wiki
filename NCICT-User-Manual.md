# NCICT4.20260415
**NCI Dosimetry System for Computed Tomography**

---

## Introduction

The **National Cancer Institute Dosimetry System for Computed Tomography (NCICT)** is a **reference-grade radiation dose estimation system** developed by the National Cancer Institute (NCI) for estimating organ absorbed doses and effective dose associated with
computed tomography (CT) examinations.

NCICT is based on pre-calculated organ dose conversion coefficients derived from **Monte Carlo radiation transport simulations**, multiple **computational human phantom models**, and a **reference CT scanner framework**. The system supports **patient-specific dose calculations, population-based dose evaluation, and benchmarking**. The program is not intended for clinical decision support.

Organ dose calculations are performed through four sequential steps:
> 1. Patient characteristics definition
> 2. Scan parameters
> 3. Scan coverage definition
> 4. Organ and effective dose output

A **Batch Calculation mode** is provided to support automated dose reconstruction for
large datasets.

---

## 1. Patient Characteristics

NCICT supports three phantom libraries to accurately matching patient's anatomy and body dimensions.
> 1. ICRP reference pediatric and adult phantoms (n=12)
> 2. Body size-dependent pediatric and adult phantoms (n=360)
> 3. Pregnant women and fetal phantoms at 8,10,15,20,25,30,35 and 38-week fetal ages

### 1.1 Age-based selection: ICRP reference phantoms

When detailed body size information is unavailable, users may select one of the **ICRP-defined reference age groups and sex**:
- Newborn male or female
- 1, 5, 10, or 15 years male or female
- Adult male or female (assumed ≥20 years)

When age and sex of the ICRP phantoms are selected, reference height and weight corresponding to a given phantom are assigned automatically.

If a patient’s age falls between reference groups, users may interpolate organ doses or select the nearest reference age group.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/85223077-bce2-46e7-92c0-f53231b252e7" />

### 1.2 Height- and weight-based selection: size-dependent phantom library

When patient height and weight are available, users may directly specify body size within the pediatric or adult phantom libraries. This approach maps the patient’s body size to the closest matching body size–dependent phantom. Phantom's height and weight can be adjusted using the + and - buttons next to the height and weight fields.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/504fd5d2-bc12-4faa-8333-f45884098ed8" />

As an alternative and more intuitive way, users can click "Phantom Height Weight Map" button to display the interactive phantom size map. The blue cells representing height and weight can be selected which will be reflected on the main panel.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/8924a3a4-a45f-463e-b3a1-e98008e2fcd7" />


### 1.3. Fetus models

When fetal organ doses are of interest, users can select "Fetus" tab and fetal age ranging from 8 to 38 weeks. Since fetal age may not be proportional to the maternal diameter in pregnant patients, the maximum maternal abdominal diameter (cm) is also displayed next to the fetal age for users to select better matching pregnant women phantoms when diameter is available.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/88de4ea8-84b2-4d8d-b101-69a07fd38b74" />

### 1.4. Pregnant women phantoms

Separate tabs are provided to support fetal and maternal organ dose calculations for
eight gestational ages. Maternal abdominal perimeter (cm) also can be used to select a phantom.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/95ee9510-11fc-4d7a-9fe0-5c86580fa66b" />

---

## 2. Scanner Parameters

Two scanner parameter scenarios are supported.

### CTDI<sub>vol</sub> available

Users enter CTDI<sub>vol</sub>, CTDI phantom type, and tube potential (kVp).

<img width="277" height="320" alt="image" src="https://github.com/user-attachments/assets/b1ba19aa-91ec-4f2e-a4c1-4fa4b0ed5776" />

### CTDI<sub>vol</sub> unavailable

When CTDI<sub>vol</sub> is not available, it may be reconstructed using scanner model,
tube potential (kVp), mAs, pitch, and collimation.

<img width="277" height="324" alt="image" src="https://github.com/user-attachments/assets/dac620ee-7c74-4d44-9d08-4ea533e87a37" />

### Tube current modulation (TCM)

A vendor-neutral, generic tube current modulation (TCM) model may be applied.
Average CTDI<sub>vol</sub> is computed automatically.

<details>
<summary><em>View TCM settings</em></summary>

![TCM settings](https://user-images.githubusercontent.com/22055904/231936672-0cb38bbb-d3bd-4e75-ba94-a942a01d5d2d.png)

</details>

---

## 3. Scan Range Definition

Scan coverage may be defined interactively, numerically, or by selecting predefined
NIH clinical protocols (e.g., head, chest, abdomen).

<details>
<summary><em>View scan range definition</em></summary>

![Scan range definition](https://user-images.githubusercontent.com/22055904/231937560-bfdf708d-ae8b-4d03-bf6b-d808b5766592.png)

</details>

---

## 4. Dose Output

NCICT reports organ absorbed doses (mGy) and effective dose (mSv).
Results are appropriate for **comparative and population-level analyses**, rather
than individual risk estimation.

<details>
<summary><em>View dose output table</em></summary>

![Dose output table](https://user-images.githubusercontent.com/22055904/232103298-26b49011-1a4c-488d-bcd8-801c7b0026f6.png)

</details>

---

## Batch Calculation Mode

Batch mode supports automated dose calculation using CSV-formatted input files when
CTDI<sub>vol</sub> is available.
