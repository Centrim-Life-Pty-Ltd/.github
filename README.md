# Centrim Life — default community health files

This repository holds the organisation-wide defaults for [Centrim Life](https://centrimlife.com.au) repositories on GitHub.

GitHub automatically uses these files in any repository in the organisation that does not have its own version:

| File | Purpose |
| --- | --- |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute: branching, commits, pull requests |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Expected behaviour for everyone who takes part |
| [`SECURITY.md`](SECURITY.md) | How to report a security vulnerability |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Bug report and feature request forms |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Pull request checklist |
| [`workflow-templates/`](workflow-templates) | Starter GitHub Actions workflows (Actions → New workflow) |
| [`.github/workflows/`](.github/workflows) | Reusable workflows that other repositories can call |

To override a default, add a file with the same name to the individual repository.

> This repository is public so that GitHub can apply these defaults. It must not contain internal information, credentials or customer data.
