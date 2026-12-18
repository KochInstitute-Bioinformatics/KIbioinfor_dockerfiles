# pertpy / scCODA image

Replaces `envs/pertpy` for the scCODA / tascCODA step. That environment lacks `anndata`, `h5py` and others (its pip install reused
Vincent's `~/.local`, see `envs_pertpy_install.log`).

Not built or tested yet (written 2026-12-17). Package versions are the ones in the install log; the Dockerfile's final check
(`RUN python -c ...`) fails the build if the imports, the JAX CPU backend, or the `Sccoda` / `Tasccoda` classes do not load.

The Dockerfile is a two-stage build: all packages are installed in one `pip install` into a virtualenv (`/opt/venv`) in a builder stage
that has the compiler, and only the virtualenv is copied into the final image, so `build-essential` is not shipped.

## Build, push, convert

Date tags only (no `:latest`). Build on the PC, push to `bumproo`, pull with Apptainer on the cluster. Replace `20261218` with the build date.

```bash
# on the PC, from the project root
docker build -t bumproo/pertpy-sccoda:20261218 docker/pertpy
docker run --rm bumproo/pertpy-sccoda:20261218 cat /opt/requirements.lock | head      # what was actually resolved
docker push bumproo/pertpy-sccoda:20261218

# on the cluster
apptainer pull pertpy-sccoda_20261218.sif docker://bumproo/pertpy-sccoda:20261218
```

Put the `.sif` somewhere shared, for example the project root (`pertpy-sccoda_20261218.sif`); it is not tracked by git (check `.gitignore`).

## Run the scripts with it

From the project root:

```bash
apptainer exec --bind $PWD pertpy-sccoda_20261218.sif python analysis/05a_build_cell_tables.py
apptainer exec --bind $PWD pertpy-sccoda_20261218.sif python analysis/05b_sccoda.py quick     # short test (prints one result, writes no table)
apptainer exec --bind $PWD pertpy-sccoda_20261218.sif python analysis/05b_sccoda.py            # full run (slow); writes 05_sccoda_reference_sensitivity.csv
```

Add `--cleanenv` if host environment variables interfere. The image sets `PYTHONNOUSERSITE=1` so host `~/.local` packages are ignored.

## Using it from `05_composition.Rmd`

`run_python()` in `05_composition.Rmd` currently calls `envs/pertpy/bin/python`. To use the image it must call
`apptainer exec --bind <project> <sif> python <script>` instead. Whether `apptainer` can be started from inside the RStudio container
is not known; if it cannot, run the two scripts from the shell as above and knit the Rmd afterwards. `05b_sccoda.py` writes
`05_sccoda_input.md5` itself, so the Rmd skips the slow step when that stamp matches the current input tables.
