# NCICT4.20260502
**NCI Dosimetry System for Computed Tomography**

---

## Introduction

The **National Cancer Institute Dosimetry System for Computed Tomography (NCICT)** is a **reference-grade radiation dose estimation system** developed by the National Cancer Institute (NCI) for estimating organ absorbed doses and effective dose associated with computed tomography (CT) examinations.

NCICT is based on pre-calculated organ dose conversion coefficients derived from **Monte Carlo radiation transport simulations**, multiple **computational human phantom models**, and a **reference CT scanner framework**. The system supports **patient-specific dose calculations, population-based dose evaluation, and benchmarking**. The program is not intended for clinical decision support.

Organ dose calculations are performed through the following steps:
> 1. Patient characteristics definition  
> 2. Scanner parameters  
> 3. Scan coverage definition  
> 4. Organ and effective dose output  
> 5. Batch calculation mode  

---

## 1. Patient Characteristics

NCICT supports three phantom libraries to accurately match patient anatomy and body dimensions:
> 1. ICRP reference pediatric and adult phantoms (n=12)  
> 2. Body size–dependent pediatric and adult phantoms (n=360)  
> 3. Pregnant women and fetal phantoms at 8, 10, 15, 20, 25, 30, 35, and 38 weeks of gestation  

### 1.1 Age-based selection: ICRP reference phantoms

When detailed body size information is unavailable, users may select one of the **ICRP-defined reference age groups and sex**:
- Newborn male or female  
- 1, 5, 10, or 15 years (male or female)  
- Adult male or female (assumed ≥20 years)  

When ICRP phantoms are selected, reference height and weight are automatically assigned.

If a patient’s age falls between reference groups, users may interpolate organ doses or select the nearest reference age group.

<img width="350" alt="ICRP reference phantom selection" src="images/ncict4/gui_icrp_selection.png" />

### 1.2 Height- and weight-based selection: size-dependent phantom library

When patient height and weight are available, users may directly specify body size within the pediatric or adult phantom libraries. This approach maps the patient’s body size to the closest matching size-dependent phantom. Phantom height and weight can be adjusted using the + and − buttons.

<img width="300" alt="Height and weight input fields" src="images/ncict4/gui_size_inputs.png" />

Alternatively, users can click the **"Phantom Height Weight Map"** button to access an interactive size map. Blue cells representing height and weight can be selected and will be reflected in the main panel.

<img width="600" alt="Phantom height and weight map" src="images/ncict4/gui_size_map.png" />

### 1.3 Fetus models

When fetal organ doses are of interest, users can select the **"Fetus"** tab and specify fetal age (8–38 weeks). Because fetal age may not directly correspond to maternal abdominal diameter, the maximum **maternal abdominal diameter (cm)** is also displayed to assist in selecting the most appropriate phantom.

<img width="350" alt="Fetus phantom selection" src="images/ncict4/gui_fetus_selection.png" />

### 1.4 Pregnant women phantoms

When maternal organ doses are of interest, fetal age (or maternal abdominal diameter) can be selected under the **"Mother"** tab.

<img width="350" alt="Mother phantom selection" src="images/ncict4/gui_mother_selection.png" />

---

## 2. Scanner Parameters

Two scanner parameter scenarios are supported.

### 2.1 CTDI<sub>vol</sub> unavailable

When CTDI<sub>vol</sub> is not available, it can be reconstructed using scanner model, tube potential (kVp), current (mA), rotation time (sec), pitch, and total collimation (mm). CTDI<sub>vol</sub> (mGy) is automatically calculated using a built-in normalized CTDI<sub>w</sub> (mGy/mAs) library (Lee et al., 2014) for over 160 scanner models.

<img width="300" alt="Scanner information panel with calculated CTDIvol" src="images/ncict4/gui_scanner_information.png" />
<img width="140" alt="Tube current modulation profile" src="images/ncict4/gui_tcm_profile.png" /><br>

A generic longitudinal tube current modulation (TCM) model is implemented for illustrative purposes. It is not vendor-specific. TCM strength ranges from 0 (no modulation) to 1 (maximum modulation). The modulated current profile is displayed next to the phantom panel.

