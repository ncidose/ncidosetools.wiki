<img width="444" alt="Screenshot 2024-12-12 at 5 30 19 PM" src="https://github.com/user-attachments/assets/37f3eae8-6ddc-4f9b-96cb-bfa50ad0a194" />

## Introduction

PHANTOM is a group of computational human phantom libraries created by the physicists at the National Cancer Institute in collaboration with external collaborators. PHANTOM libraries currently available are as follows. The cross mark means it is available for release.

|File format|UF/NCI reference size phantoms|UF/NCI body size-dependent phantoms<sup>1</sup>|ICRP reference phantoms|UF/NCI pregnant women phantoms
|---|:---:|:---:|:---:|:---:|
Number of phantoms|12|362|12|8
Arms<sup>2</sup>|w and w/o|w and w/o|w and w/o|w and w/o
Binary voxel|x|x|Available from ICRP 110 and 143|x
DICOMRT<sup>3</sup>|x|x|x|x
MC input available|MCNP for w arms, GEANT4 for w/o arms||||
Reference|[Lee 2010](https://pubmed.ncbi.nlm.nih.gov/20019401/)|[Geyer 2014](https://pubmed.ncbi.nlm.nih.gov/25144322/)|[ICRP 110](https://www.icrp.org/publication.asp?id=icrp%20publication%20110), [ICRP 143](https://pubmed.ncbi.nlm.nih.gov/33000625/)|[Maynard 2014](https://pubmed.ncbi.nlm.nih.gov/25030913/)

<sup>1</sup>The phantom files of the body size-dependent phantom library, which are large in size, can be obtained upon request through external file transfer services.

<sup>2</sup>The phantoms with the arms removed may be used for medical radiation dose calculations where the arms may be raised.

<sup>3</sup>DICOMRT files are only available for the phantoms with the arms removed. DICOM-CT and DICOM-structure files are available, which can be directly imported into Treatment Planning System (TPS). Recommended citation for DICOMRT files: [Griffin 2019](https://pubmed.ncbi.nlm.nih.gov/31158829/)

## Master Table

***#mastertable_ref_XXXXXXXX.xlsx*** file contains the information required for Monte Carlo radiation transport contained in the following tabs:
- ***summary_arm***: data for the UF/NCI phantoms with the arms attached, voxel tag, organ names, material card # corresponding to the material data in ***material*** tab
- ***summary_noarm***: data for the UF/NCI phantoms with the arms removed, voxel tag, organ names, material card # corresponding to the material data in ***material*** tab
- ***material***: material #, material type, elemental composition and fraction
- ***dose response function***: photon dose response function (absorbed dose per photon fluence) for active marrow and endosteum
- ***marrow_fraction***: the fraction of active marrow and endosteum in different bone sites

## Features under development

- Detailed organ models: heart, brain
- Implementation of lymphatic nodes into the body size-dependent library

#### How to Access the NCI dose tools
- Non-Commercial Research Use
There is no charge to use these resources for non-commercial research purposes. Please click [Software Transfer Agreement form](https://dceg.cancer.gov/tools/radiation-dosimetry-tools/ncidose-software-transfer-agreement.pdf), fill out the form in your web browser*, save it to your computer, then obtain the signatures and submit it to [Dr. Choonsik Lee](mailto:choonsik.lee@nih.gov).
- Commercial Use
Contact [Dr. Kevin Chang](mailto:changke@mail.nih.gov) of the NCI Technology Transfer Center to discuss accessing the free trial version and the licensing process for commercial use.

<img width="300" alt="image" src="https://user-images.githubusercontent.com/22055904/233450972-15856234-7bf7-4035-9e56-cdd239c9d07d.png">