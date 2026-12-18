# genomics_utilities

General-purpose genomics image that takes the **newest available versions** of its tools at build time (conda-forge / bioconda, mostly unpinned).

Built successfully on 2026-12-17 (the Dockerfile's own version checks pass). The tools have not yet been tested on real data.

## What's in it

Debian `stable-slim` + micromamba, used only at build time. At run time there is no activation: call the tools directly.

| Environment | Contents | How it is reached |
|---|---|---|
| `genomics` (first on `PATH`) | python, numpy, pandas, scipy, matplotlib, seaborn, biopython, pyyaml, pysam, pyfaidx, gffutils, pybedtools; samtools, bcftools, htslib (`bgzip`, `tabix`), bedtools, bedops, minimap2, gffread, seqkit, mummer4 | directly on `PATH` |
| `agat` | AGAT (large perl stack, kept separate to avoid solver conflicts) | wrapper scripts `/usr/local/bin/agat*` |
| `busco` | BUSCO | wrapper `/usr/local/bin/busco` |
| `quast` | QUAST (Python 3.11) | wrappers `/usr/local/bin/quast.py`, `metaquast.py` |

System packages: build-essential, gfortran, procps (needed by Nextflow), git, wget, curl, bzip2, unzip, less, pigz, gawk.

### Versions in the 2026-12-17 build

| Tool | Version |
|---|---|
| samtools / bcftools / htslib | 1.25 |
| bedtools | 2.31.1 |
| minimap2 | 2.31-r1302 |
| seqkit | 2.14.0 |
| BUSCO | 6.1.0 |
| QUAST | 5.3.0 |
| Python (genomics env) | 3.13.18 (pysam 0.24.1) |

### Version constraints

Only two tools are constrained; each is needed to get a working build:

- `busco>=6` and `quast>=5.3`: unconstrained, the solver silently picked ancient releases (BUSCO 3.0.2, which has no `busco` command; QUAST 4.6.3 on Python 2.7).
- `python=3.11` in the quast env only: QUAST 5.3 imports `distutils`, which Python 3.12 removed.

### Unpinned trade-off

A rebuild next month may give different versions, and a new release can break the solve or a tool. The build writes `/opt/software_versions.txt` listing every package in every env; check it after each rebuild and keep a copy with the `.sif`:

```
apptainer exec genomics_utilities_<date>.sif cat /opt/software_versions.txt
```

If a tool regressed, add a minimum version in the Dockerfile.

## Build, push, convert

Assumes an x86_64 build host. Tag with the build date; no `:latest`. In PowerShell, from this folder:

```
docker build -t bumproo/genomics_utilities:2026-12-17 . 2>&1 | Tee-Object build.log
docker push bumproo/genomics_utilities:2026-12-17
```

On the cluster:

```
apptainer pull genomics_utilities_2026-12-17.sif docker://bumproo/genomics_utilities:2026-12-17
```

The build ends with checks that fail it if a key tool is missing (samtools, bcftools, bgzip, tabix, minimap2, bedtools, gffread, seqkit, nucmer, AGAT, BUSCO, QUAST, and the Python imports pysam, pandas, Bio, gffutils, pyfaidx).

## Usage

```
apptainer exec --bind $PWD genomics_utilities_<date>.sif samtools flagstat aln.bam
apptainer exec --bind $PWD genomics_utilities_<date>.sif minimap2 -ax map-ont ref.fa reads.fq
apptainer exec --bind $PWD genomics_utilities_<date>.sif agat_convert_sp_gxf2gxf.pl -g in.gff -o out.gff
apptainer exec --bind $PWD genomics_utilities_<date>.sif quast.py -o quast_out assembly.fa
```

The default `CMD` is `python`.

### BUSCO notes

Untested expectations; the image is read-only under apptainer.

- Lineage datasets are **not** in the image. Download once where there is internet, then run offline. Lineage names change between dataset releases (e.g. `fungi_odb10` vs `fungi_odb12`); `busco --list-datasets` shows the current ones.

  ```
  apptainer exec genomics_utilities_<date>.sif busco --download fungi_odb10 --download_path /path/busco_downloads
  apptainer exec genomics_utilities_<date>.sif busco -i genome.fa -m genome -l fungi_odb10 --offline \
      --download_path /path/busco_downloads -o out_name --out_path /writable/dir -c 8
  ```

- Use a writable `--out_path`.
- Avoid `--augustus`: it needs a writable `AUGUSTUS_CONFIG_PATH` copy.

### QUAST notes

QUAST may try to fetch optional components on first use. If that fails inside the read-only image, run with the optional modules switched off.
