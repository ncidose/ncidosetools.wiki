<img width="300" alt="image" src="https://user-images.githubusercontent.com/22055904/233450972-15856234-7bf7-4035-9e56-cdd239c9d07d.png">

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

## Version history

- 20221214 Official release
- 20211208
  - ICRP reference pediatric and adult phantoms in DICOM-RT format available with and without arms
- 20190101
  - Methods to convert the binary format into DICOM-CT and DICOM-structure developed
  - The reference size and body size-dependent libraries were converted.
- 20140101
  - Body size-dependent phantom library completed in collaboration with the University of Florida
  - The phantoms available in binary voxel format
- 20100101
  - Reference size pediatric and adult male and female phantoms (n=12) completed
  - The phantoms available in binary voxel format
