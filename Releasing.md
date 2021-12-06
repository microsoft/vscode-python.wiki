The steps for releasing are covered in the
[release plan](https://github.com/Microsoft/vscode-python/labels/release%20plan)
([template](https://github.com/Microsoft/vscode-python/blob/main/.github/release_plan.md)).

In general:

1. Download the latest `.vsix` file build from CI for the release branch.
2. Go to the [VS Code Marketplace console](https://marketplace.visualstudio.com/manage/publishers/ms-python) and upload the `.vsix`.

# Versioning

Starting in 2018, the extension switched to
[calendar versioning](http://calver.org/) since the extension
auto-updates and thus there is no need to track its version
number for backwards-compatibility. In 2020, the extension switched to
having the the major version be the year of release, the minor version the
release count for that year, and the build number is a number that increments
for every build.
For example, the first release made in 2022 will be `2020.0.<build number>`.

# Building

## CI

Use the latest [Release Build](https://github.com/microsoft/vscode-python/actions/workflows/release.yml) from GitHub Actions to get the `.vsix` file.

## Local Build

Look at the appropriate GitHub Actions workflow for the steps to do a build manually.

⚠️ If you made changes to `package.json`, run `npm install` (instead of `npm ci`) to update `package-lock.json` and install dependencies all at once.

# Development Build

If you would like to use the latest version of the extension as committed to `main` that has passed our test suite, then you may set the `"python.insidersChannel"` setting to `"daily"` or `"weekly"` based on how often you would like the extension to check for updates.

You may also download and install the extension manually from the latest successful run of the ["Insiders Build" workflow](https://github.com/microsoft/vscode-python/actions?query=workflow%3A%22Insiders+Build%22).

