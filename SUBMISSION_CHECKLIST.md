# Submission Checklist

The team leader submits one entry in Hack HQ. Use the same commit for the source code, the documents below, and the slide deck link.

## Eligibility checks

- [ ] Run the documented setup, build, and test commands on a clean checkout of the submission commit.
- [ ] Confirm that the repository is public, the approved license and third-party notices are present, and the software inventory covers the submitted dependencies.
- [ ] Confirm secret scanning is enabled and there are zero unresolved secret alerts. Confirm Dependabot alerts and CodeQL are enabled. Fix or individually justify outstanding high or critical findings.

[Command contract](README.md#command-contract) · [Repository setup guide](docs/REPO_SETUP_GUIDE.md)

## Deliverables

| Item | Location or final action |
| --- | --- |
| Working simulator and public source | [Live tool](https://mahintawrat.github.io/turnout-housing-policy-simulator/) and this repository. |
| Model & Assumptions Overview | [Open overview](docs/MODEL_AND_ASSUMPTIONS.md). Maximum 25 single-spaced pages. |
| Policy Scenario Comparison | [Open the four-page Minnesota brief](docs/POLICY_SCENARIO_COMPARISON.pdf). Judges can also find it through the README. |
| Slide deck | [Open the 29-slide PDF](docs/SLIDE_DECK.pdf). Enter the link to this file at the submitted commit in Hack HQ. |
| Demo video | Enter the unlisted YouTube link in the Demo Video field. Check that it plays without signing in and runs no longer than five minutes. |
| Supporting records | [Data provenance](docs/DATA_PROVENANCE.md), [disclosures](docs/DISCLOSURES.md), and [software bill of materials](docs/github-sbom.spdx.json). |

## Final entry

- [ ] Enter the project name, description, registered team members, states modeled, baseline and benchmark scenarios, and public repository URL.
- [ ] Copy the full Git commit SHA after committing the final materials. Open both documents at that commit and test the deck, video, and live-tool links while signed out.
- [ ] If the repository changes before the deadline, update the SHA in the entry.

[Official challenge rules](https://housingchallenge.turnout.rocks/rules.html) · [Organizer's submission checklist](https://github.com/theturnout/housing-challenge-starter-template/blob/main/SUBMISSION_CHECKLIST.md)
