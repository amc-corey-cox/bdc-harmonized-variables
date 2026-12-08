# BDC Harmonized Variables

LinkML-Map transformation specifications for BDC harmonized variables.

## Overview

This repository contains transformation specification (trans-spec) YAML files across 11 cohorts, used by [dm-bip](https://github.com/linkml/dm-bip) to harmonize phenotypic variables from dbGaP studies into a common data model.

Upstream curation happens in [RTIInternational/NHLBI-BDC-DMC-HV](https://github.com/RTIInternational/NHLBI-BDC-DMC-HV). This repo adds a versioned directory structure and release tags, and serves as the release gate for the pipeline. The spec files are copied from upstream unchanged.

## Structure

```
trans_specs/<COHORT>/<COHORT-version>/*.yaml
```

Each cohort directory contains one or more data version subdirectories named `<COHORT>-<version>`. The cohort prefix ensures directories are self-describing even when extracted in isolation (e.g., tar archives). Each version corresponds to the dbGaP dataset version the trans-specs target.

## Data Versions

| Cohort | phs | BDC Version | Directory | Files |
|--------|-----|-------------|-----------|-------|
| ARIC | phs000280 | v8 | `ARIC/ARIC-v8/` | 100 |
| CARDIA | phs000285 | v3 | `CARDIA/CARDIA-v3/` | 85 |
| CHS | phs000287 | v7 | `CHS/CHS-v7/` | 85 |
| COPDGene | phs000179 | v7 | `COPDGene/COPDGene-v7/` | 52 |
| FHS | phs000007 | v35 | `FHS/FHS-v35/` | 111 |
| HCHS/SOL | phs000810 | v2 | `HCHS/HCHS-v2/` | 78 |
| JHS | phs000286 | v7 | `JHS/JHS-v7/` | 86 |
| LTRC | phs001662 | v4 | `LTRC/LTRC-v4/` | 20 |
| MESA | phs000209 | v13 | `MESA/MESA-v13/` | 119 |
| SPIROMICS | phs001119 | v1 | `SPIROMICS/SPIROMICS-v1/` | 24 |
| WHI | phs000200 | v12 | `WHI/WHI-v12/` | 73 |

## Upstream Source

Trans-specs are sourced from the `<COHORT>-ingest/` directories in [RTIInternational/NHLBI-BDC-DMC-HV](https://github.com/RTIInternational/NHLBI-BDC-DMC-HV) (`priority_variables_transform/`). These directories are the single source of truth. `scripts/diff_upstream.sh` reports any difference between this repo and upstream.

## Versioning

This repo uses [CalVer](https://calver.org/) with the format `YYYY.MM-N` (e.g., `2026.03-1`). The `YYYY.MM` portion is the date of the release content and `-N` is a sequence number for multiple releases within the same month. Tags are applied to validated releases on `main`.

Release candidates use the suffix `-rcN` (e.g., `2026.03-2-rc1`) for testing against dependent repos. RC tags are transient and deleted once the final tag is created.

## Validation

```bash
uv run python validate_trans_specs.py
```

CI runs validation on every push and PR to `main`.
