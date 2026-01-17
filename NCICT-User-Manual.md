# NCICT 3.0  
**_NCI Dosimetry System for Computed Tomography_**

![NCICT overview](https://github.com/user-attachments/assets/cc703512-17b8-49f8-92a2-9caa71083e3c)

---

## Introduction

The **National Cancer Institute Dosimetry System for Computed Tomography (NCICT)** is a
**reference-grade radiation dose estimation system** developed by the National Cancer
Institute (NCI) for estimating organ absorbed doses and effective dose associated with
computed tomography (CT) examinations.

NCICT is based on pre-calculated organ dose conversion coefficients derived from
**Monte Carlo radiation transport simulations**, multiple **computational human phantom
models**, and a **reference CT scanner framework**. The system supports
**population-based dose evaluation, benchmarking, and regulatory-facing analyses**,
rather than patient-specific clinical decision support.

Organ dose calculations are performed through four sequential steps:
1. Patient characteristics  
2. Scanner parameters  
3. Scan coverage definition  
4. Organ and effective dose output  

A **Batch Calculation mode** is provided to support automated dose reconstruction for
large datasets.

> **Intended use**  
> NCICT is intended for reference dose estimation and comparative analyses.  
> It is **not intended** for real-time clinical dose calculation, site-specific
> customization, or individualized clinical decision making.

---

## Calculation Workflow (Overview)

| Step | Description |
|---|---|
| 1 | Define patient age or body size |
| 2 | Specify scanner output (CTDI<sub>vol</sub> or reconstruction parameters) |
| 3 | Define scan coverage |
| 4 | Review organ and effective dose output |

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

<details>
<summary><em>View age-based selection example</em></summary>

![Age-based selection](https://user-images.githubusercontent.com/22055904/231934917-c8e44ac5-617c-40ea-ae5d-dd0494b1037f.png)

</details>

### Height- and weight-based selection

When patient height and weight are available, users may directly specify body size
within the pediatric or adult phantom libraries.

This approach maps the patient’s body size to the closest matching
body size–dependent phantom.

<details>
<summary><em>View height–weight selection example</em></summary>

![Height–weight selection](https://user-images.githubusercontent.com/22055904/231935316-6a20afdb-0ac0-4b6a-b2ee-9607368eed13.png)

</details>

### Pregnant patients and fetal dose

Separate tabs are provided to support fetal and maternal organ dose calculations for
eight gestational ages.

<details>
<summary><em>View pregnancy tabs</em></summary>

![Fetus tab](https://user-images.githubusercontent.com/22055904/231935412-01429f86-601c-4557-a668-a25ba65692c7.png)
![Mother tab](https://user-images.githubusercontent.com/22055904/231935843-4466fb65-17d8-4274-8777-1cc31a716478.png)

</details>

---

## 2. Scanner Parameters

Two scanner parameter scenarios are supported.

### CTDI<sub>vol</sub> available

Users enter CTDI<sub>vol</sub>, CTDI phantom type, and tube potential (kVp).

<details>
<summary><em>View CTDI<sub>vol</sub> input example</em></summary>

![CTDIvol known](https://user-images.githubusercontent.com/22055904/231936362-233abaab-d3ee-41d7-9e09-fa9342ffb2ae.png)

</details>

### CTDI<sub>vol</sub> unavailable (reconstruction)

When CTDI<sub>vol</sub> is not available, it may be reconstructed using scanner model,
tube potential (kVp), mAs, pitch, and collimation.

<details>
<summary><em>View CTDI<sub>vol</sub> reconstruction example</em></summary>

![CTDIvol reconstruction](https://user-images.githubusercontent.com/22055904/231936637-383d9c83-d599-4c38-93d5-446f96136165.png)

</details>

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

---

## Non-Commercial Research Use

NCI dose tools are available **at no cost** for non-commercial research use
under an approved **Software Transfer Agreement (STA)**.

**To request access:**
1. Complete the [STA form](https://dceg.cancer.gov/tools/radiation-dosimetry-tools/ncidose-software-transfer-agreement.pdf)  
2. Obtain required signatures  
3. Submit the completed form to:

**Dr. Choonsik Lee**  
choonsik.lee@nih.gov  
Scientific Director and Lead Architect

---

## Commercial Use

Commercial use of NCI dose tools requires a licensing agreement through the
**NCI Technology Transfer Center**.

Vendors may request:
- Evaluation access  
- Commercial runtime licensing  
- API integration licensing  

**To initiate the process, contact:**

**Dr. Kevin Chang**  
kevin.chang@nih.gov  
Licensing and Technology Transfer Officer  
NCI Technology Transfer Center
