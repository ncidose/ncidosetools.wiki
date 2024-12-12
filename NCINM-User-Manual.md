<img width="476" alt="Screenshot 2024-12-12 at 5 30 12 PM" src="https://github.com/user-attachments/assets/cc2e2da6-43b2-4033-a4be-5f676fa2a398" />

## Introduction

National Cancer Institute dosimetry system for Nuclear Medicine (NCINM) is a computer software which can estimate organ and effective doses for patients undergoing nuclear medicine procedures. The program is based on a comprehensive library of S values, organ absorbed dose per administered activity, calculated through Monte Carlo radiation transport techniques for up to 70 source and 60 target regions within a series of computational human phantoms. Organ doses can be calculated using the following user input: patient characteristics, radionuclide or radiopharmaceuticals, administered activity, and biokinetic data.

## Calculation steps

### Patient characteristics

You need to select which phantom library to use for dose calculations. In the latest version, NCINM2.0, two phantom libraries are available: the UF/NCI reference size phantoms and the ICRP reference voxel phantoms. For both phantom libraries, you can select the patient’s age from five age groups: newborn, 1, 5, 10, 15 years old, and adult (generally assumed to be over 20 years). For the patient with in-between age, you may interpolate two sets of organ doses calculated from younger and older phantoms (e.g., interpolate organ doses from 5 year and 10 year phantoms for a 7 year patient) or you may select a phantom with the age closest to your patient's age (e.g., select 5 year phantom for 6-year-old patient). When a phantom is selected, its frontal will be displayed.

<img width="268" alt="image" src="https://user-images.githubusercontent.com/22055904/232151547-a50fdc49-c572-4b78-8726-11cac8ee4804.png">
<img width="272" alt="image" src="https://user-images.githubusercontent.com/22055904/232151493-3681a4f5-833d-436c-8d03-e1c00f8c8bd0.png">

### Radionuclides/radiopharmaceuticals

When you have biokinetic data available for the radiopharmaceutical of interest, you can select radionuclide from the list after selecting the tab, ***Radionuclide***. About 300 radionuclides which are often used in nuclear medicine procedures are available.

<img width="269" alt="image" src="https://user-images.githubusercontent.com/22055904/232152579-8e9931d9-315a-4b9b-880b-311ccd9ebf05.png">

When you do not know the biokinetic data of the radiopharmaceutical of interest, you can select the radiopharmaceutical from the list after selecting the tab, ***Radiopharmaceutical***.

<img width="266" alt="image" src="https://user-images.githubusercontent.com/22055904/232152626-2fb10460-bc75-4fd6-9a27-6f7c5265a4c9.png">

### Administered activity

You need to input administered activity in MBq or mCi (default value 3700 MBq prefilled). The value entered in either unit will be automatically converted to the other unit. When ***Radiopharmaceutical*** tab is selected, organ doses will be calculated at this time when administered activity is entered. If ***Radionuclide*** tab is selected, you need to enter biokinetic data to calculate organ doses.

<img width="258" alt="image" src="https://user-images.githubusercontent.com/22055904/232154658-6bb2bda9-b294-4ced-996e-c890bbdbf490.png">

### Biokinetic data

If ***Radionuclide*** tab is selected, you need to manually enter biokinetic data in the source regions. If residence time (h) (or time integrated activity coefficient, TIAC) is entered, cumulated activity (MBq-s) will be automatically calculated based on administered activity entered in the previous step. If cumulated activity is entered, the residence time is automatically calculated. If ***Radiopharmaceutical*** tab is selected in the previous step, the residence time column will be automatically populated. If you want to export S values for your own organ dose calculations, you can click ***Export S values*** button to save the S values for the selected source regions and the selected age in CSV file.

<img width="381" alt="image" src="https://user-images.githubusercontent.com/22055904/232153721-46d4602f-3b16-42d4-895e-e1eeced6ebea.png">

### Dose output

The ***OUTPUT PANEL*** includes the list of target regions, organ mass (g), dose absorbed dose, and dose per administered activity (mGy/MBq) (also known as absorbed dose coefficient). Whenever organ doses are updated, organ absorbed dose is automatically copied to Clipboard. You can also copy and paste the whole ***OUTPUT PANEL*** by dragging mouse.

<img width="491" alt="image" src="https://user-images.githubusercontent.com/22055904/232156206-bd14c0d4-d756-4db8-aac8-2739e9e75b9e.png">

### Initialize parameters

When you click the button, ***Initialize parameters***, the administered activity, residence time, and organ doses will be set zeros.

#### How to Access the NCI dose tools
- Non-Commercial Research Use
There is no charge to use these resources for non-commercial research purposes. Please click [Software Transfer Agreement form](https://dceg.cancer.gov/tools/radiation-dosimetry-tools/ncidose-software-transfer-agreement.pdf), fill out the form in your web browser*, save it to your computer, then obtain the signatures and submit it to [Dr. Choonsik Lee](mailto:choonsik.lee@nih.gov).
- Commercial Use
Contact [Dr. Kevin Chang](mailto:changke@mail.nih.gov) of the NCI Technology Transfer Center to discuss accessing the free trial version and the licensing process for commercial use.

<img width="300" alt="image" src="https://user-images.githubusercontent.com/22055904/233450972-15856234-7bf7-4035-9e56-cdd239c9d07d.png">