# NCIRF3.0

<img width="1481" alt="image" src="https://github.com/user-attachments/assets/c8ab733c-8a23-4258-9207-e3049a6a922e" />

## Introduction

The National Cancer Institute Dosimetry System for Radiography and Fluoroscopy (NCIRF) is a software tool designed to estimate organ and effective doses for patients undergoing diagnostic radiography, fluoroscopy, and fluoroscopically guided interventional procedures. The program utilizes computational human phantoms integrated with a streamlined GEANT4 Monte Carlo radiation transport package. Unlike NCICT and NCINM, which rely on pre-calculated dose conversion coefficients, NCIRF performs direct Monte Carlo radiation transport based on user-provided input data.

## Calculation steps

### Patient characteristics

Two libraries of the computational human phantoms are implemented into NCIRF3.0: the reference size phantoms (**Reference size** tab) and body size-specific phantoms (**Size-specific** tab) with various height and mass.

<img width="268" alt="image" src="https://github.com/user-attachments/assets/d0b654c4-f9c7-4a9b-8cb7-edca3ec893aa" />
<img width="275" alt="image" src="https://github.com/user-attachments/assets/b4091c9c-13bf-4bc3-b957-a3872bde8fbf" />

The **Reference Size** phantoms are categorized based on body posture: arms **Raised**, arms **Lowered**, and arms **Rotated**. Users can specify the patient's age and gender. Age selection includes five groups: newborn, 1, 5, 10, 15 years, and adult (typically considered over 20 years). For patients with ages that fall between the ICRP-defined groups, users may: (1) interpolate organ doses between younger and older age groups (e.g., interpolate doses from the 1-year and 5-year phantoms for a 3-year-old patient), or (2) select the age group closest to the patient’s age (e.g., use the 5-year group for a 4-year-old patient). Once age and gender are selected, the reference height and weight for the corresponding reference individual, as defined by the International Commission on Radiological Protection (ICRP), will be displayed. These values are fixed and cannot be edited.

The **Size-Specific** phantoms include 169 pediatric models (79 males and 90 females) and 193 adult models (93 males and 100 females) with a range of heights and weights. Users can select the **Age Group** (pediatric or adult) and **Gender** (male or female). After selection, they can adjust the patient's **Height** (in cm) and **Weight** (in kg) using the up and down arrows next to the respective input boxes. A **Phantom Height-Weight Map** is provided, an example of the adult female shown below for reference. Selecting the appropriate **Age Group** is essential for NCIRF to accurately calculate active and shallow bone marrow doses by applying the correct age-dependent dose response functions.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fab3cb26-9c50-4511-afe2-dd4610517b25" />

### X-ray beam data

Next, users need to select x-ray beam characteristics. A series of x-ray energy spectra, combinations of the peak tube potential and half-value layer, can be selected from the list. Other parameters such as source-to-isocenter distance (SID) (cm), field width (cm) and field height (cm) at isocenter can be entered or adjusted using the up and down arrows right next to the text boxes. Changes in the size of the beam field will be automatically reflected on the phantom pictures. It is important to note that ***Source Isocenter Distance*** is not reflected on the phantom pictures due to the limitation of space. Lastly, Dose Area Product (Gy-cm2) needs to be entered, which will be used to convert Monte Carlo organ dose (absorbed dose per particle launched) to absolute doses.

<img width="273" alt="image" src="https://user-images.githubusercontent.com/22055904/232158863-b360d75f-2f02-429f-a98a-99d4a1eee51b.png">

### Beam geometry

