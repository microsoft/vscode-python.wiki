# Releasing
The release process is automated as part of the [CI](https://github.com/Microsoft/vscode-python/wiki/Continuous-Integration)/[CD](https://github.com/microsoft/vscode-python/wiki/Continuous-Deployment) pipeline (primarily part of the [CD](https://github.com/microsoft/vscode-python/wiki/Continuous-Deployment) pipeline).

## This section covers the manual process of publishing to the marketplace (`Clicking the button`)
* Necessary changes have been made and pushed to the `release` branch.
* CI pipeline has created a build (`vsix`) of the extension as part of the CI pipeline.
* CD pipeline will kick in and upload this `vsix` to the Azure blob store.
* Finally, CD will pause waiting for a `human` intervention to publish the extension.
* Go into the `Release` pipeline, select the latest release
* Click on `Deploy` button in the `Publish` stage of the `Release` pipeline.
* Wait for a couple of minutes for the new version to appear on the marketplace.

## See below for an animated Gif of the above steps
![Release](https://user-images.githubusercontent.com/1948812/59071906-66dfb980-8875-11e9-8cfa-1459cfd587d9.gif)
