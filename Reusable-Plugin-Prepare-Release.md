# reusable-plougin-prep-release.yml

This reusable workflow is used in plugins to prep a release.

It does the following:
- Check out the plugin repo at the source-branch (typically develop, but could be a hotfix branch)
- Set up PHP and Node.js
- Validate composer
- Install PHP and Node dependencies
- Get the latest version from package.json
- Bump the version in package.json
- Update the version in the PHP file (if specified)
- Run the post-set-version command (if defined)
- Remove old build files
- Run the build command (if defined)
- Run the i18n command (if defined)
- List tags
- Get merged PRs since last tag/release
- Create a release branch
- Commit the changes
- Create a pull request to the target branch (main)
- Write a summary to the workflow summary

## Inputs

- plugin-repo: The plugin repo.
- plugin-target-branch: The base branch of the release PR, should typically be `main`.
- plugin-source-branch: The branch to start the release branch from. Typically will be `develop`, for scheduled releases, but could potentially be a `hotfix` branch. 
- level: the type of release: patch, minor, and major releases are supported (semver style versioning, thus in version `x.y.z`, `z` is the patch, `y` is a minor release and `x` is a major release.
- php-file: This define a PHP file (relative to the repo root) that contains a PHP version constant that needs to be updated too.