### 2.2 CTDI<sub>vol</sub> available

Users may directly enter CTDI<sub>vol</sub> and CTDI phantom type. This value **overrides** all other scanner parameters. NCICT uses a scanner-independent algorithm, so CTDI<sub>vol</sub> drives organ dose estimation even when a specific scanner model is not listed.

<img width="300" alt="Scanner information panel with CTDIvol input" src="images/ncict4/gui_scanner_ctdivol.png" />

### 2.3 CT-related Dose Metrics

- **DLP** is calculated from CTDI<sub>vol</sub> and scan length  
- **WED (cm)** is derived from voxel phantom data  
- **SSDE** is calculated using regression equations based on WED  

<img width="330" alt="CT dose metric outputs" src="images/ncict4/gui_dose_metrics.png" />

---

## 3. Scan Coverage Definition

Scan coverage can be defined:
- interactively (mouse drag)  
- numerically (Scan Start cm / Scan End cm)  
- using predefined protocols  

<img width="600" alt="Phantom display with scan coverage box" src="images/ncict4/gui_phantom_scan_coverage.png" /><br>
<img width="600" alt="Scan coverage controls" src="images/ncict4/gui_scan_coverage_controls.png" />

Scan start and end locations can be specified either as distances from the top of the head in cm or as anatomical landmark IDs, as shown below. If a landmark ID is used for one boundary, a landmark ID should also be used for the other boundary.

<img width="600" alt="Anatomical landmark IDs" src="images/ncict4/landmark.png" />

Common protocol ranges can be entered using the following landmark ID pairs:

|Protocol|Start landmark ID|End landmark ID|
|--------|-----------------|---------------|
|Head|1001|1003|
|Neck|1002|1005|
|Chest|1004|1007|
|Abdomen|1006|1008|
|Pelvis|1008|1009|
|Abdomen-pelvis|1006|1009|
|Chest-abdomen-pelvis|1004|1009|
|Whole body|1001|1010|

---

## 4. Dose Output

NCICT reports organ absorbed dose (mGy) and effective dose (mSv). Results are intended for **comparative and population-level analyses**, not individual risk estimation.

Detailed cardiac substructure doses are available when size-dependent phantoms are selected.

<img height="600" alt="Organ dose output table" src="images/ncict4/gui_organ_dose_output.png" /><br>

### Cardiac Substructure Acronyms

|Acronym|Cardiac Substructure|
|-------|--------------------|
|Heart wall|Heart wall|
|H LA|Left Atrium|
|H RA|Right Atrium|
|H LV|Left Ventricle|
|H RV|Right Ventricle|
|H LVM|Left Ventricular Myocardium|
|H LMCA|Left Main Coronary Artery|
|H LADA|Left Anterior Descending Artery|
|H LCA|Left Circumflex Artery|
|H RCA|Right Coronary Artery|
|H AV|Aortic Valve|
|H MV|Mitral Valve|
|H PV|Pulmonary Valve|
|H TV|Tricuspid Valve|

---

## 5. Batch Calculation Mode

Input parameters can be provided in CSV format. A template file (**ncictBatchInput.csv**) is available in the repository and can be edited in Excel.

The Batch CSV uses the same calculation parameters as the NCICT API. The API uses JSON format and GUI Batch uses CSV format, but the parameter names and meanings are the same.

Required Batch CSV column order:

```text
age, sex, height, weight, wed, start, end, kvp, tcm_strength, head_body, ctdivol, custom_ma
```

Additional empty columns may be placed after **custom_ma** to enter slice-specific custom mA values across Excel cells.

|Parameters|Note|
|----------|----|
|`age`|Patient age in years for `patient`; gestational age such as `8wk`, `30wk`, or `38wk` for `fetus` and `mother`|
|`sex`|`f` or `m` for `patient`; leave blank for `fetus` and `mother`|
|`height`|Patient height in cm; optional|
|`weight`|Patient weight in kg; optional|
|`wed`|Water equivalent diameter in cm; optional|
|`start`|Scan start location from the top of the head in cm, or an anatomical landmark ID|
|`end`|Scan end location from the top of the head in cm, or an anatomical landmark ID|
|`kvp`|Tube potential|
|`tcm_strength`|TCM strength from `0` to `1`; use `-1` for custom mA values|
|`head_body`|`1`=16 cm CTDI phantom, `2`=32 cm CTDI phantom|
|`ctdivol`|CTDI<sub>vol</sub> in mGy|
|`custom_ma`|Required when `tcm_strength = -1`; enter the first custom mA value here|

