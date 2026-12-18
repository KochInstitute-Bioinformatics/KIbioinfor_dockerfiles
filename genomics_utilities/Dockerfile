# genomics_utilities: genomics image that takes the NEWEST available versions of tools at build time.
# Built successfully on 2026-12-17 (the build's own version checks pass); tools not yet tested on real data.
#
# Approach: Debian base + micromamba as a build-time installer. Tools come from conda-forge/bioconda, mostly
# unpinned, so the solver picks the latest compatible release. Conda is only used while building; at run time
# you just use `apptainer exec genomics_utilities_<date>.sif <tool>`, with no activation.
#
# The only constraints, each needed to get a working build (see the comments at each install step):
#   busco>=6, quast>=5.3   unconstrained, the solver silently picked ancient releases (BUSCO 3.0.2, QUAST 4.6.3)
#   python=3.11 (quast env only)   QUAST 5.3 imports distutils, removed in Python 3.12
#
# Layout inside the image:
#   env "genomics" (first on PATH): python + data/Python packages, samtools, bcftools, htslib (bgzip, tabix),
#                                   bedtools, bedops, minimap2, gffread, seqkit, mummer4
#   env "agat":                     AGAT only (large perl stack; kept separate to avoid solver conflicts),
#                                   reached through wrapper scripts /usr/local/bin/agat*
#   env "busco" / "quast":          reached through wrapper scripts /usr/local/bin/{busco,quast.py,metaquast.py}
#
# Trade-off: a rebuild next month may give different versions. The build writes /opt/software_versions.txt, so after
# pulling run:  apptainer exec genomics_utilities_<date>.sif cat /opt/software_versions.txt   and keep that with the .sif.
# Unpinned also means a new release can break the solve or a tool, or (as above) make the solver quietly fall back
# to a very old release. Check the versions file after each rebuild; if a tool regressed, add a minimum version.
# Assumes an x86_64 build host.
#
# Build (PowerShell, from this folder; tag with the build date, no :latest), push, then pull on the cluster:
#   docker build -t bumproo/genomics_utilities:2026-12-17 . 2>&1 | Tee-Object build.log
#   docker push bumproo/genomics_utilities:2026-12-17
#   apptainer pull genomics_utilities_2026-12-17.sif docker://bumproo/genomics_utilities:2026-12-17

FROM debian:stable-slim

WORKDIR /app

# Minimal system packages. procps is needed by Nextflow; build-essential/gfortran are kept for compiling things by hand.
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gfortran \
    procps \
    git \
    wget \
    curl \
    ca-certificates \
    bzip2 \
    unzip \
    less \
    pigz \
    gawk \
    && rm -rf /var/lib/apt/lists/*

# micromamba (latest)
ENV MAMBA_ROOT_PREFIX=/opt/conda
RUN curl -Ls https://micro.mamba.pm/api/micromamba/linux-64/latest | tar -xj -C /usr/local/bin --strip-components=1 bin/micromamba

# Main tool environment
RUN micromamba create -y -n genomics --override-channels -c conda-forge -c bioconda \
      python \
      numpy pandas scipy matplotlib seaborn biopython pyyaml \
      pysam pyfaidx gffutils pybedtools \
      samtools bcftools htslib \
      bedtools bedops \
      minimap2 gffread seqkit mummer4 && \
    micromamba clean -a -y

# AGAT, BUSCO and QUAST each in their own environment.
# BUSCO and QUAST need a minimum version: unconstrained, the solver silently falls back to ancient releases
# (BUSCO 3.0.2, which has no `busco` command; QUAST 4.6.3 on Python 2.7) to satisfy the newest dependencies.
# QUAST 5.3 still imports distutils, which Python 3.12+ removed, so its env is held at Python 3.11.
RUN micromamba create -y -n agat  --override-channels -c conda-forge -c bioconda agat  && \
    micromamba create -y -n busco --override-channels -c conda-forge -c bioconda "busco>=6" && \
    micromamba create -y -n quast --override-channels -c conda-forge -c bioconda "quast>=5.3" "python=3.11" && \
    micromamba clean -a -y

# Wrappers for BUSCO and QUAST: put the env's bin first so their helper programs (hmmsearch, metaeuk, miniprot, ...)
# are found, without needing any activation at run time.
RUN for pair in busco:busco quast:quast.py quast:metaquast.py; do \
      env=${pair%%:*}; exe=${pair##*:}; \
      printf '#!/bin/sh\nPATH=/opt/conda/envs/%s/bin:$PATH exec /opt/conda/envs/%s/bin/%s "$@"\n' "$env" "$env" "$exe" > /usr/local/bin/$exe && \
      chmod +x /usr/local/bin/$exe; \
    done

# Same for every AGAT script: AGAT's scripts use `#!/usr/bin/env perl`, so without this they would pick up the
# genomics env's perl (which lacks the AGAT modules) and fail with "Can't locate AGAT/AGAT.pm".
RUN for f in /opt/conda/envs/agat/bin/agat*; do \
      exe=$(basename "$f"); \
      printf '#!/bin/sh\nPATH=/opt/conda/envs/agat/bin:$PATH exec /opt/conda/envs/agat/bin/%s "$@"\n' "$exe" > /usr/local/bin/$exe && \
      chmod +x /usr/local/bin/$exe; \
    done

# genomics env first on PATH; AGAT, BUSCO and QUAST are reached only through the wrappers in /usr/local/bin
ENV PATH="/opt/conda/envs/genomics/bin:${PATH}"

# Record what was installed, and fail the build if a key tool is missing
RUN { for e in genomics agat busco quast; do echo "## env: $e"; micromamba list -n $e; done; } > /opt/software_versions.txt && \
    samtools --version | head -1 && bcftools --version | head -1 && bgzip --version | head -1 && \
    tabix --version | head -1 && minimap2 --version && bedtools --version && \
    gffread --version && seqkit version && nucmer --version && agat_convert_sp_gxf2gxf.pl --help > /dev/null && \
    busco --version && quast.py --version && \
    python -c "import pysam, pandas, Bio, gffutils, pyfaidx; print('python', __import__('sys').version.split()[0], 'pysam', pysam.__version__)"

CMD ["python"]

# Run-time notes (the image is read-only under apptainer; untested expectations, not verified):
#  - BUSCO: lineage datasets are NOT in the image. Download once where there is internet, then run offline.
#    Lineage names change between dataset releases (e.g. fungi_odb10 vs fungi_odb12); `busco --list-datasets`
#    shows the current ones. Example:
#      apptainer exec genomics_utilities_<date>.sif busco --download fungi_odb10 --download_path /path/busco_downloads
#      apptainer exec genomics_utilities_<date>.sif busco -i genome.fa -m genome -l fungi_odb10 --offline \
#          --download_path /path/busco_downloads -o out_name --out_path /writable/dir -c 8
#    Use a writable --out_path. Avoid --augustus: it needs a writable AUGUSTUS_CONFIG_PATH copy.
#  - QUAST may try to fetch optional components on first use; if it fails inside the read-only image, run
#    with the optional modules switched off.
