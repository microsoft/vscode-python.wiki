## Motivation

<!--What problem are we trying to solve and how do is this tied to our business objectives? Why do we think this particular feature is going to further the objectives?-->
Support for poetry environments is currently our [highest upvoted feature request on github](https://github.com/microsoft/vscode-python/issues/8372). It attempts to solve problems with all predating tools to manage Python packages: virtualenv, pip, pipenv, etc by being an all-in-one tool, and hence is becoming increasingly popular.

## Scope

<!--For the feature, are there specific goals we want to meet, and non-goals that we have decided we do not need to address?-->
- Discover environments created using Poetry
- Identify if a provided custom interpreter path belongs to a Poetry environment
- Install dev tools using Poetry when related poetry environment is selected

Things we decided we need not address,
- **Activate environment using poetry CLI:** `poetry shell` command is similar to `pipenv shell`, which has its issues [#4404](https://github.com/microsoft/vscode-python/issues/4404). Besides, we don't need to activate these environments via poetry, as it manages `venv`/`virtualenv` environments which can directly be activated using the activate scripts.
- **Run scripts using poetry CLI:** `poetry run` command can be useful to run scripts if for some reason activating poetry environment doesn't work properly. But that is not the case observed with these environments for now, so we need not use it.

## Design

### Identifier

**Global poetry environments**

_Poetry environments doesn't have a [`.project` file equivalent like Pipenv](https://github.com/pypa/pipenv/blob/v2018.6.25/CHANGELOG.rst#features--improvements), using which we can locate the project for which the current environment is created; hence we can't say for sure whether it's poetry environment by just looking at the environment path._

- Our best guess is to use the environment name pattern which Global poetry environments follow, as evident from [the code](https://github.com/python-poetry/poetry/blob/cddd6759f707d5a9d4865d07fddb0ff8107670e3/poetry/utils/env.py#L746) here:
```
<sanitized_env_name>-<cwd_hash>-py<major>.<micro>
```
Implementation details behind `<sanitized_env_name>` and `<hash of cwd>` are too much rely upon, so for our purposes the best we can do is verify if the pattern matches:
```
<anything>-<anything>-py<number>.<number>
```
- Should be a `virtualenv`/`venv` type environment.

If this doesn't work well, we can follow other alternatives mentioned in the [spike](https://github.com/microsoft/vscode-python-internalbacklog/issues/84).

**Local poetry environments**

- Environment folder is named `.venv`
- One of the parent directories contain `pyproject.toml` which contains a poetry section.
    - We can directly run `poetry check` to verify this assumption. 
    - If running command for every `.venv`-named folder turns out to be expensive (probably won't be), look for `pyproject.toml` file in the current workspace folder. (the correct thing would be to look up all the parent directories as well, but that is expensive). If found, read the file and see if contains the string `[tool.poetry]`.

### Discovery

Location for poetry environments is decided by the `virtualenvs.path` setting. It defaults to `{cache-dir}/virtualenvs` where `{cache-dir}` is another setting with its own defaults. Poetry looks at the following entries in order to get a setting,
- **Environment variable:** Every setting key has an associated environment variable which begins with `POETRY_` ([more](https://python-poetry.org/docs/configuration/#using-environment-variables)). For eg. for the `virtualenvs.path` setting the environment variable to look into is `POETRY_VIRTUALENVS_PATH`.
- **Local config:** Stored in `poetry.toml` which is located besides `pyproject.toml`.
- **Global config:** Stored in [these locations](https://python-poetry.org/docs/configuration/#configuration), in a file named `config.toml`. Parse file using npm package [toml](https://www.npmjs.com/package/toml) to get the setting value.
- **Default value**

_Unfortunately poetry CLI doesn't provide APIs individually query for these 3 types of configs._

We have two locators to search for all these locations for,

- **Global poetry locator**:
    - Env variable `POETRY_VIRTUALENVS_PATH`
    - Global `virtualenvs.path` setting
    
    Now we look at `{cache-dir}/virtualenvs`, possible `{cache-dir}` values are,
    - Env variable `POETRY_CACHE_DIR`
    - Global `cache-dir` setting
    - [Default setting value based on OS](https://python-poetry.org/docs/configuration/#cache-dir-string)
- **Workspace poetry locator**
    - Local `virtualenvs.path` setting
    - Local `cache-dir` setting
    - Looks into `.venv` folder if it exists

Use identifier, `pyvenv.cfg` files and other utils to get type, version and other details.

**API:** Each locator extends `FSWatchingLocator` for file watching, and uses the existing [`ILocator` interface](https://github.com/microsoft/vscode-python/blob/ddf3b3fbe3c72e39481318fef8328428e5642186/src/client/pythonEnvironments/base/locator.ts#L131).

### Installer

<img src="https://user-images.githubusercontent.com/13199757/110987563-205d9f80-8324-11eb-8629-b352f14da54f.png" width="400">

**API:** It uses the existing [IModuleInstaller interface](https://github.com/microsoft/vscode-python/blob/74bc29d9673be065ff305fba815fa591c57af1c4/src/client/common/installer/types.ts#L11) which exposes two methods:

* **isSupported**: Returns whether we can install dev tools using `poetry` for a particular resource. If the selected environment for the resource is the active poetry environment which was created for the resource, return true, otherwise return false. Steps,

    * Get the associated poetry environment for the resource using `poetry env info -p` command.
    * Verify if it's the same as the selected environment for the resource.

    Running command here is not expensive as we already have the extension activated, and this only happens after user-consent. But we can use [other alternatives](https://github.com/microsoft/vscode-python-internalbacklog/issues/86) if for some reason this doesn't work out. Users can specify the poetry executable to use using the `python.poetryPath` setting.

* **installModule**: Use `poetry add --dev <moduleName>` to install dev tools. Add `--allow-prereleases` for packages for which released version is not available yet. ([Example, black](https://github.com/microsoft/vscode-python/issues/5756))

## Special Considerations

We're depending on certain internal implementation details of poetry where appropriate poetry CLI is not available:
- The way global environment directories are named: `<anything>-<anything>-py<number>.<number>`. 

    **Possible resolution:** Pipenv environments have a [`.project` file](https://github.com/pypa/pipenv/blob/v2018.6.25/CHANGELOG.rst#features--improvements), using which we can locate the project for which the current environment is created. If we a similar feature for poetry we need not rely on the internal env naming pattern.
- For every OS, location and name of
    - global config file: [`config.toml`](https://python-poetry.org/docs/configuration/#configuration).
    - local config file: `poetry.toml`.

    **Possible resolution:** Current [`poetry config`](https://python-poetry.org/docs/cli/#config) commands allow us to get the final value of the setting. Having commands to query for local and global settings separately would help here.

- Default location value of [`cache-dir`](https://python-poetry.org/docs/configuration/#cache-dir-string) setting for each OS.

## Telemetry and Experimentation

Except for `poetry check`, we do not run additional commands for discovery. So it should be just like locators and doesn't require specific telemetry. Success of the feature can be measured along with other locators using the `pythonDiscoveryModule` experiment.

## Testing Strategy

For discovery, unit tests uses real files to mock the file system, set the environment variables, and stubs shell execution. The corresponding `ILocator` APIs are then called to verify if we're getting all the environments. For installation, we have unit tests to stub shell execution, active interpreter and verify the implementation.