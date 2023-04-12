## Introduction

National Cancer Institute dosimetry system for Nuclear Medicine (NCINM) is computer software to estimate organ and effective doses for NM patients [(1)](https://www.zotero.org/google-docs/?jTauuv). The program is based on a comprehensive library of S values (organ dose per administered activity) calculated from 68 source regions and 55 target regions with the computational human phantom library: the NCI hybrid phantoms and the ICRP reference pediatric and adult phantoms. Organ dose calculation is conducted in the following steps: input patient characteristics (age and gender), radionuclide or radiopharmaceuticals, administered activity, biokinetics in source region, output of organ and effective doses.

## Calculation Steps

### Patient characteristics

You need to first select which phantom library they want to use for dose calculations. Two libraries are available: the NCI reference size phantoms [(2)](https://www.zotero.org/google-docs/?poK2xv) and the ICRP reference pediatric [(3)](https://www.zotero.org/google-docs/?cjtA8c) and adult [(4)](https://www.zotero.org/google-docs/?5yOPvC) voxel phantoms. For both libraries, you can select the patient’s age from five age groups: newborn, 1, 5, 10, 15 years old, and adult (generally assumed to be over 20 years). The best-estimated age needs to be used for in-between ages. For example, you may choose a 5-year-old phantom for a 6-year-old patient and a 10-year-old phantom for a 9-year-old patient. When a phantom is selected, the frontal view corresponding to the selected phantom will be shown.

### Radionuclides/radiopharmaceuticals

There are two ways to conduct this step. First, you can choose radionuclide from the list (about 300 radionuclides available of which energy spectrum collected from ICRP Publication 107 [(5)](https://www.zotero.org/google-docs/?NN1i7n)) after selecting the Radionuclide tab. Second, you can choose radiopharmaceuticals from the list after selecting the tab, Radiopharmaceutical. If this option is taken, the biokinetics (collected from several ICRP Publications) for a given radiopharmaceuticals will be automatically populated in the pane, Source region. When a radionuclide is selected under the Radionuclide tab, it is your responsibility to enter the biokinetics of a given patient manually in the Source Region table.

### Administered activity

You need to input administered activity in MBq or mCi. The value entered in either unit will be automatically converted to the other unit. When the Radiopharmaceutical option in Step 2 was selected, organ doses will be calculated at this time when administered activity is entered. If “radionuclide” option was selected, you still need to enter the biokinetic information in Step 4 to calculate organ doses.

### Biokinetic data

If the Radionuclide tab is selected in Step 2, you need to manually enter biokinetic data based on their own resources (e.g., PET images). If residence time (h) is entered, cumulated activity (MBq-s) will be automatically calculated based on administered activity entered in Step 3. If cumulated activity is entered, the residence time is now automatically calculated. Now NCINM has enough data from Step 1 to Step 3 to display organ doses on the right panel. If the Radiopharmaceutical tab is selected, the residence time column will be automatically populated as explained in Step 3.

### Dose output

The output pane includes the absorbed dose delivered to the target regions defined in ICRP Publication 110. The second column shows the organ mass (g). The absorbed dose and dose per administered activity (mGy/MBq), which is also known as an absorbed dose coefficient, are displayed in the second and third columns, respectively.

### Export S values

You can export S values for the radionuclide currently selected in Step 2 and for the source regions selected in the column, S value export, to a text file by clicking Export S values (mGy/MBq-s) button at the bottom.

### Initialize parameters

When you click the button Initialize parameters, the administered activity, residence time, and organ doses will be set zeros.

## Features under development

- Body size-dependent S values for skinny and obese patients
- S values for additional radionuclides
- Monte Carlo errors

## Version history

- 20221215
  - Mismatch between radionuclides and radiopharmaceuticals fixed
  - Names of radiopharmaceuticals sorted in alphabetical order
  - Effective dose calculation algorithm revised
- 20221214 Official release version 2.0.20221214
  - NCINM2.0 published: Villoing et al., “Organ dose calculator for diagnostic nuclear medicine patients based on the ICRP reference voxel phantoms and biokinetic models,” BPEX 9:015004 (2023)
  - For the ICRP pediatric and adult phantoms, when blood is the source, the target region mass now includes blood mass, which is consistent with ICRP Publication 133.
  - Biokinetic data extended to 230 radiopharmaceuticals (ICRP 53, 80, 106, 128)
- 20221109
  - Issues with mismatching between radionuclide and radiopharmaceuticals fixed
  - Copy and paste by mouse dragging works now
- 20220919
  - Self- and crossfire-SAFs for the gastrointestinal from ICRP133 used for adults
  - Bug not exporting S values for the ICRP phantoms fixed
- 20220512
  - Add the biokinetic data of four radiopharmaceuticals
  - Issues with the ovaries in the ICRP 15-year-old female phantom fixed
- 20220420
  - Revise NCI phantom-based active marrow and endosteum SAFs and S values using the latest dose response function adopted by the ICRP Committee 2
- 20220329
  - Logical bugs in skeletal dose calculations fixed
  - Effective dose per ICRP Publication 60 wT removed
  - Effective dose per ICRP Publication 103 wT included into the target organ doses which are automatically copied to clipboard
  - Wrong numbers in blood-inclusive target organ mass fixed
  - Biokinetic data extended to 101 radiopharmaceuticals (ICRP 53, 80, 106)
- 20211129
  - The frontal pictures of the ICRP voxel phantoms implemented replacing the frontal pictures of the NCI hybrid phantoms
- 20211113
  - Zero adipose mass for the ICRP newborn female fixed
  - Errors in the windows installation file fixed
  - User interface revised to be more compact
- 20211019
  - Biokinetic data for a total of 62 radiopharmaceuticals available
  - Menus for User Manual and User Forum added under “Help” menu
- 20210515
  - Blood mass was added to the target organ mass in the ICRP pediatric reference phantoms (consistent with the ICRP adult phantoms in Publication 133)
- 20210513 Official release version 2.0.20210301
  - Biokinetic models for 12 radiopharmaceuticals extracted from several ICRP Publications
  - S values from the 12 ICRP reference pediatric and adult phantoms added
- 20200720
  - NCINM1.0 published: Villoing et al., “NCINM: organ dose calculator for patients undergoing nuclear medicine procedures,” BPEX 6:055010  (2020)
- 20200312 Official release version 3.0.20200312
  - Comprehensive benchmarking conducted with OLINDA/EXM1.0 and IDAC2.1
- 20190822
  - NCINM1.0 created based on the 12 NCI phantoms
  - Alpha test conducted
