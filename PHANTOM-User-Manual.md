# PHANTOM — NCI Computational Human Phantom Libraries

## Introduction

**PHANTOM** is a collection of **reference-grade computational human phantom libraries**
developed by physicists at the National Cancer Institute (NCI) in collaboration with
external partners. These phantoms are designed to support **population-based radiation
dose estimation, benchmarking, and research or regulatory-facing analyses**, and serve
as the anatomical foundation for NCI dose tools (NCICT, NCINM, and NCIRF).

The PHANTOM libraries represent reference and body size–dependent pediatric, adult,
and pregnant populations and are intended for **Monte Carlo–based radiation transport
simulations**, rather than patient-specific clinical modeling.

> **Intended use**  
> PHANTOM libraries are intended for reference dosimetry and computational research.  
> They are **not intended** for patient-specific clinical treatment planning or
> site-customized anatomical modeling.

---

## Available Phantom Libraries

The PHANTOM libraries currently available are summarized below.  
A cross mark (×) indicates availability for release.

| File format | UF/NCI reference size phantoms | UF/NCI body size-dependent phantoms<sup>1</sup> | ICRP reference phantoms | UF/NCI pregnant women phantoms |
|---|:---:|:---:|:---:|:---:|
| Number of phantoms | 12 | 362 | 12 | 8 |
| Arms<sup>2</sup> | w and w/o | w and w/o | w and w/o | w and w/o |
| Binary voxel | × | × | Available from ICRP 110 and 143 | × |
| DICOMRT<sup>3</sup> | × | × | × | × |
| MC input available | MCNP (w arms), GEANT4 (w/o arms) |  |  |  |
| Reference | [Lee 2010](https://pubmed.ncbi.nlm.nih.gov/20019401/) | [Geyer 2014](https://pubmed.ncbi.nlm.nih.gov/25144322/) | [ICRP 110](https://www.icrp.org/publication.asp?id=icrp%20publication%20110), [ICRP 143](https://pubmed.ncbi.nlm.nih.gov/33000625/) | [Maynard 2014](https://pubmed.ncbi.nlm.nih.gov/25030913/) |

<sup>1</sup> The body size–dependent phantom files are large and may be provided upon
request via external file transfer services.

<sup>2</sup> Phantoms with the arms removed are intended for imaging geometries in which
the patient’s arms are raised.

<sup>3</sup> DICOMRT files are available only for phantoms with the arms removed.
DICOM-CT and DICOM-structure files can be directly imported into Treatment Planning
Systems (TPS).  
Recommended citation for DICOMRT files: [Griffin 2019](https://pubmed.ncbi.nlm.nih.gov/31158829/)

---

## Master Table

The file **`#mastertable_ref_XXXXXXXX.xlsx`** contains anatomical and material data
required for Monte Carlo radiation transport simulations. The file includes the
following tabs:

- **summary_arm**  
  Organ voxel tags, organ names, and material card identifiers for UF/NCI phantoms
  with arms attached

- **summary_noarm**  
  Organ voxel tags, organ names, and material card identifiers for UF/NCI phantoms
  with arms removed

- **material**  
  Material identifiers, material types, elemental compositions, and mass fractions

- **dose response function**  
  Photon dose response functions (absorbed dose per unit fluence) for active marrow
  and endosteum

- **marrow_fraction**  
  Fractions of active marrow and endosteum assigned to individual skeletal sites

These tables ensure **consistent, reproducible mapping** between voxelized anatomy,
material definitions, and dosimetric response functions across NCI dose tools.

---

## Features Under Development

The following enhancements are under active development and may be released in
future versions:

- Detailed organ substructure models (e.g., heart, brain)  
- Implementation of lymphatic node models in the body size–dependent phantom library  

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
