# Release Processs
The repository utilizes three primary GitHub workflows to manage the release process:

1. `Conventional Commits Validation`: Ensures that all pull request titles adhere to the conventional commits format.
2. `Automated Release Management`: Uses the release-please action to generate version bumps and update release notes based on commit history.
3. `Publishing to PyPI`: Builds the package and publishes it to TestPyPI (with plans to move to the official PyPI registry) after a new release is created.


## Conventional Commits Validation
File: `conventional-commits.yml`
* Validates that pull request titles follow the conventional commits format.
* Ensures that commit messages indicate the type of change (major, minor, patch), which is essential for automated version bumping using Semantic Versioning.

### How prefixes of PR titles affect the semantic version
- Commits that start with `feat:` trigger a minor version bump.
- Commits that start with `fix:` trigger a patch version bump.
- Commits indicating a breaking change (e.g., through `BREAKING CHANGE:` or an exclamation mark like `feat!:`) trigger a major version bump.

## Automated Release Management
File: `release-please.yml`
The workflow uses the [release-please](https://github.com/googleapis/release-please-action) action configured for Python projects.
It analyzes commit messages (validated by the conventional commits check) and determines the new version.
It updates release-related files, such as `CHANGELOG.md`, will create a release pull request with changes to be included in the new versioin, and will automatically push a tag and create a release when the Release PR ([example](https://github.com/chanzuckerberg/cz-benchmarks/pull/79)) gets merged into `main`.
