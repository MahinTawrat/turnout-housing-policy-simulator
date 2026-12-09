# Data

## How to obtain the data

Run `python scripts/build.py` from the repository root to reproduce the current site from the pinned, processed inputs in `data/release/`. The earlier comparison inputs and regression fixtures are in `data/snapshot/`.

To rebuild from agency sources, install `requirements-spatial.txt` in a Python virtual environment and run `python scripts/refresh.py`. Downloads go into the ignored `data/raw/` cache. Generated inputs and reports go to `data/generated/official/`. Allow several gigabytes of space. For acquisition alone, run `python scripts/acquire.py --group all`.

The refresh reuses verified cached inputs. Use `--refresh-sources` when intentionally accepting a revised upstream source. Use a new output directory if the spatial input version changes. [Reconstruction details](../docs/DATA.md)

## Provenance

The inventory lists sources, editions, access dates, licenses, transformations, and limitations. [Data sources](DATA_SOURCES.md) · [Data Provenance](../docs/DATA_PROVENANCE.md)
