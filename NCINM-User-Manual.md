# NCINM 2.0  
**_NCI Dosimetry System for Nuclear Medicine_**

![NCINM overview](https://github.com/user-attachments/assets/8f3baacb-6cca-4472-aaa4-6c74824dfdcc)

---

## Introduction

The **National Cancer Institute Dosimetry System for Nuclear Medicine (NCINM)** is a
**reference-grade internal dosimetry system** developed by the National Cancer Institute
(NCI) for estimating organ absorbed doses and effective dose associated with nuclear
medicine procedures.

NCINM is based on an extensive library of **S values** (absorbed dose per unit
administered activity), pre-calculated using **Monte Carlo radiation transport
simulations** for up to **70 source regions** and **60 target regions** across multiple
**computational human phantom models**. The system supports
**population-based dose evaluation, benchmarking, and regulatory-facing analyses**.

Organ dose calculations are performed using the following inputs:
- Patient characteristics  
- Radionuclide or radiopharmaceutical  
- Administered activity  
- Biokinetic data  

> **Intended use**  
> NCINM is intended for reference internal dose estimation and comparative analyses.  
> It is **not intended** for patient-specific clinical decision making or real-time
> individualized dosimetry.

---

## Calculation Workflow (Overview)

| Step | Description |
|---|---|
| 1 | Select phantom library and reference age |
| 2 | Select radionuclide or radiopharmaceutical |
| 3 | Enter administered activity |
| 4 | Define biokinetic data (if required) |
| 5 | Review organ dose output |

---

## 1. Patient Characteristics

Users first select the phantom library used for dose calculations.

In **NCINM 2.0**, two phantom libraries are available:
- **UF/NCI reference-size phantoms**
- **ICRP reference voxel phantoms**

For both libraries, the following **reference age groups** are available:
- Newborn  
- 1, 5, 10, or 15 years  
- Adult (assumed ≥20 years)

If a patient’s age falls between reference groups, users may interpolate organ doses
or select the nearest reference age group.

<details>
<summary><em>View phantom library and age selection</em></summary>

![UF/NCI phantom selection](https://user-images.githubusercontent.com/22055904/232151547-a50fdc49-c572-4b78-8726-11cac8ee4804.png)
![ICRP phantom selection](https://user-images.githubusercontent.com/22055904/232151493-3681a4f5-833d-436c-8d03-e1c00f8c8bd0.png)

</details>

---

## 2. Radionuclides and Radiopharmaceuticals

Two calculation pathways are supported.

### Radionuclide-based calculation

When biokinetic data are available, users may select the radionuclide under the
**Radionuclide** tab. Approximately **300 radionuclides** commonly used in nuclear
medicine procedures are included.

<details>
<summary><em>View radionuclide selection</em></summary>

![Radionuclide selection](https://user-images.githubusercontent.com/22055904/232152579-8e9931d9-315a-4b9b-880b-311ccd9ebf05.png)

</details>

### Radiopharmaceutical-based calculation

When biokinetic data are unavailable, users may select a compound under the
**Radiopharmaceutical** tab, which applies predefined biokinetic models.

<details>
<summary><em>View radiopharmaceutical selection</em></summary>

![Radiopharmaceutical selection](https://user-images.githubusercontent.com/22055904/232152626-2fb10460-bc75-4fd6-9a27-6f7c5265a4c9.png)

</details>

---

## 3. Administered Activity

Users enter the administered activity in **MBq or mCi**
(default value: **3700 MBq**). Values entered in either unit are automatically
converted to the other.

- For **Radiopharmaceutical-based** calculations, organ doses are computed
  immediately after activity entry.  
- For **Radionuclide-based** calculations, biokinetic data must also be provided.

<details>
<summary><em>View administered activity input</em></summary>

![Administered activity input](https://user-images.githubusercontent.com/22055904/232154658-6bb2bda9-b294-4ced-996e-c890bbdbf490.png)

</details>

---

## 4. Biokinetic Data

For radionuclide-based calculations, users enter biokinetic data for the source
regions.

- Entering **residence time (h)** automatically computes
  **cumulated activity (MBq·s)**  
- Entering cumulated activity computes residence time  
- Radiopharmaceutical-based calculations populate residence times automatically  

Users may export S values for independent dose calculations using
**Export S Values**, which generates a CSV file.

<details>
<summary><em>View biokinetic data entry</em></summary>

![Biokinetic data entry](https://user-images.githubusercontent.com/22055904/232153721-46d4602f-3b16-42d4-895e-e1eeced6ebea.png)

</details>

---

## 5. Dose Output

The **OUTPUT PANEL** reports:
- Target regions  
- Organ mass (g)  
- Absorbed dose  
- Absorbed dose per administered activity (mGy/MBq)  

Absorbed doses are automatically copied to the clipboard and may be copied in bulk
for external use.

<details>
<summary><em>View dose output panel</em></summary>

![Dose output panel](https://user-images.githubusercontent.com/22055904/232156206-bd14c0d4-d756-4db8-aac8-2739e9e75b9e.png)

</details>

---

## Initialize Parameters

Selecting **Initialize Parameters** resets the administered activity, residence
times, and organ doses to zero.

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
