# Repository Setup Guide

1. Confirm that the submission repository is public. In the repository's security settings, check secret scanning, push protection, Dependabot alerts, and private vulnerability reporting.
2. In GitHub Actions, open the **Rebuild and verify** and **CodeQL** runs for the submission commit. The repository uses an advanced CodeQL workflow for Python and JavaScript. Check the Security tab for unresolved alerts separately.
3. Under **Insights → Dependency graph**, export the software bill of materials after any dependency change. Reconcile it with the dependency review and retain the notices for vendored components.
4. Test the release from the commands in the README. Check that both required written documents open at the commit SHA entered in Hack HQ.

[Command contract](../README.md#command-contract) · [Security record](SECURITY.md) · [Official setup guide](https://github.com/theturnout/housing-challenge-starter-template/blob/main/docs/REPO_SETUP_GUIDE.md)
