# NCICT 3.0  
**_NCI Dosimetry System for Computed Tomography_**

---

## Introduction

The **National Cancer Institute Dosimetry System for Computed Tomography (NCICT)** is a
**reference-grade radiation dose estimation system** developed by the National Cancer
Institute (NCI) for estimating organ absorbed doses and effective dose associated with
computed tomography (CT) examinations.

NCICT is based on pre-calculated organ dose conversion coefficients derived from
**Monte Carlo radiation transport simulations**, multiple **computational human phantom
models**, and a **reference CT scanner framework**. The system supports
**patient-specific dose calculations, population-based dose evaluation, and benchmarking**. The program is not intended for clinical decision support.

Organ dose calculations are performed through four sequential steps:
> 1. Patient characteristics  
> 2. Scanner parameters  
> 3. Scan coverage definition  
> 4. Organ and effective dose output  

A **Batch Calculation mode** is provided to support automated dose reconstruction for
large datasets.

---

## 1. Patient Characteristics

NCICT supports two approaches for defining patient characteristics, depending on the
availability of body size information.

### Age-based selection

When detailed body size information is unavailable, users may select one of the
**ICRP-defined reference age groups**:
- Newborn  
- 1, 5, 10, or 15 years  
- Adult (assumed ≥20 years)

Reference height and weight corresponding to the selected age group are assigned
automatically and are not user-editable.

If a patient’s age falls between reference groups, users may interpolate organ doses
or select the nearest reference age group.

<img width="277" height="249" alt="image" src="https://github.com/user-attachments/assets/f7be8374-cb80-443f-bf39-9772238a04a0" />

### Height- and weight-based selection

When patient height and weight are available, users may directly specify body size
within the pediatric or adult phantom libraries.

This approach maps the patient’s body size to the closest matching
body size–dependent phantom.

<img width="274" height="250" alt="image" src="https://github.com/user-attachments/assets/1b6c04f6-0f4e-451b-b152-c8ec73e17258" />

### Pregnant patients and fetal dose

Separate tabs are provided to support fetal and maternal organ dose calculations for
eight gestational ages. Maternal abdominal perimeter (cm) also can be used to select a phantom.

<img width="277" height="253" alt="image" src="https://github.com/user-attachments/assets/5f7c51d5-c946-4c16-8765-e9c16a5696da" />
<img width="279" height="253" alt="image" src="https://github.com/user-attachments/assets/824fece3-693b-46cc-aadf-5e3ac2676220" />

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
