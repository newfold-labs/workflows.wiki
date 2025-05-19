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
