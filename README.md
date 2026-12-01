# SBCI dataset release: HCP Young Adult continuous connectomes

This folder documents the dataset we are releasing with the SBCI toolbox. The data
themselves live on UNC Dataverse (85.1 GB); nothing here is a copy of them.

Summary compiled on 2026-11-17 from the Dataverse record (version 1.0) and the
`README.md`, `PROCESSING.md`, `DATA_USE.txt`, `ARCHIVES.tsv`, `subjects.csv` and
`SHA256SUMS` files deposited with it. Those files are authoritative if this one disagrees.

## Record

| | |
| --- | --- |
| Title | Continuous structural and functional connectomes of 946 HCP Young Adult subjects on the fsaverage ico4 cortical grid |
| DOI | [10.15139/S3/NDAJYX](https://doi.org/10.15139/S3/NDAJYX) |
| Landing page | <https://dataverse.unc.edu/dataset.xhtml?persistentId=doi:10.15139/S3/NDAJYX> |
| Repository | UNC Dataverse |
| Authors | Zhengwu Zhang, Yang Xiang (University of North Carolina at Chapel Hill) |
| Depositor | Yang Xiang |
| Published | 2026-10-15, version 1.0 |
| Terms | WU-Minn HCP Consortium Open Access Data Use Terms (no separate license) |
| Software | [sbci](https://github.com/sbci-brain/SBCI_Toolbox_Python) Python package, format version 0.1.0-draft |

## What it contains

Two files per subject for 946 subjects of the HCP 1200 Subjects release, both on the
fsaverage ico4 grid: 5,124 vertices, 2,562 per hemisphere, left first. Of these, 4,685
are cortex and 439 are medial wall, where every value is zero.

| File | Holds | Total size |
| --- | --- | --- |
| `sc/sub-NNNNNN_sc.h5` | Structural connectome: streamline density between every pair of grid vertices, smoothed on the sphere, plus the endpoints of every streamline | 47.2 GB |
| `fc/sub-NNNNNN_fc.h5` | Functional connectome: Pearson correlation of the HCP's cleaned resting-state time series between every pair of grid vertices | 37.9 GB |

That is 1,892 HDF5 files, packed into 40 uncompressed tar archives (the HDF5 files are
compressed inside).

## Files on Dataverse

46 files in all: 40 archives and 6 documentation files.

| File | Size | Purpose |
| --- | --- | --- |
| `sc_tutorial.tar`, `fc_tutorial.tar` | 0.56 GB, 0.44 GB | The 11 subjects of the sbci tutorial, downloadable without the rest |
| `sc_01.tar` to `sc_19.tar` | 2.4 to 2.5 GB each | SC for the other 935 subjects, 49 or 50 per archive |
| `fc_01.tar` to `fc_19.tar` | 1.96 to 2.0 GB each | FC for the same subjects; `fc_NN.tar` matches `sc_NN.tar` |
| `README.md` | 6 KB | Description, file format, how to read and cite |
| `PROCESSING.md` | 4 KB | How the SC and FC files were made |
| `DATA_USE.txt` | 2 KB | Terms of use and the HCP acknowledgment wording |
| `ARCHIVES.tsv` | 33 KB | Each archive's subjects, size and checksums |
| `subjects.csv` | 18 KB | Each subject's sex and HCP age band (open-access fields only) |
| `SHA256SUMS` | 166 KB | Checksum of every archive and every HDF5 file |

Tutorial subjects: sub-100307, sub-103010, sub-108121, sub-116221, sub-137431,
sub-157336, sub-165941, sub-212116, sub-386250, sub-679770, sub-729557.

## HDF5 layout

| Dataset | Type | Holds |
| --- | --- | --- |
| `connectivity` | float32, 13,125,126 values | Strict upper triangle of the symmetric 5,124 x 5,124 matrix, row by row; the diagonal is not stored |
| `area` | float64, 5,124 | Vertex areas in fsaverage vertices (sum 327,684); the weights of the grid's inner product |
| `mask` | bool, 5,124 | True on cortex, false on the medial wall |
| `metadata` | JSON string | Grid, processing and provenance |
| `endpoints/` (SC only) | one row per streamline | For each end: grid vertex, triangle on the ico4 sphere, and barycentric coordinates |

## How the files were made

Structural connectivity:

1. Streamlines come from the lab's run of the SBCI pipeline (Cole et al., 2021) on HCP
   diffusion MRI, the run used for ENCORE (Cole et al., 2026). Ends are snapped to the
   white-matter surface. A subject has 599,553 to 1,071,113 streamlines (median 823,732).
2. Each end is placed on the subject's FreeSurfer-registered sphere and so on the ico4 grid.
3. Endpoint pairs are smoothed with the spherical heat kernel at bandwidth 0.005, the
   medial wall is zeroed, and the density is normalized to unit mass. Because endpoints
   are stored, the density can be re-smoothed with another kernel.

Functional connectivity:

1. Time series are the HCP's ICA-FIX-cleaned resting-state runs on the 32k fs_LR mesh
   (MSMSulc). All available runs are used: 4 runs for 916 subjects, 3 for 8, 2 for 21,
   1 for 1.
2. Each 32k vertex is carried to the grid through the same registration as the SC endpoints.
3. Per run, the global signal, a constant and a linear trend are regressed out. No
   band-pass filter.
4. Series are averaged within each grid vertex's cell, z-scored per run, concatenated,
   and correlated.

Built by `tools/build_hcp_cohort.py` (SC) and `tools/build_hcp_fc.py` (FC) in the sbci
repository; every file was checked with `sbci.validate` before deposit.

## Getting the data

The landing page works in a browser. For scripts, use the Dataverse API (the HTML page
is behind bot protection and rejects non-browser clients):

```bash
# metadata and file list (file ids are in the JSON)
curl -L 'https://dataverse.unc.edu/api/datasets/:persistentId/?persistentId=doi:10.15139/S3/NDAJYX'

# one file by id, for example README.md (id 7564042)
curl -L -o README.md 'https://dataverse.unc.edu/api/access/datafile/7564042'
```

File ids: documentation 7564042 to 7564047; `sc_tutorial.tar` 7564048; `sc_01.tar` to
`sc_19.tar` 7564049 to 7564067; `fc_tutorial.tar` 7564068; `fc_01.tar` to `fc_19.tar`
7564069 to 7564087.

On this Mac, use `/usr/bin/curl`: the Anaconda `curl` fails on this site with a
certificate error.

Then extract and verify:

```bash
tar -xf sc_tutorial.tar                          # writes sc/sub-*_sc.h5
shasum -a 256 -c SHA256SUMS --ignore-missing     # macOS; sha256sum on Linux
grep sub-100307 ARCHIVES.tsv                     # which archives hold a subject
```

## Reading the files

The package now lives at
[sbci-brain/SBCI_Toolbox_Python](https://github.com/sbci-brain/SBCI_Toolbox_Python)
(links here updated on 2026-11-23). The `README.md` deposited on Dataverse still names its
earlier location, `github.com/xya2001/SBCI`, pinned to commit
`53eacc074686cff6a6de82ec6b3ffe58f4557fc6`. That commit is not in the history of the new
repository; on 2026-11-23 it was still reachable at the earlier location.

```python
# pip install "sbci @ git+https://github.com/sbci-brain/SBCI_Toolbox_Python.git"
import sbci

sc = sbci.load("sc/sub-100307_sc.h5")
fc = sbci.load("fc/sub-100307_fc.h5")
sc.dense()  # the 5,124 x 5,124 matrix
```

Without sbci:

```python
import h5py
from scipy.spatial.distance import squareform

with h5py.File("fc/sub-100307_fc.h5") as f:
    matrix = squareform(f["connectivity"][()])  # diagonal left zero
```

## Terms of use

The files are derived from HCP data and redistributed under the
[WU-Minn HCP Consortium Open Access Data Use Terms](https://www.humanconnectome.org/study/hcp-young-adult/document/wu-minn-hcp-consortium-open-access-data-use-terms).
Downloading means accepting them. In particular:

- do not attempt to identify or contact any subject;
- redistribute the files, or anything derived from them, only under the same terms;
- acknowledge the HCP in any public presentation, with the wording in `DATA_USE.txt`:

  > Data were provided [in part] by the Human Connectome Project, WU-Minn Consortium
  > (Principal Investigators: David Van Essen and Kamil Ugurbil; 1U54MH091657) funded by
  > the 16 NIH Institutes and Centers that support the NIH Blueprint for Neuroscience
  > Research; and by the McDonnell Center for Systems Neuroscience at Washington University.

## Citing

Cite the dataset by its DOI, and:

- Cole, M., Murray, K., St-Onge, E., Risk, B., Zhong, J., Schifitto, G., Descoteaux, M., &
  Zhang, Z. (2021). Surface-Based Connectivity Integration: An atlas-free approach to
  jointly study functional and structural connectivity. *Human Brain Mapping*, 42(11),
  3481-3499. <https://doi.org/10.1002/hbm.25447>
- Cole, M. R., Xiang, Y., Consagra, W., Srivastava, A., Qiu, X., & Zhang, Z. (2026). ENCORE:
  Fast geometric framework for aligning brain structural connectivity on cortical
  manifolds. *Medical Image Analysis*, 114, 104242.
  <https://doi.org/10.1016/j.media.2026.104242>
- Van Essen, D. C., et al. (2013). The WU-Minn Human Connectome Project: An overview.
  *NeuroImage*, 80, 62-79. <https://doi.org/10.1016/j.neuroimage.2013.05.041>
- Glasser, M. F., et al. (2013). The minimal preprocessing pipelines for the Human
  Connectome Project. *NeuroImage*, 80, 105-124.
  <https://doi.org/10.1016/j.neuroimage.2013.04.127>
