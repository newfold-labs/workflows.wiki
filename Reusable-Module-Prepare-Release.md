
## reusable-module-prep-release.yml

This reusable workflow is used in modules to prepare a release.


It does the following:
- Bumps the version as specified in the input
- Prepares build artifacts
- Creates a release branch
- Commits the changes
- Creates a pull request to the main branch

## Inputs

- module repo: the module repo.
- module-branch: the module repo branch to start from when creating the release branch/PR
- level: the type of release: patch, minor, and major releases are supported (semver style versioning, thus in version `x.y.z`, `z` is the patch, `y` is a minor release and `x` is a major release.
- json-file: this refers to the `package.json` file. This input may be removed once confirmed the file is the same in every module.
- php-file: This would define a PHP file (relative to the repo root) that contains a PHP version constant that also needs to be updated.


## post-set-version command
The module can define a custom node command in the scripts section of the package.json file. This will be run before performing hte build and i18n commands that are expected, but optional. This is a useful place to clear out previous build files if needed.
