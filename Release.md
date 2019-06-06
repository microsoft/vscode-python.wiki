# Releasing
The release process is automated (CD) and documented [here](https://github.com/microsoft/vscode-python/wiki/Continuous-Deployment)

## This section covers the process of using CD to publish a version:
1. Ensure you have made the necessary changes to the `release` branch
2. This (previous step) would result in CI pipeline creating a build (`vsix`) of the extension as part of the CI pipeline.
3. Next, once the CI pipeline is green, the CD pipeline will kick in and upload this `vsix` to the Azure blob store.
4. Finally, CD will pause waiting for a `human` intervention to publish the extension. This does 2 things:
	* Create GitHub release
	* Publish extension to marketplace
5. Go into the `Release` pipeline, select the latest release
6. Click on `Deploy` button in the `Publish` stage of the `Release` pipeline.

## See below for a sample release
![Release](https://user-images.githubusercontent.com/1948812/59071906-66dfb980-8875-11e9-8cfa-1459cfd587d9.gif)
