# Python image for the scCODA / tascCODA step of 05_composition (05b_sccoda.py) and the small helper scripts (05a_build_cell_tables.py).
#
# Why this image exists: envs/pertpy was built by Vincent and pip reused packages from his ~/.local, so anndata, h5py and others
# were never installed into the project environment (the install log shows "Requirement already satisfied ... /home/vbutty/.local").
# This image installs everything itself. Versions below are the ones recorded in envs_pertpy_install.log (2026-12-08).
#
# Build and test (on the PC; date tag only, no :latest):
#   docker build -t bumproo/pertpy-sccoda:20261218 docker/pertpy
#   docker run --rm bumproo/pertpy-sccoda:20261218 python -c "import anndata, pertpy, ete4, toytree; from importlib.metadata import version; print(version('pertpy'))"
#   docker push bumproo/pertpy-sccoda:20261218
# On the cluster (see docker/pertpy/README.md):
#   apptainer pull pertpy-sccoda_20261218.sif docker://bumproo/pertpy-sccoda:20261218

# ---- Stage 1: build the virtualenv. The compiler stays in this stage and is not copied to the final image. ----
FROM python:3.12-slim AS builder

# ete4 (needed by tascCODA) has no wheel for every platform and compiles with Cython.
RUN apt-get update \
 && apt-get install -y --no-install-recommends build-essential ca-certificates \
 && rm -rf /var/lib/apt/lists/*

ENV PIP_NO_CACHE_DIR=1 \
    PYTHONNOUSERSITE=1
RUN python -m venv /opt/venv
ENV PATH=/opt/venv/bin:$PATH

RUN pip install --upgrade pip

# One resolver run for everything, so the pins below cannot be silently changed by a later install step.
# Core stack and script imports first, then scCODA / tascCODA (pertpy 1.4.0). The `tcoda` extra is installed by name, without PyQt6:
# PyQt6 fails to build without Qt (qmake) and is only used for ete4's GUI, which these scripts never open.
# pertpy's own pins decide any version not listed here.
RUN pip install \
    numpy==2.5.5 \
    pandas==2.3.3 \
    scipy==1.18.1 \
    h5py==3.15.1 \
    anndata==0.12.10 \
    mudata==0.4.2 \
    scanpy==1.12.6 \
    scikit-learn==1.9.1 \
    statsmodels==0.14.6 \
    matplotlib==3.11.2 \
    seaborn==0.13.2 \
    pertpy==1.4.0 \
    jax==0.12.1 \
    jaxlib==0.12.1 \
    numpyro==0.22.0 \
    arviz==1.3.0 \
    ete4==4.4.0 \
    toytree==3.0.11 \
    toyplot==2.1.0

# ---- Stage 2: runtime image, no compiler or apt lists ----
FROM python:3.12-slim

COPY --from=builder /opt/venv /opt/venv

# Never read packages from the host user's ~/.local (this is the problem that broke the project env), keep caches out of $HOME
# (apptainer mounts the host HOME), and run JAX on the CPU.
ENV PATH=/opt/venv/bin:$PATH \
    PYTHONNOUSERSITE=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    MPLCONFIGDIR=/tmp/matplotlib \
    NUMBA_CACHE_DIR=/tmp/numba \
    JAX_PLATFORMS=cpu

# Fail the build now, not on the cluster, if the imports the scripts use are broken or JAX cannot start its CPU backend.
RUN python -c "import numpy, pandas, scipy, h5py, anndata, mudata, scanpy, jax, numpyro, arviz, ete4, toytree, toyplot, pertpy as pt; \
from importlib.metadata import version; print('pertpy', version('pertpy')); print('anndata', anndata.__version__); print('numpyro', numpyro.__version__); \
print('jax backend', jax.default_backend(), float(jax.numpy.ones(2).sum())); \
pt.tl.Sccoda(); pt.tl.Tasccoda(); print('Sccoda and Tasccoda classes load')"

# Record the full resolved set inside the image for later reference (docker run --rm <image> cat /opt/requirements.lock).
RUN pip freeze > /opt/requirements.lock

WORKDIR /work
CMD ["python"]
