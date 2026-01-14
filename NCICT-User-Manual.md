# NCICT 3.0 — NCI Dosimetry System for Computed Tomography

![NCICT overview](https://github.com/user-attachments/assets/cc703512-17b8-49f8-92a2-9caa71083e3c)

## Introduction

The **National Cancer Institute Dosimetry System for Computed Tomography (NCICT)** is a **reference-grade radiation dose estimation system** developed at the National Cancer Institute (NCI) to estimate organ absorbed doses and effective dose for populations undergoing CT examinations.

NCICT is based on a comprehensive database of organ dose conversion coefficients pre-calculated using **Monte Carlo radiation transport simulations**, multiple **computational human phantom models**, and a **reference CT scanner framework**. The system is designed for **population-based dose evaluation, benchmarking, and research or regulatory-facing analyses**, rather than patient-specific clinical decision support.

Organ dose calculations are performed through four sequential steps:
1. Patient characteristics  
2. Scanner parameters  
3. Scan coverage definition  
4. Organ and effective dose output  

A **Batch Calculation mode** is provided to support automated dose reconstruction for large datasets.

> **Intended use**  
> NCICT is intended for reference dose estimation and comparative analyses.  
> It is **not intended** for real-time clinical dose calculation, site-specific customization, or individualized clinical decision making.

---

## Calculation Steps

### 1. Patient Characteristics

Accurate characterization of patient body size is a key determinant of organ dose in CT. NCICT supports two primary approaches depending on data availability.

#### Age-based selection

When detailed body size information is unavailable, users may select one of the following **ICRP-defined reference age groups**:
- Newborn  
- 1 year  
- 5 years  
- 10 years  
- 15 years  
- Adult (assumed ≥20 years)

Once selected, the corresponding **reference height and weight defined by the ICRP** are automatically displayed and are not user-editable.

If a patient’s age does not exactly correspond to an ICRP age group, users may:
1. Interpolate organ doses between the nearest younger and older age groups (e.g., interpolate between 1-year and 5-year phantoms for a 3-year-old), or  
2. Select the nearest age group as an approximation.

![Age-based selection](https://user-images.githubusercontent.com/22055904/231934917-c8e44ac5-617c-40ea-ae5d-dd0494b1037f.png)

#### Height- and weight-based selection

When patient height and weight are available, users may bypass age-based selection and directly specify body size.

Users should:
1. Select **Pediatric** or **Adult** under *Age Group*  
2. Select patient gender  
3. Specify height and weight using the **body size-dependent phantom maps**, which can be viewed via *Show Phantom Height Weight Map*

This approach maps patient size to the closest matching phantom within the NCI body-size–dependent phantom library.

![Height–weight selection](https://user-images.githubusercontent.com/22055904/231935316-6a20afdb-0ac0-4b6a-b2ee-9607368eed13.png)

#### Pregnant patients and fetal dose

Separate tabs are provided for:
- **Fetus** — fetal organ dose estimation  
- **Mother** — organ doses for pregnant women  

Eight gestational ages are available for both fetal and maternal dose calculations.

![Fetus tab](https://user-images.githubusercontent.com/22055904/231935412-01429f86-601c-4557-a668-a25ba65692c7.png)
![Mother tab](https://user-images.githubusercontent.com/22055904/231935843-4466fb65-17d8-4274-8777-1cc31a716478.png)

---

### 2. Scanner Parameters

Scanner-specific parameters are required to define the radiation output. Two scenarios are supported.

#### CTDI<sub>vol</sub> available

If CTDI<sub>vol</sub> is available (e.g., from the scanner dose report), users must specify:
- CTDI phantom type (16-cm head or 32-cm body)  
- Tube potential (kVp)  

Users then enter CTDI<sub>vol</sub> directly and proceed to scan range definition. Manually entered values are labeled **Custom CTDI<sub>vol</sub> (mGy)**.

![CTDIvol known](https://user-images.githubusercontent.com/22055904/231936362-233abaab-d3ee-41d7-9e09-fa9342ffb2ae.png)

#### CTDI<sub>vol</sub> unavailable (reconstruction mode)

For retrospective dose reconstruction, users may derive CTDI<sub>vol</sub> by selecting:
- Scanner manufacturer and model  
- CTDI phantom type  
- Tube potential (kVp)  
- mAs  
- Pitch  
- Total collimation  

NCICT retrieves normalized CTDI<sub>w</sub> values from an internal library and computes CTDI<sub>vol</sub> accordingly.

![CTDIvol reconstruction](https://user-images.githubusercontent.com/22055904/231936637-383d9c83-d599-4c38-93d5-446f96136165.png)

#### Tube current modulation (TCM)

Generic tube current modulation may be applied using modulation strengths from **0.0 to 1.0**.  
This model represents a **vendor-neutral, generic modulation algorithm** and is not scanner-specific.

Average CTDI<sub>vol</sub> is calculated automatically when TCM is applied.

![TCM settings](https://user-images.githubusercontent.com/22055904/231936672-0cb38bbb-d3bd-4e75-ba94-a942a01d5d2d.png)

Additional dose descriptors displayed include:
- **Dose-Length Product (DLP)**  
- **Size-Specific Dose Estimate (SSDE)**  
- **Effective diameter**

---

### 3. Scan Range Definition

Scan coverage is defined on the selected phantom using one of three methods:
1. Interactive adjustment using the phantom visualization  
2. Manual entry of scan start and end locations (distance from the top of the phantom)  
3. Selection of a predefined protocol  

Predefined protocols are based on NIH Clinical Center practices and include:
- Head  
- Neck  
- Chest  
- Abdomen  
- Pelvis  
- Abdomen–Pelvis  
- Chest–Abdomen–Pelvis  

When phantom selection changes, scan coverage automatically adjusts based on anatomical landmarks.

![Scan range definition](https://user-images.githubusercontent.com/22055904/231937560-bfdf708d-ae8b-4d03-bf6b-d808b5766592.png)

---

### 4. Dose Output

Upon completion, NCICT reports:
- Organ absorbed doses (mGy)  
- Effective dose (mSv)

Results are automatically copied to the clipboard for export to external applications.

Organ doses are reported for all tissues defined in **ICRP Publication 103**.  
Gender-specific organs not present in a given phantom receive zero dose.

Effective dose is calculated as a **gender-averaged quantity** per ICRP 103 definitions and is appropriate for **comparative and population-level analyses**, not individual risk estimation.

![Dose output table](https://user-images.githubusercontent.com/22055904/232103298-26b49011-1a4c-488d-bcd8-801c7b0026f6.png)

---

## Batch Calculation Mode

Batch mode enables dose calculation for large datasets using a CSV-formatted input file. An example file (*ncict_batch_input.csv*) is included with the software.

Batch calculation is supported when CTDI<sub>vol</sub> is available.

---

## Access to NCI Dose Tools

### Non-Commercial Research Use

NCICT is available at no charge for non-commercial research use under an approved **Software Transfer Agreement (STA)**.

1. Complete the STA form  
   https://dceg.cancer.gov/tools/radiation-dosimetry-tools/ncidose-software-transfer-agreement.pdf  
2. Obtain required signatures  
3. Submit the completed form to:  

**Dr. Choonsik Lee**  
choonsik.lee@nih.gov

### Commercial Use

Commercial use requires a licensing agreement through the **NCI Technology Transfer Center**.

For evaluation or licensing inquiries, contact:  
**Dr. Kevin Chang**  
changke@mail.nih.gov
