# Image for long-read isoform / annotation work (ONT cDNA, K. phaffii annotation update).
# Not built or tested when written. Tool versions are not pinned: after the first successful build,
# record the versions printed by the final RUN step and pin them for reproducibility.
#
# Layout: pychopper and IsoQuant each get their own conda env (their Python/dependency pins are the
# most likely to conflict with each other and with the rest), and their executables are linked into
# /usr/local/bin so plain `apptainer exec image.sif pychopper ...` works.

FROM condaforge/miniforge3:latest

WORKDIR /data

# Main env: aligners, assembly, annotation utilities
RUN mamba install -y -n base -c conda-forge -c bioconda \
        minimap2 \
        samtools \
        bedtools \
        stringtie \
        gffcompare \
        gffread \
        seqkit \
        transdecoder \
        agat \
        pigz \
    && mamba clean -afy

# pychopper (cDNA primer finding, orientation, trimming) in its own env
RUN mamba create -y -n pychopper -c conda-forge -c bioconda pychopper \
    && mamba clean -afy \
    && for t in pychopper cdna_classifier.py; do \
         if [ -x /opt/conda/envs/pychopper/bin/$t ]; then ln -s /opt/conda/envs/pychopper/bin/$t /usr/local/bin/$t; fi; \
       done

# IsoQuant (long-read transcript discovery / quantification) in its own env
RUN mamba create -y -n isoquant -c conda-forge -c bioconda isoquant \
    && mamba clean -afy \
    && for t in isoquant.py; do \
         if [ -x /opt/conda/envs/isoquant/bin/$t ]; then ln -s /opt/conda/envs/isoquant/bin/$t /usr/local/bin/$t; fi; \
       done

# Essential tools fail the build if missing; optional ones are only reported
RUN for t in minimap2 paftools.js samtools bedtools stringtie gffcompare gffread seqkit pychopper isoquant.py; do \
      command -v $t >/dev/null || { echo "MISSING (essential): $t"; missing=1; }; \
    done; \
    for t in TransDecoder.LongOrfs TransDecoder.Predict agat; do \
      command -v $t >/dev/null || echo "MISSING (optional): $t"; \
    done; \
    echo "--- transdecoder/agat files on PATH:"; ls /opt/conda/bin | grep -i -E 'transdecoder|agat' | head -20; \
    echo "--- versions:"; \
    (minimap2 --version; samtools --version | head -1; stringtie --version; \
     gffcompare --version 2>&1 | head -1; gffread --version; seqkit version; \
     isoquant.py --version; pychopper -h 2>&1 | head -3) || true; \
    [ -z "$missing" ]

CMD ["bash"]
