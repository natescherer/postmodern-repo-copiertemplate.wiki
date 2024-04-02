This page is being written to track tools that have been tested and rejected for use in the Postmodern ecosystem, along with the date last reviewed and the problems that existed with the specific tool.

## General

* **Cookiecutter** 2024/04: Popular, but lacks robust updating features without adding on Cruft, which lags behind Cookiecutter in implementing new features.

## Releasing

* **semantic-release** 2024/04: Devs rather strongly choose to not support 0.x.x versions, suggesting to start at 1.0.0 with prerelease tags. Unfortunately, Copier uses PEP440 for version comparisons, and PEP440 and SemVer prerelease tags are incompatible. Also, I like the idea of pre-prod development being in the 0.x.x numbers.
* **release-please** 2024/04: Seems nice, but only compatible with GitHub and I'd rather use one tool to support all types of CI systems.
