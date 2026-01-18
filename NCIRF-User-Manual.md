# NCIRF 3.0
_**NCI Dosimetry System for Radiography and Fluoroscopy**_

![NCIRF overview](https://github.com/user-attachments/assets/c8ab733c-8a23-4258-9207-e3049a6a922e)

---

## Introduction

The **National Cancer Institute Dosimetry System for Radiography and Fluoroscopy (NCIRF)**
is a **reference-grade radiation dose estimation system** developed by the National
Cancer Institute (NCI) for estimating organ absorbed doses and effective dose associated
with diagnostic radiography, fluoroscopy, and fluoroscopically guided interventional
procedures.

NCIRF integrates **computational human phantoms** with a streamlined **GEANT4 Monte
Carlo radiation transport engine**. Unlike NCICT and NCINM, which rely on pre-calculated
dose conversion coefficients, NCIRF performs **direct Monte Carlo radiation transport
simulations** based on user-specified imaging and geometric parameters.

NCIRF supports **population-based dose evaluation, benchmarking, and regulatory-facing
analyses**, rather than real-time or patient-specific clinical dose estimation.

> **Intended use**  
> NCIRF is intended for reference dose reconstruction and comparative analyses.  
> It is **not intended** for real-time clinical decision support or site-specific
> clinical optimization.

---

## Calculation Workflow (Overview)

| Step | Description |
|---|---|
| 1 | Select phantom library and patient characteristics |
| 2 | Define x-ray beam spectrum and output |
| 3 | Specify beam geometry and isocenter |
| 4 | Run Monte Carlo simulations |
| 5 | Review organ and effective dose output |

---

## 1. Patient Characteristics

Two libraries of computational human phantoms are available in **NCIRF 3.0**:
- **Reference size** phantoms  
- **Size-specific** phantoms  

### Reference size phantoms

Reference size phantoms are categorized by body posture:
- Arms **Raised**
- Arms **Lowered**
- Arms **Rotated**

Users select patient **age** and **gender** from ICRP-defined reference groups.
Reference height and weight are displayed automatically and are not editable.

For patients whose ages fall between reference groups, users may interpolate organ
doses or select the nearest reference age group.

<details>
<summary><em>View reference-size phantom selection</em></summary>

![Reference size tab](https://github.com/user-attachments/assets/d0b654c4-f9c7-4a9b-8cb7-edca3ec893aa)

</details>

### Size-specific phantoms

Size-specific phantoms include:
- **169 pediatric models** (79 male, 90 female)
- **193 adult models** (93 male, 100 female)

Users specify **age group**, **gender**, **height (cm)**, and **weight (kg)**.
Selection of the appropriate age group is essential for accurate calculation of
active and shallow bone marrow doses, which rely on age-dependent dose response
functions.

<details>
<summary><em>View size-specific phantom selection and height–weight map</em></summary>

![Size-specific tab](https://github.com/user-attachments/assets/b4091c9c-13bf-4bc3-b957-a3872bde8fbf)
![Phantom height–weight map](https://github.com/user-attachments/assets/fab3cb26-9c50-4511-afe2-dd4610517b25)

</details>

---

## 2. X-ray Beam Data

Users define the x-ray beam spectrum by selecting combinations of:
- Peak tube potential (kVp)
- Half-value layer (HVL, mm Al)

A predefined set of kVp–HVL combinations is provided in NCIRF 3.0.

Additional parameters include:
- Source-to-isocenter distance (SID, cm)
- Field width and height at isocenter (cm)
- **Dose Area Product (DAP, Gy·cm²)**

DAP is required to convert Monte Carlo–derived dose per particle into absolute
absorbed organ doses.

<details>
<summary><em>View x-ray beam parameter input</em></summary>

![X-ray beam data](https://user-images.githubusercontent.com/22055904/232158863-b360d75f-2f02-429f-a98a-99d4a1eee51b.png)

</details>

---

## 3. Beam Geometry

Beam orientation is defined using:
- **Positioner Primary Angle (PPA)**
- **Positioner Secondary Angle (PSA)**

Angles may be entered numerically, adjusted using arrow controls, or selected from
predefined beam directions consistent with the NEMA DICOM standard.

<details>
<summary><em>View beam geometry definition</em></summary>

![Beam geometry](https://user-images.githubusercontent.com/22055904/232158731-584d5194-08fd-451b-97a7-460077ccc870.png)

</details>

---

## 4. Phantom and Beam Geometry Views

Phantom views (top, frontal, and lateral) display:
- Isocenter location
- Beam width and height
- X-ray source position and beam direction

Users may reposition the isocenter interactively.
Patient bed thickness (**Bed Thickness, cm**) is explicitly included in Monte Carlo
calculations.

<details>
<summary><em>View phantom and beam geometry</em></summary>

![Phantom and beam views](https://github.com/user-attachments/assets/edf3f29d-1a6c-48e4-9783-bb7053c6f544)

</details>

---

## 5. Monte Carlo Dose Calculations

Users specify the number of **Monte Carlo histories** to control statistical
uncertainty.

From NCIRF version 2.0 onward, **multithreading** is supported, with options ranging
from 1 to 24 threads. Optimal performance typically corresponds to the number of
available CPU cores.

Monte Carlo simulations are executed in the background using GEANT4.

*Note: During Monte Carlo execution, the user interface may appear temporarily
unresponsive.*

<details>
<summary><em>View Monte Carlo performance scaling</em></summary>

![Monte Carlo performance](https://user-images.githubusercontent.com/22055904/232160702-00357c79-9117-47eb-88e2-66eb68996189.png)

</details>

---

## 6. Dose Output

Following completion of the simulation, the output table reports:
- Organ absorbed doses (mGy)
- Monte Carlo statistical uncertainties (%)

Effective dose (mSv) is calculated using tissue weighting factors defined in
**ICRP Publication 103**.

From NCIRF version 2.0 onward, **peak skin dose (PSD)** is also calculated.
Approximately **10⁵ histories** are typically sufficient to achieve stable PSD
estimates.

<details>
<summary><em>View dose output</em></summary>

![Dose output](https://user-images.githubusercontent.com/22055904/232164876-9b9abba8-fbcc-44c4-b78d-367c5ce3c30f.png)

</details>

---

## 7. Batch Manager

**Batch Manager** supports automated execution of multiple simulation cases.

Two versions are available:
- **Batch Manager – Reference size**
- **Batch Manager – Size-specific**

Batch parameter sets may be saved, loaded, and executed. In addition, MCNP input
files may be generated for execution on external computing environments.

<details>
<summary><em>View Batch Manager interfaces</em></summary>

![Batch Manager – Reference size](https://github.com/user-attachments/assets/d4b8ee82-b5b1-48ed-aa96-55bbcee0f896)
![Batch Manager – Size-specific](https://github.com/user-attachments/assets/5760a0ca-78fb-4f67-868c-14670d74fb57)

</details>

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
