# [Azure Pipelines](https://azure.microsoft.com/en-us/services/devops/pipelines)

All of the tests run on Azure Pipelines and the results are publicly visible [here](https://dev.azure.com/ms/vscode-python/_build/results).
We have three build pipelines, namely:
### 1. PR Validation
* The goals of this pipeline are:
	* Perform high level validation of a PR.
	* Ensure this pipeline completes quickly.
* If this pipeline fails for a PR, the PR is blocked until the issues are resolved.
* Tests are limited to:
	* Python 3.7 and Python 2.7
	* Mac and Linux
* Smoke tests, Unit tests, Functional tests and Single Workspace Integration tests.	
### 2. CI
* The goals of this pipeline are:
	* Validate the overall health of the master/release branches.
	* Run more tests than those that run in the [PR Validation](PR Validation) pipeline.
	* Store the build output (extension) as an [artifacts](https://docs.microsoft.com/en-us/azure/devops/pipelines/artifacts/artifacts-overview?view=azure-devops) named `VSIX`.
* As and when commits are pushed to the master/release branches, this pipeline kicks in.
* Tests are limited to:
	* Python 3.7, 3.6
	* All OS (Mac, Linux and Windows)
	* All tests
### 3. Nightly Build
* The goals of this pipeline are:
	* Validate the overall health of the master/release branches.
	* Run more tests than those that run in the [CI](CI) pipeline.
* As and when commits are pushed to the master/release branches, this pipeline kicks in.
* Tests are limited to:
	* Python 3.7, 3.6, 3.5 and 2.7
	* All OS (Mac, Linux and Windows)
	* All tests

## Flaky Tests
* What is a flaky test?
	* A test that passes at least once or fails randomly.
* What do we do with flaky tests?
	* When a flaky test is identified and is known to fail on the [PR Validation] or [CI] pipeline, we:
	* Disable the test
	* Create an issue with a label of `P0` on GitHub with details of the disabled test

### Logs
* On CI:
	* All logging output is sent to a text file named `vsc.log`
		* This is controlled by the environment variable `VSC_PYTHON_LOG_FILE`
		* This env variable needs to point to the path of the log file.
	* All `console` logging output is sent to the above log file
		* This is controlled by the environment variable `VSC_PYTHON_FORCE_LOGGING`
	* The above log file is included as an `artificat`.
	* The name of this `artifact` is the same as the name of the CI `Job`

### Artifacts
* Every test job in the CI will output some logs, and they are uploaded as `artificats.
* The name of each `artifact` corresponds to the name of the `job` that generated the logs.
* Every CI has a `build` job that builds the `.vsix` extension file (the artifcate is named `VSIX`). This is used in 
	* Smoke tests
	* Uploaded as a development build of the extension (when running CI on master branch)
	* Uploaded as a release build of the extension (when running CI on release branch)

**Note: Notice the artifact, containing the logs for the tests.**
<img width="823" alt="Screen Shot 2019-05-28 at 15 27 32" src="https://user-images.githubusercontent.com/1948812/58516574-34d7a480-815d-11e9-92c8-207de2169b3f.png">
**Note: Notice the `VSIX` artifact, containing the `.vsix` for the extension.**
<img width="816" alt="Screen Shot 2019-05-28 at 15 27 20" src="https://user-images.githubusercontent.com/1948812/58516573-34d7a480-815d-11e9-82c5-71ac72cb6ce3.png">
