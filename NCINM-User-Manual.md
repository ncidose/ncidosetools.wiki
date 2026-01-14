# NCINM 2.0 — NCI Dosimetry System for Nuclear Medicine

![NCINM overview](https://github.com/user-attachments/assets/8f3baacb-6cca-4472-aaa4-6c74824dfdcc)

## Introduction

The **National Cancer Institute Dosimetry System for Nuclear Medicine (NCINM)** is a **reference-grade internal dosimetry system** developed at the National Cancer Institute (NCI) to estimate organ absorbed doses and effective dose for populations undergoing nuclear medicine procedures.

NCINM is based on an extensive library of **S values** (absorbed dose per unit administered activity), pre-calculated using **Monte Carlo radiation transport simulations** for up to **70 source regions** and **60 target regions** across multiple **computational human phantom models**. The system supports population-based dose evaluation, benchmarking, and research or regulatory-facing analyses.

Organ doses are calculated using user-specified inputs, including:
- Patient characteristics  
- Radionuclide or radiopharmaceutical  
- Administered activity  
- Biokinetic data  

> **Intended use**  
> NCINM is intended for reference internal dose estimation and comparative analyses.  
> It is **not intended** for patient-specific clinical decision making or real-time individualized dosimetry.

---

## Calculation Steps

### 1. Patient Characteristics

Users must first select the phantom library to be used for dose calculations.  
In **NCINM 2.0**, two phantom libraries are available:
- **UF/NCI reference-size phantoms**  
- **ICRP reference voxel phantoms**

For both libraries, users may select one of the following **reference age groups**:
- Newborn  
- 1 year  
- 5 years  
- 10 years  
- 15 years  
- Adult (assumed ≥20 years)

If a patient’s age falls between these groups, users may:
1. Interpolate organ doses between the nearest younger and older phantoms (e.g., interpolate between 5- and 10-year phantoms for a 7-year-old), or  
2. Select the nearest reference age group.

Once selected, the corresponding phantom frontal view is displayed.

![UF/NCI phantom selection](https://user-images.githubusercontent.com/22055904/232151547-a50fdc49-c572-4b78-8726-11cac8ee4804.png)
![ICRP phantom selection](https://user-images.githubusercontent.com/22055904/232151493-3681a4f5-833d-436c-8d03-e1c00f8c8bd0.png)

---

### 2. Radionuclides and Radiopharmaceuticals

When biokinetic data are available for the compound of interest, users may select the radionuclide under the **Radionuclide** tab. Approximately **300 radionuclides** commonly used in nuclear medicine procedures are included.

![Radionuclide selection](https://user-images.githubusercontent.com/22055904/232152579-8e9931d9-315a-4b9b-880b-311ccd9ebf05.png)

If biokinetic data are unavailable, users may instead select a compound under the **Radiopharmaceutical** tab, which uses predefined biokinetic models.

![Radiopharmaceutical selection](https://user-images.githubusercontent.com/22055904/232152626-2fb10460-bc75-4fd6-9a27-6f7c5265a4c9.png)

---

### 3. Administered Activity

Users must enter the administered activity in **MBq or mCi** (default: 3700 MBq).  
Values entered in one unit are automatically converted to the other.

- When the **Radiopharmaceutical** tab is selected, organ doses are calculated immediately after activity entry.  
- When the **Radionuclide** tab is selected, biokinetic data must also be provided.

![Administered activity input](https://user-images.githubusercontent.com/22055904/232154658-6bb2bda9-b294-4ced-996e-c890bbdbf490.png)

---

### 4. Biokinetic Data

If the **Radionuclide** tab is selected, users must manually enter biokinetic data for the source regions.

- Entry of **residence time (h)** (time-integrated activity coefficient, TIAC) automatically computes the **cumulated activity (MBq·s)** based on the administered activity.  
- Conversely, entering cumulated activity will automatically calculate residence time.  
- If the **Radiopharmaceutical** tab was selected, residence times are populated automatically.

Users may export S values for independent dose calculations by selecting **Export S Values**, which generates a CSV file for the selected source regions and age group.

![Biokinetic data entry](https://user-images.githubusercontent.com/22055904/232153721-46d4602f-3b16-42d4-895e-e1eeced6ebea.png)

---

### 5. Dose Output

The **OUTPUT PANEL** displays:
- Target regions  
- Organ mass (g)  
- Absorbed dose  
- Absorbed dose per administered activity (mGy/MBq)  

Whenever organ doses are updated, absorbed doses are automatically copied to the clipboard. The entire output panel may also be copied by mouse selection.

![Dose output panel](https://user-images.githubusercontent.com/22055904/232156206-bd14c0d4-d756-4db8-aac8-2739e9e75b9e.png)

---

### Initialize Parameters

Selecting **Initialize Parameters** resets administered activity, residence times, and organ doses to zero.

---

## Access to NCI Dose Tools

### Non-Commercial Research Use

NCINM is available at no charge for non-commercial research use under an approved **Software Transfer Agreement (STA)**.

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