If a `patientID` column is included, NCICT uses it in the output. If `patientID` is omitted, rows are numbered automatically.

NCICT matches the closest phantom based on age, sex, height, weight, and WED when those values are provided.

NCICT automatically determines the dose target and phantom group from the input:

- `age` in years with `sex`: patient dose using age/sex reference matching
- `age` in years with `sex` and `wed`: patient dose using WED-based body size matching
- `age` in years with `sex`, `height`, and `weight`: patient dose using height/weight body size matching
- `age` in weeks, e.g., `38wk`, with blank `height`: fetus dose
- `age` in weeks with any `height` value: mother dose

Age < 20 is treated as pediatric for patient dose. Supported pregnant phantom ages are `8wk`, `10wk`, `15wk`, `20wk`, `25wk`, `30wk`, `35wk`, and `38wk`.

### WED-based phantom matching

When `age`, `sex`, and `wed` are provided for patient dose, NCICT first determines the patient phantom group from age and sex:

- age < 20 and `sex = f`: pediatric female
- age < 20 and `sex = m`: pediatric male
- age >= 20 and `sex = f`: adult female
- age >= 20 and `sex = m`: adult male

For WED-based matching, NCICT uses the scan range to determine the anatomical region. WED-based matching is applied when `start` and `end` match one of the supported landmark ranges:

|Region|start|end|
|------|-----|---|
|Chest|1004|1007|
|Abdomen|1006|1008|
|Pelvis|1008|1009|
|AP|1006|1009|
|CAP|1004|1009|

NCICT then estimates a target body weight from WED using region-, age-, and sex-specific regression equations. A fixed target height is assigned from the age/sex group:

|Group|Target height|
|-----|-------------|
|age < 1 year|47 cm|
|1 <= age < 5 years|76 cm|
|5 <= age < 10 years|115 cm|
|10 <= age < 15 years|145 cm|
|15 <= pediatric age < 20 years|165 cm|
|adult female|165 cm|
|adult male|175 cm|

The estimated target weight is limited to the available body size range, and NCICT selects the closest available size-dependent phantom within the same phantom group. The closest phantom is determined by minimizing:

```text
|target height - phantom height| + |target weight - phantom weight|
```

If the scan range does not match one of the supported WED landmark ranges, NCICT falls back to age/sex-based matching using internally estimated reference height and weight.

The anatomical landmark IDs described in Section 3 may also be used for `start` and `end` in Batch CSV input.

When editing the Batch CSV in Excel, custom mA values can be entered across multiple cells starting at the **custom_ma** column:

|age|sex|height|weight|wed|start|end|kvp|tcm_strength|head_body|ctdivol|custom_ma|||||||
|---|---|------|------|---|-----|---|---|------------|---------|-------|---------|---|---|---|---|---|---|
|10|f|||25|0|20|120|-1|1|20|100|200|300|400|500|600|700|

Do not add commas, brackets, or quotation marks when entering custom mA values across Excel cells. NCICT reads the **custom_ma** cell and all numeric cells to its right as one custom mA profile. Leave these cells blank when `tcm_strength` is not `-1`.

Example Batch CSV rows:

```csv
age,sex,height,weight,wed,start,end,kvp,tcm_strength,head_body,ctdivol,custom_ma,,,,,,
10,f,,,,0,20,120,0,1,20,,,,,,,
10,f,,,25,0,20,120,-1,1,20,100,200,300,400,500,600,700
38wk,,,,,1004,1009,120,0,2,20,,,,,,,
30wk,,164,,,1004,1009,120,0,2,20,,,,,,,
```

Output CSV includes:
> - Patient ID  
> - Dose Target  
> - Age, sex, height, weight, WED, and scan start/end  
> - Scanner parameters  
> - Matched phantom group and matched phantom size or fetal age  
> - Organ doses and effective dose  