You need to enter two angles, Positioner Primary Angle (PPA) and Positioner Secondary Angle (PSA), which are corresponding to azimuthal and polar angles, respectively, in a polar coordinate. The two angles can be entered directly into the text boxes or adjusted using the up and down arrows next to the text boxes. The changes in both angles will be reflected in the phantom pictures in the top, front, and lateral views. You can also select a predefined beam direction from the dropdown menu. The definition of PPA and PSA follows [the National Electrical Manufacturers Association (NEMA) DICOM standard.](https://dicom.nema.org/medical/Dicom/2016b/output/chtml/part03/sect_C.8.7.5.html)

<img width="523" alt="image" src="https://user-images.githubusercontent.com/22055904/232158731-584d5194-08fd-451b-97a7-460077ccc870.png">

### Phantom and beam geometry views

Top, left lateral, and frontal views of the phantom with the selected age and gender are displayed. The iso-center and the width and height of the x-ray beam at iso-centers entered in the previous step are visually displayed on the phantom. You can locate the iso-centers on the top, lateral, and frontal views using mouse. The red dot represents the x-ray source location and the red arrow shows the direction of x-ray beam.

<img width="924" alt="image" src="https://user-images.githubusercontent.com/22055904/232159181-7e655b8a-f97a-4c5f-8b4e-bdbcaa425be6.png">

### Monte Carlo dose calculations

You need to specify the number of ***Monte Carlo history***. You may want to adjust the history by checking the Monte Carlo statistical errors displayed next to the organ doses. From NCIRF version 2.0, multithreading can be used to increase the speed of calculations. You can specify the number of threads you would like to use for Monte Carlo simulations. The dropdown menu contains the number of threads from 1 to 18. The number of threads usually corresponds to the number of CPU cores in your computer. You may enter the number of threads beyond the number of CPU cores, but the performance may not be improved.

When all parameters are defined, Monte Carlo calculations will be performed in the background when you press the button, ***Calculate Organ Dose***. The GEANT4 input file will be generated and Monte Carlo radiation transport will be conducted in the background.

*Note: While Monte Carlo calculation is running, the user interface may look frozen but once Monte Carlo calculations are completed, the interface will come back to normal.*

<img width="596" alt="image" src="https://user-images.githubusercontent.com/22055904/232160605-6cbdc164-d726-40bb-9523-7c83a9ec68c0.png">

In test calculations using iMac Pro 2.3 GHz 18-Core Intel Xeon W, the number of threads correlates with the calculation time as below.

<img width="584" alt="image" src="https://user-images.githubusercontent.com/22055904/232160702-00357c79-9117-47eb-88e2-66eb68996189.png">

### Dose output

Whenever Monte Carlo calculations are completed, the organ dose table on the right pane of the user interface will be refreshed with organ absorbed doses (mGy) with Monte Carlo errors (%) next to the organ doses. When any input parameters are changed, the organ dose table will be erased for the next Monte Carlo runs. Effective dose (mSv) is calculated based on the tissue weighting factors defined by the ICRP Publication 103.

<img width="273" alt="image" src="https://user-images.githubusercontent.com/22055904/232164876-9b9abba8-fbcc-44c4-b78d-367c5ce3c30f.png">

### Batch manager

***Batch Manager*** is available to run multiple input files. You can open ***Batch Manager*** by clicking the ***Open Batch Manager*** button or sending the input parameters directly to ***Batch Manager*** by clicking ***Setting to Batch*** button, which will open ***Batch Manager*** automatically. The parameters defined in the user interface will be transferred to ***Batch Manager*** as shown below. The list of parameters in ***Batch Manager*** can be saved using ***Save Batch Set*** button and ***Batch Manager*** can load an existing batch set file using ***Load Batch Set*** button. When you double click each patient row on ***Batch Manager***, the input parameters will be reflected in the user interface. You can start Monte Carlo calculations using the ***Run Batch Set*** button and when the batch calculations are completed, a message ***Batch calculation is completed*** will pop up. Due to some technical difficulties, it is not possible to check the status of runs in the current version.

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/22055904/236650075-37e88aa8-230e-4567-b649-82a0e46f9e40.png">

When you click ***Generate MCNP input*** button, the input files (main input deck + lattice files) for MCNPX or MCNP6 will be generated within a user-defined folder.

#### How to Access the NCI dose tools
- Non-Commercial Research Use
There is no charge to use these resources for non-commercial research purposes. Please click [Software Transfer Agreement form](https://dceg.cancer.gov/tools/radiation-dosimetry-tools/ncidose-software-transfer-agreement.pdf), fill out the form in your web browser*, save it to your computer, then obtain the signatures and submit it to [Dr. Choonsik Lee](mailto:choonsik.lee@nih.gov).
- Commercial Use
Contact [Dr. Kevin Chang](mailto:changke@mail.nih.gov) of the NCI Technology Transfer Center to discuss accessing the free trial version and the licensing process for commercial use.

<img width="300" alt="image" src="https://user-images.githubusercontent.com/22055904/233450972-15856234-7bf7-4035-9e56-cdd239c9d07d.png">