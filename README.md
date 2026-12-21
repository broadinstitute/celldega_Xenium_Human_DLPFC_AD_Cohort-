# Celldega DegaFiles: Xenium human DLPFC cohort (Alzheimer's disease and control)

[Celldega](https://github.com/broadinstitute/celldega) DegaFiles for 11 Xenium sections of human dorsolateral prefrontal cortex (DLPFC) from 8 donors, 4 with Alzheimer's disease (AD) and 4 controls, ready to view in a Celldega Landscape. This is a **converted copy of a public dataset**, not the original data.

## Source and attribution

The data come from this dataset:

> Kinrot, Seon Shmuel (2026). *Xenium data from 11 dorsolateral prefrontal cortex (DLPFC) tissue sections* (version 0.1.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23269973

- **Creator:** Seon Shmuel Kinrot, Icahn School of Medicine at Mount Sinai ([ORCID 0000-0001-5614-0983](https://orcid.org/0000-0001-5614-0983))
- **Licence of the original:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Described in:** the two papers under [How to cite](#how-to-cite)
- **This repository:** a modified copy, shared under the same licence, CC BY 4.0 (full text in [LICENSE](LICENSE)). What was changed is listed under [Changes from the original](#changes-from-the-original).

The original creators and the papers' authors did not make this copy and have not reviewed or endorsed it. Questions about the data go to the creators; questions about this conversion go to this repository's issues.

Version 0.1 of the record (https://doi.org/10.5281/zenodo.14606776), the version the *Nature* paper cites, has the same section tarballs; version 0.1.1 adds `donor_metadata.csv`.

## Contents

One folder per section, named like the source tarball, `SLIDE_RegionN_DONOR`. Donor metadata come from the record's `donor_metadata.csv` (ages above 89 are given there as 89+). Nuclei is the count in each section's Xenium output; every nucleus is kept.

| Section | Slide | Donor | Diagnosis | Age | Sex | Nuclei | Files | Size (MB) |
|---|---|---|---|---|---|---:|---:|---:|
| `6750_Region1_1501` | 6750 | 1501 | AD | 80 | Male | 60,995 | 32,332 | 524 |
| `6750_Region2_1495` | 6750 | 1495 | AD | 89+ | Female | 57,585 | 30,702 | 469 |
| `6750_Region3_1502` | 6750 | 1502 | Control | 89+ | Male | 44,932 | 31,997 | 467 |
| `6751_Region1_1500` | 6751 | 1500 | AD | 89+ | Female | 183,739 | 79,180 | 778 |
| `6751_Region2_1499` | 6751 | 1499 | AD | 89+ | Male | 57,412 | 33,655 | 416 |
| `6799_Region1_1497` | 6799 | 1497 | Control | 88 | Male | 32,948 | 20,878 | 190 |
| `6799_Region2_1496` | 6799 | 1496 | Control | 81 | Female | 27,063 | 13,335 | 133 |
| `6799_Region3_1495` | 6799 | 1495 | AD | 89+ | Female | 43,844 | 26,110 | 368 |
| `6801_Region1_1498` | 6801 | 1498 | Control | 87 | Female | 20,471 | 8,304 | 85 |
| `6801_Region2_1498` | 6801 | 1498 | Control | 87 | Female | 23,626 | 9,645 | 98 |
| `6801_Region3_1496` | 6801 | 1496 | Control | 81 | Female | 31,290 | 15,098 | 159 |

Total: 583,905 nuclei, 301,236 files, 3.7 GB.

Other files:

- `samples.csv`: one row per section, with the donor metadata, Xenium software versions, the source file with its size, md5 and download URL, and the DegaFiles' file count, size and URL
- `dataset.json`: a machine-readable summary (source, licence, papers, groups, sections, URLs)
- `CITATION.cff`: how to cite the original dataset and papers
- `LICENSE`: the CC BY 4.0 legal code

## View in Celldega

Each section's DegaFiles are served from `https://raw.githubusercontent.com/broadinstitute/celldega_Xenium_Human_DLPFC_AD_Cohort-/main/<section>`. One section:

```python
import celldega as dega

BASE = "https://raw.githubusercontent.com/broadinstitute/celldega_Xenium_Human_DLPFC_AD_Cohort-/main/{dataset}"

landscape = dega.viz.Landscape(
    technology="Xenium",
    base_url=BASE.format(dataset="6750_Region1_1501"),
    height=600,
)
landscape
```

All 11 sections side by side (needs celldega 0.30 or later):

```python
SECTIONS = [
    "6750_Region1_1501",
    "6750_Region2_1495",
    "6750_Region3_1502",
    "6751_Region1_1500",
    "6751_Region2_1499",
    "6799_Region1_1497",
    "6799_Region2_1496",
    "6799_Region3_1495",
    "6801_Region1_1498",
    "6801_Region2_1498",
    "6801_Region3_1496",
]

landscape = dega.viz.Landscape(
    technology="Xenium",
    base_url=BASE,
    datasets=SECTIONS,
    grid=(3, 4),
    height=700,
)
landscape
```

## Changes from the original

Each section's Xenium Ranger output tarball from the Zenodo record was converted to DegaFiles with `celldega.pre.main` (celldega 0.30.0), one file per tile (`use_row_groups=False`, `tile_size=250`, `image_tile_layer="dapi"`). As a result:

- **Image:** the DAPI morphology focus image was rescaled (intensity capped at the 99.9th percentile) and cut into a WebP tile pyramid (`pyramid_images/`). The tiles are 8-bit and lossy; the original 16-bit OME-TIFF images are not included.
- **Transcripts and nuclear boundaries** were split into spatial tiles (`transcript_tiles/`, `cell_segmentation/`), with coordinates in image pixels. `micron_to_image_transform.csv` converts microns to pixels.
- **Nuclei, genes and counts** were rewritten as Parquet: nucleus positions (`cell_metadata.parquet`), gene summaries (`meta_gene.parquet`) and per-tile cell-by-gene counts (`cbg/`). No nuclei were removed.
- **Clusters:** `cell_clusters/` and `df_sig.parquet` hold each section's default graph-based clusters from its Xenium output (`analysis/clustering/gene_expression_graphclust`) and their mean expression. Cluster numbers are per section and don't match across sections.
- **Unchanged:** `cell_feature_matrix.h5` is copied as is from each tarball.
- **Not included:** the morphology images, the transcript and boundary tables in their original formats, the other Xenium analysis outputs, and the record's `gene_panel.csv` and `donor_metadata.csv` (their content is in `meta_gene.parquet` and `samples.csv`).

The tarballs come in two layouts (see the table below). For the older one, which keeps the focus image at the bundle root, that image was given to Celldega as the focus image; no data were changed. Sizes and md5 checksums of all 11 tarballs were checked against the record before conversion.

## Xenium processing and software versions

All sections were segmented by the creators with Xenium Ranger `resegment --expansion-distance=0 --resegment-nuclei=true`, so cells here are **nuclei only**. The panel has 366 genes: the Xenium Human Brain panel (266 genes) plus a custom add-on of 100 genes for immune subtypes.

| Xenium run | Slides | Onboard Analysis | Xenium Ranger | Sections |
|---|---|---|---|---|
| `microgliavalidation` | 6799, 6801 | 1.4.0.7 | 1.6.0.7 | 1 AD, 5 control |
| `FreshMG_Xenium` | 6750, 6751 | 2.0.0.10 | 2.0.0.12 | 4 AD, 1 control |

## Caveats

- **Diagnosis is largely confounded with Xenium run.** Most AD sections are in one run and most control sections in the other (table above), and the runs used different software versions. Treat any AD vs control difference as exploratory.
- **Some donors have more than one section** (1495: `6750_Region2_1495`, `6799_Region3_1495`; 1496: `6799_Region2_1496`, `6801_Region3_1496`; 1498: `6801_Region1_1498`, `6801_Region2_1498`), so sections aren't independent samples.
- **Nuclei only, with few transcripts each.** Transcripts outside nuclei aren't assigned to a cell. In `6801_Region1_1498`, for example, the median nucleus has 38 transcripts and 23 genes, and 28% of transcripts fall inside a nucleus. The papers kept nuclei with at least 30 transcripts; these files keep them all.
- **Sections differ in how much grey and white matter they contain.** `6801_Region1_1498`, for example, is mostly white matter.
- **No per-cell cell-type labels were published** for these sections. The clusters included are Xenium's per-section defaults, not the papers' cell types.
- Neither paper reports an AD vs control comparison from these Xenium data.

## How to cite

If you use these files, please cite the original dataset and the papers that describe it:

- Kinrot SS. *Xenium data from 11 dorsolateral prefrontal cortex (DLPFC) tissue sections* (v0.1.1). Zenodo (2026). https://doi.org/10.5281/zenodo.23269973
- Lee D, Koutrouli M, Masse NY, Hoffman GE, Kinrot S, et al. Single-cell atlas of transcriptomic vulnerability across brain disorders. *Nature* 657, 988–1002 (2026). https://doi.org/10.1038/s41586-025-09573-z
- Lee D, Vicari JM, Porras C, Spencer C, Pjanic M, et al. Plasticity of human microglia and brain perivascular macrophages in aging and Alzheimer’s disease. *Nature Genetics* 58, 2152–2163 (2026). https://doi.org/10.1038/s41588-026-02716-6

`CITATION.cff` has the same references with full author lists.

## Licence

Everything in this repository is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (legal code in [LICENSE](LICENSE)), the licence of the original dataset. If you share these files or something made from them, credit the original creator as above, link to the licence, and say what you changed.

The files are provided as is, without warranties of any kind (Section 5 of the licence).
