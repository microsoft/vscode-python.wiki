# Coding

## Prerequisites

1. [Node.js](https://nodejs.org/) 12.20
1. [Python](https://www.python.org/) 2.7 or later
1. Windows, macOS, or Linux
1. [Visual Studio Code](https://code.visualstudio.com/)
1. The following VS Code extensions:
    - [ESlint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
    - [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
1. Have an issue which has a "needs PR" label (feel free to indicate you would like to provide a PR for the issue so others don't work on it as well)

## Guidelines

- **Do** lean into TypeScript's types; typing is good. 😄 
- **Do not** silence ESLint warnings unnecessarily; have justifications as to why.
- **Do not** rely on the `!` operator, if possible; assume the typing is correct.
- **Do** use `undefined` when necessary; **do not** use `null`.

## Building

```shell
git clone https://github.com/microsoft/vscode-python
cd vscode-python
npm ci
python3 -m venv .venv
# Activate the virtual environment as appropriate for your shell, For example, on bash/zsh it's ...
source .venv/bin/activate
# The Python code in the extension is formatted using Black.
python3 -m pip install black
# Install Python dependencies using `python3`.
# If you want to use a different interpreter then specify it in the
# CI_PYTHON_PATH environment variable.
npx gulp installPythonLibs
```

If you see warnings that `The engine "vscode" appears to be invalid.`, you can ignore these.

### Incremental Build

Run the `Compile` build task from the [Run Build Task...](https://code.visualstudio.com/docs/editor/tasks) command picker (short cut `CTRL+SHIFT+B` or `⇧⌘B`). This will leave build task running in the background and which will re-run as files are edited and saved. You can see the output from either task in the Terminal panel (use the selector to choose which output to look at).

You can also compile from the command-line. For a full compile you can use:

```shell
npx gulp prePublishNonBundle
```

For incremental builds you can use the following commands depending on your needs:

```shell
npm run compile
```

Sometimes you will need to run `npm run clean` and even `rm -r out`.
This is especially true if you have added or removed files.

# Testing

[![codecov](https://codecov.io/gh/microsoft/vscode-python/branch/main/graph/badge.svg)](https://codecov.io/gh/microsoft/vscode-python)

## Guidelines

- **Do** write tests against a live system as much as possible.
- **Do not** use mocks if you can avoid it; they tend to lead to tests that are brittle in the face of refactoring.
- **Do not** use stubs if you can help it; better to test real code than fake code.
- **Do** test for the outcome of running code; if your tests would break if you refactored the underlying code then your test is too coupled to the implementation.

## Running tests

### Unit Tests

Note: Unit tests are those in files with extension `.unit.test.ts`.

1. Make sure you have compiled all code (done automatically when using incremental building)
1. Ensure you have disabled breaking into 'Uncaught Exceptions' when running the Unit Tests
1. For the linters and formatters tests to pass successfully, you will need to have those corresponding Python libraries installed locally
1. Run the Tests via the `Unit Tests` launch option.

You can also run them from the command-line (after compiling):

```shell
npm run test:unittests  # runs all unit tests
npm run test:unittests -- --grep='<NAME-OF-SUITE>'
```

_To run only a specific test suite for unit tests:_
Alter the `launch.json` file in the `"Debug Unit Tests"` section by setting the `grep` field:

```js
    "args": [
        "--timeout=60000",
        "--grep", "<suite name>"
    ],
```

...this will only run the suite with the tests you care about during a test run (be sure to set the debugger to run the `Debug Unit Tests` launcher).

### Functional Tests

Functional tests are those in files with extension `.functional.test.ts`.
These tests are similar to system tests in scope, but are run like unit tests.

You can run functional tests in a similar way to that for unit tests:

-   via the "Functional Tests" launch option, or
-   on the command line via `npm run test:functional`

### System Tests

Note: System tests are those in files with extension `.test*.ts` but which are neither `.functional.test.ts` nor `.unit.test.ts`.

1. Make sure you have compiled all code (done automatically when using incremental building)
1. Ensure you have disabled breaking into 'Uncaught Exceptions' when running the Unit Tests
1. For the linters and formatters tests to pass successfully, you will need to have those corresponding Python libraries installed locally by using the `./requirements.txt` and `build/test-requirements.txt` files
1. Run the tests via `npm run` or the Debugger launch options (you can "Start Without Debugging").
1. **Note** you will be running tests under the default Python interpreter for the system.

You can also run the tests from the command-line (after compiling):

```shell
npm run testSingleWorkspace  # will launch the VSC UI
npm run testMultiWorkspace  # will launch the VSC UI
```

### Customising the Test Run

If you want to change which tests are run or which version of Python is used,
you can do this by setting environment variables. The same variables work when
running from the command line or launching from within VSCode, though the
mechanism used to specify them changes a little.

-   Setting `CI_PYTHON_PATH` lets you change the version of python the tests are executed with
-   Setting `VSC_PYTHON_CI_TEST_GREP` lets you filter the tests by name

_`CI_PYTHON_PATH`_

In some tests a Python executable is actually run. The default executable is
`python` (for now). Unless you've run the tests inside a virtual environment,
this will almost always mean Python 2 is used, which probably isn't what you
want.

By setting the `CI_PYTHON_PATH` environment variable you can
control the exact Python executable that gets used. If the executable
you specify isn't on `$PATH` then be sure to use an absolute path.

This is also the mechanism for testing against other versions of Python.

_`VSC_PYTHON_CI_TEST_GREP`_

This environment variable allows providing a regular expression which will
be matched against suite and test "names" to be run. By default all tests
are run.

For example, to run only the tests in the `Sorting` suite (from
[`src/test/format/extension.sort.test.ts`](https://github.com/Microsoft/vscode-python/blob/84f9c7a174111/src/test/format/extension.sort.test.ts))
you would set the value to `Sorting`. To run the `ProcessService` and
`ProcessService Observable` tests which relate to `stderr` handling, you might
use the value `ProcessService.*stderr`.

Be sure to escape any grep-sensitive characters in your suite name.

In some rare cases in the "system" tests the `VSC_PYTHON_CI_TEST_GREP`
environment variable is ignored. If that happens then you will need to
temporarily modify the `const grep =` line in
[`src/test/index.ts`](https://github.com/Microsoft/vscode-python/blob/84f9c7a174111/src/test/index.ts#L64).

_Launching from VS Code_

In order to set environment variables when launching the tests from VSCode you
should edit the `launch.json` file. For example you can add the following to the
appropriate configuration you want to run to change the interpreter used during
testing:

```js
    "env": {
        "CI_PYTHON_PATH": "/absolute/path/to/interpreter/of/choice/python"
    }
```

_On the command line_

The mechanism to set environment variables on the command line will vary based
on your system, however most systems support a syntax like the following for
setting a single variable for a subprocess:

```shell
VSC_PYTHON_CI_TEST_GREP=Sorting npm run testSingleWorkspace
```

### Testing Python Scripts

The extension has a number of scripts in ./pythonFiles. Tests for these
scripts are found in ./pythonFiles/tests. To run those tests:

-   `python2.7 pythonFiles/tests/run_all.py`
-   `python3 -m pythonFiles.tests`

By default, functional tests are included. To exclude them:

`python3 -m pythonFiles.tests --no-functional`

To run only the functional tests:

`python3 -m pythonFiles.tests --functional`

## Debugging

### The extension itself

Clone the repo into any directory, open that directory in V SCode, and use the `Extension` launch option within VS Code.

## debugpy integration

The easiest way to debug the Python Debugger (in our opinion) is to clone this git repo directory into [your](https://code.visualstudio.com/docs/extensions/install-extension#_your-extensions-folder) extensions directory.
From there use the `Extension + Debugger` launch option.


# Releasing

Overall steps for releasing are covered in the
[release plan](https://github.com/Microsoft/vscode-python/labels/release%20plan)
([template](https://github.com/Microsoft/vscode-python/blob/main/.github/release_plan.md)).

## Versioning

Starting in 2018, the extension switched to
[calendar versioning](http://calver.org/) since the extension
auto-updates and thus there is no need to track its version
number for backwards-compatibility. In 2020, the extension switched to
having the the major version be the year of release, the minor version the
release count for that year, and the build number is a number that increments
for every build.
For example the first release made in 2020 is `2020.1.<build number>`.

## Building

To create a release _build_, follow the steps outlined in the [release plan](https://github.com/Microsoft/vscode-python/labels/release%20plan) (which has a [template](https://github.com/Microsoft/vscode-python/blob/main/.github/release_plan.md)).

### Local Build

Steps to build the extension on your machine once you've cloned the repo:

```bash
> npm install -g vsce
# Perform the next steps in the vscode-python folder.
> npm ci
> python3 -m pip --disable-pip-version-check install -t ./pythonFiles/lib/python --no-cache-dir --implementation py --no-deps --upgrade -r requirements.txt
# For python 3.6 and lower use this command to install the debugger
> python3 -m pip --disable-pip-version-check install -t ./pythonFiles/lib/python --no-cache-dir --implementation py --no-deps --upgrade --pre debugpy
# For python 3.7 and greater use this command to install the debugger
> python3 -m pip --disable-pip-version-check install -r build/debugger-install-requirements.txt
> python3 ./pythonFiles/install_debugpy.py
> npm run clean
> npm run package # This step takes around 10 minutes.
```

Resulting in a `ms-python-insiders.vsix` file in your `vscode-python` folder.

⚠️ If you made changes to `package.json`, run `npm install` (instead of `npm ci`) to update `package-lock.json` and install dependencies all at once.

## Development Build

If you would like to use the latest version of the extension as committed to `main` that has passed our test suite, then you may set the `"python.insidersChannel"` setting to `"daily"` or `"weekly"` based on how often you would like the extension to check for updates.

You may also download and install the extension manually from the latest successful run of the ["Insiders Build" workflow](https://github.com/microsoft/vscode-python/actions?query=workflow%3A%22Insiders+Build%22).



***


# To be updated

# Contributing to the Python extension for Visual Studio Code

---

-   [![codecov](https://codecov.io/gh/microsoft/vscode-python/branch/main/graph/badge.svg)](https://codecov.io/gh/microsoft/vscode-python)
-   [Development build](https://pvsc.blob.core.windows.net/extension-builds/ms-python-insiders.vsix)

---

The following projects have their own repositories:

-   [Pylance](https://github.com/microsoft/pylance-release)
-   [debugpy](https://github.com/microsoft/debugpy)
-   [Jupyter](https://github.com/microsoft/vscode-jupyter)
-   [Microsoft Python Language Server](https://github.com/Microsoft/python-language-server)

***

## Coding guidelines for TypeScript

-   The following standards are inspired from [Coding guidelines for TypeScript](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines) (which you should follow when something is not specified in this document, although any pre-existing practices in a file being edited trump either style guide).

### Names

-   Use `PascalCase` for type names.
-   Use `I` as a prefix for interface names only when an interface is implemented by a class.
-   Use `PascalCase` for enum values.
-   Use `camelCase` for function names.
-   Use `camelCase` for property names and local variables.
-   Do not use `_` as a prefix for private properties (unless used as backing properties).
-   Use whole words in names when possible.

### Types

-   Do not export types/functions unless you need to share it across multiple components.
-   Do not introduce new types/values to the global namespace.
-   Shared types should be defined in `types.ts`.
    Within a file, type definitions should come first.

### null and undefined

Use undefined. Do not use null.

### Comments

-   Comments must end with a period.
-   Use JSDoc style comments for functions, interfaces, enums, and classes.

### Strings

Use single quotes for strings.

### Imports

-   Use ES6 module imports.
-   Do not use bare `import *`; all imports should either explicitly pull in an object or import an entire module, otherwise you're implicitly polluting the global namespace and making it difficult to figure out from code examination where a name originates from.

### Style

-   Use `prettier` to format `TypeScript` and `JavaScript` code.
-   Use arrow functions over anonymous function expressions.
-   Always surround loop and conditional bodies with curly braces. Statements on the same line are allowed to omit braces.
-   Open curly braces always go on the same line as whatever necessitates them.
-   Parenthesized constructs should have no surrounding whitespace.
-   A single space follows commas, colons, and semicolons in those constructs. For example:

    -   `for (var i = 0, n = str.length; i < 10; i++) { }`
    -   `if (x < 10) { }`
    -   `function f(x: number, y: string): void { }`

-   `else` goes on the same line from the closing curly brace.
-   Use 4 spaces per indentation.
-   All files must end with an empty line.