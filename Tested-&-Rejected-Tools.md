# General

* **Cookiecutter**: Popular, but lacks robust updating features without adding on Cruft, which lags behind Cookiecutter in implementing new features.

# Releasing

* **semantic-release**: Devs rather strongly choose to not support 0.x.x versions, suggesting to start at 1.0.0 with prerelease tags. Unfortunately, Copier uses PEP440 for version comparisons, and PEP440 and SemVer prerelease tags are incompatible. Also, I like the idea of pre-prod development being in the 0.x.x numbers.
* **release-please**: Seems nice, but only compatible with GitHub and I'd rather use one tool to support all types of CI systems.
