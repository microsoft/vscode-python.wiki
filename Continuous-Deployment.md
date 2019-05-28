# [Azure Pipelines](https://azure.microsoft.com/en-us/services/devops/pipelines)

There are two types of deployments:
## 1. Development builds of extension
* This happens on every commit to the `master` branch.
* When ever the [CI](https://dev.azure.com/ms/vscode-python/_build/latest?definitionId=88&branchName=master) goes green on the `master` branch, the `release` pipeline named `Development` is triggered.
* [Development Pipeline](https://dev.azure.com/ms/vscode-python/_release?definitionId=3)
	* This is where the `vsix` built in the `CI` pipeline is downloaded from the [CI Artificat](https://github.com/microsoft/vscode-python/wiki/Continuous-Integration/_edit#2-ci) and uploaded into the blob store.
	* The link to the `.vsix` on the blob store is [ms-python-insiders.vsix](https://pvsc.blob.core.windows.net/extension-builds/ms-python-insiders.vsix) 
* The extension is not built here, instead it is downloaded from the artificat of the last [CI](https://dev.azure.com/ms/vscode-python/_build/latest?definitionId=88&branchName=master) of the master branch

**Note: Notice the `Upload` stage in each release.**
I.e. `vsix` was uploaded into `Blob store`.
<img width="1240" alt="Screen Shot 2019-05-28 at 15 12 07" src="https://user-images.githubusercontent.com/1948812/58515892-1ec8e480-815b-11e9-853e-36bc7dd1a48d.png">

## 2. Release builds of extension
## 2.a Upload extension to blob store
* `.vsix` is built from the `release` branch and the `.vsix` uploaded to a blob store.
* This happens on every commit to the `release` branch.
* When ever the [CI](https://dev.azure.com/ms/vscode-python/_build/latest?definitionId=88&branchName=release) goes green on the `release` branch, the `release` pipeline named `Release` is triggered.
* [Release Pipeline](https://dev.azure.com/ms/vscode-python/_release?definitionId=4)
	* The `vsix` is uploaded to the `blob store` in the `Upload` `stage` of the pipeline.
	* This is where the `vsix` built in the `CI` pipeline is downloaded from the [CI Artificat](https://github.com/microsoft/vscode-python/wiki/Continuous-Integration/_edit#2-ci) and uploaded into the blob store.
	* The link to the `.vsix` on the blob store is [ms-python-release.vsix](https://pvsc.blob.core.windows.net/extension-builds/ms-python-release.vsix) 
* The extension is not built here, instead it is downloaded from the artificat of the last [CI](https://dev.azure.com/ms/vscode-python/_build/latest?definitionId=88&branchName=release) of the release branch

**Note: Notice the `Upload` stage in each release.**
I.e. `vsix` was uploaded into `Blob store`.
<img width="1250" alt="Screen Shot 2019-05-28 at 15 11 52" src="https://user-images.githubusercontent.com/1948812/58515891-1ec8e480-815b-11e9-95b3-0a87c570b7a4.png">

## 2.b Upload extension to marketplace
* `.vsix` is published in the `VSCode marketplace` and a `GitHub` release is created.
* The `vsix` is published to the `marketplace` in the `Publish` `stage` of the pipeline.
* This is a manual step (see image further below). 
* When deployed, you'll need to `authorize` the deployment phase manually (i.e. click a button).
* This will trigger a pipeline that will publish the extension to the marketplace and also create a `GitHub issue`.
* The `Personal Access Tokens` for GitHub and VS Code Marketplace are stored in the [Secrets](https://dev.azure.com/ms/vscode-python/_library?itemType=VariableGroups&view=VariableGroupView&variableGroupId=3&path=Secrets) library in the Azure Pipeline.
* The extension is not built here, instead it is downloaded from the artificat of the last [CI](https://dev.azure.com/ms/vscode-python/_build/latest?definitionId=88&branchName=release) of the release branch

<img width="661" alt="Screen Shot 2019-05-28 at 15 05 51" src="https://user-images.githubusercontent.com/1948812/58515621-4a979a80-815a-11e9-9fc3-a21dfdc7f744.png">

**Note: Notice the `Upload` & `Publish` stages in each release.**
<img width="1250" alt="Screen Shot 2019-05-28 at 15 11 52" src="https://user-images.githubusercontent.com/1948812/58515891-1ec8e480-815b-11e9-95b3-0a87c570b7a4.png">


# Notes:
* At the time of writing this WIKI & building the Pipelines, we do not have support for Yaml Release definitions.
* Amendment - Release definitions can be defined in `yaml` however `checks` cannot (i.e. we cannot add an approval/manual stage for uploading extensions to marketplace). 