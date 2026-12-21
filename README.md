# Housing Policy Impact Simulator

Minnesota authorized 20,947 privately owned housing units in 2025. If that pace continued, Minnesota would authorize 104,735 units over five years. How much additional housing might a change in state policy allow? The simulator asks that question for all 50 states and the District of Columbia, with county detail for 3,144 counties and county equivalents.

[Open the simulator in Minnesota](https://mahintawrat.github.io/turnout-housing-policy-simulator/#s=MN) · [Model & Assumptions Overview](docs/MODEL_AND_ASSUMPTIONS.md) · [Policy Scenario Comparison (PDF)](docs/POLICY_SCENARIO_COMPARISON.pdf) · [Slide Deck (PDF)](docs/SLIDE_DECK.pdf)

## What this tool does

Choose the United States, a state, or a county. Compare a 2026–2030 current-rules permit baseline with five separate reforms covering accessory dwelling units (ADUs), missing middle housing, transit-oriented density, parking minimum reductions, and development fee reductions. Switch between Low, Default, and High response assumptions to see which conclusions depend on the inputs.

The 2025 Census Building Permits Survey sets the five-year baseline. The ADU and missing middle scenarios use a separate count of existing detached homes from the American Community Survey to estimate how many properties could add housing.

**Results** shows the selected scenario. **How It Works** traces its calculation. **Impact Comparison** compares the reforms. **Data & Sources** provides the evidence and downloads. The Minnesota comparison ranks possible additions under each policy. Actual construction, rents, and affordability depend on local conditions. Several reforms can affect the same project, so each should be compared separately with the baseline.

## Command contract

Run these commands from the repository root with Python 3.12 or newer and Node.js 22 or newer. Use a Python virtual environment for the spatial dependencies. The core build runs on the included processed inputs using Python's standard library.

| Step | Command | What it does |
| --- | --- | --- |
| Setup | `python -m pip install -r requirements-spatial.txt` | Installs the three packages for the full spatial tests and source reconstruction. |
| Build | `python scripts/build.py` | Rebuilds the model and static site in `dist/`. |
| Run | `python -m http.server 8765 --bind 127.0.0.1 --directory dist` | Serves the site at [localhost:8765](http://127.0.0.1:8765/). |
| Test core logic | `python -m unittest discover -s tests -p "test_*.py" -v` | Runs the Python test suite. |
| Test the built tool | `node tests/test_tool.cjs` | Checks calculations, controls, charts, and geography selection after the build. |
| Verify the release | `python scripts/verify.py` | Checks built files, local links, and geographic coverage. |

After the build and both sets of checks, `python scripts/package.py` creates `build/The_Turnout_Hostinger.zip`. Extract its contents into the host's `public_html` directory. The site loads from `index.html`.

## Data

The default build uses the pinned official-source reconstruction. To download the source data, clean them, and rebuild the site, run `python scripts/refresh.py` after setup. Raw downloads require several gigabytes locally. Reproduce the earlier reference version with `python scripts/build.py --mode frozen`. Transit results differ between the two versions. The current build preserves missing transit results for Suffolk County, New York State, and the United States because Census withheld 14 tract observations.

[Data setup and downloads](data/README.md) · [Data Provenance](docs/DATA_PROVENANCE.md) · [Release notes](docs/RELEASE_NOTES.md)

## Documentation

| Document | What to look for |
| --- | --- |
| [Model & Assumptions Overview](docs/MODEL_AND_ASSUMPTIONS.md) | Baseline, data preparation, policy equations, sensitivity, and limits. |
| [Policy Scenario Comparison](docs/POLICY_SCENARIO_COMPARISON.pdf) | Four-page brief on the five Minnesota reforms, the assumptions that matter most, and the limits of the estimates. |
| [Slide Deck](docs/SLIDE_DECK.pdf) | 29 slides. Slide 14 compares all five reforms under Low, Default, and High assumptions. |
| [Data Provenance](docs/DATA_PROVENANCE.md) | Dataset versions, terms, cleaning decisions, and coverage. |
| [Disclosures](docs/DISCLOSURES.md) | Development tools, hosted services, third-party components, and data terms. |
| [Presentation Guide](docs/PRESENTATION_GUIDE.md) | How to reproduce the Minnesota results on slide 14. |
| [Submission Checklist](SUBMISSION_CHECKLIST.md) | Materials and checks for the version entered in Hack HQ. |

## License

First-party code uses [Apache License 2.0](LICENSE). Data and third-party software retain their respective terms. [Notices](NOTICE) · [Dependency review](docs/DEPENDENCIES.md) · [Software bill of materials](docs/github-sbom.spdx.json)

## Team

**Housing Support** — Mahin Rahman Tawrat (team lead and simulator development) and Kelly Lemke (Minnesota policy analysis and presentation).
