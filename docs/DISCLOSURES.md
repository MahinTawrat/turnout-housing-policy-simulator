# Disclosures

## AI-assisted code generation

The team used OpenAI Codex for research, implementation, documentation, review, and test development. The team is responsible for the model assumptions, code, interpretation, and verification of the results.

## Pretrained models, weights, and embeddings

The simulator calculates results from the published equations and data. It uses no pretrained models, weights, embeddings, or runtime AI service.

## External APIs and hosted services

GitHub hosts the source, website, workflows, code scanning, dependency alerts, and dependency graph. The optional Google Fonts requests use Source Sans 3 and Libre Caslon Display under the SIL Open Font License. Browsers use system fonts offline. Source refreshes retrieve public data from Census, HUD, BTS, and state agencies. The core build runs from the pinned inputs without an account, API key, paid service, or database. [Data sources and terms](DATA_PROVENANCE.md)

## Dependency licenses

The core rebuild uses Python's standard library. Browser interaction tests use Node built-ins. D3 7.9.0 uses the ISC license. The optional spatial rebuild uses pinned versions of PyShp, GeographicLib, and PyClipper. The dependency review includes the Unlicense terms for the transitive D3 component `robust-predicates`, the bundled Clipper license, font terms, and the terms for the hosted CodeQL tooling. [Dependency review](DEPENDENCIES.md) · [GitHub SPDX inventory](github-sbom.spdx.json)

## Generated or copied code

First-party Python and JavaScript use Apache-2.0. The repository includes a vendored copy of D3 and retains its upstream notice. Third-party components and data retain their own terms. [Project notices](../NOTICE) · [D3 notice](../src/web/licenses/D3_LICENSE.txt)
