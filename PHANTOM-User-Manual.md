## Introduction

PHANTOM is a library of computational human phantoms created by physicists at the National Cancer Institute in collaboration with the University of Florida. The PHANTOM library is composed of the following:
- Reference size pediatric and adult male and female phantoms (n=12)
- Body size-dependent pediatric and adult male and female phantoms (n=351)
- Pregnant female phantoms with detailed fetus (n=8)

## File format

- ref_arm_binary
  - 12 reference NCI phantoms with arms attached
  - Binary voxel format
  - MCNP input files available
- ref_noa_binary
  - 12 reference NCI phantoms with arms removed (medical dosimetry purpose)
  - Binary voxel format
  - GEANT4 input files available
- ref_noa_dicomrt
  - 12 reference NCI phantoms with arms removed (medical dosimetry purpose)
  - DICOM-CT and RT-STRUCTURE format (readable in treatment planning systems)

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
