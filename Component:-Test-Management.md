The extension provides testing for Python code through one of the supported frameworks.  This involves a variety of capabilities in addition to just running tests.  The following frameworks are supported:

* [stdlib unittest](https://docs.python.org/3/library/unittest.html)
* [pytest](http://pytest.readthedocs.io/en/latest/)
* [nose2](https://nose2.readthedocs.io/en/latest/)

## Functionality

### operations

* install selected test framework if not installed
* test discovery
* run all/selected tests & suites
* debug all/selected tests & suites
* breakpoints while running tests
* show (high level) test results

Note that the active Python interpreter is used for all testing operations.

### resources

* (somewhat) granular test framework config settings
* dedicated output log

### commands

* "Python: Discover Unit Tests"
* "Python: Run All Unit Tests"
* "Python: Run Unit Test Method..."
* "Python: View Unit Test Output"

### UI

* status bar element
  * shows test results
  * triggers quick pick for testing-related operations
* pop-up (& quick pick) to configure test framework
* code lens on tests and suites:
  * run/debug
  * results
* output panel: "Python Test Log"
* TBD: Test Explorer activity (top-level VSC element)

### config settings

* "python.unitTest.cwd"
* "python.unitTest.debugPort"
* "python.unitTest.nosetestArgs"
* "python.unitTest.nosetestsEnabled"
* "python.unitTest.nosetestPath"
* "python.unitTest.promptToConfigure"
* "python.unitTest.pyTestArgs"
* "python.unitTest.pyTestEnabled"
* "python.unitTest.pyTestPath"
* "python.unitTest.unittestArgs"
* "python.unitTest.unittestEnabled"
* "python.unitTest.autoTestDiscoverOnSaveEnabled"

## Extension Code

### codebase structure

All test-related code is contained entirely under a single directory, [src/client/unittests/](https://github.com/Microsoft/vscode-python/tree/master/src/client/unittests):

```
src/client/unittest
├── codeLenses
├── common
│   ├── managers
│   ├── services
│   └── testVisitors
├── display
├── nosetest
│   └── services
├── pytest
│   └── services
└── unittest
    └── services
```

files: external API
```
src/client/unittest
├── serviceRegistry.ts
└── types.ts
```

files: top-level code
```
src/client/unittest
├── common
│   ├── argumentsHelper.ts
│   ├── constants.ts
│   ├── debugLauncher.ts
│   ├── managers
│   │   ├── baseTestManager.ts
│   │   └── testConfigurationManager.ts
│   ├── runner.ts
│   ├── services
│   │   ├── configSettingService.ts
│   │   ├── storageService.ts
│   │   ├── testManagerService.ts
│   │   ├── testResultsService.ts
│   │   ├── unitTestDiagnosticService.ts
│   │   └── workspaceTestManagerService.ts
│   ├── testUtils.ts
│   ├── testVisitors
│   │   ├── flatteningVisitor.ts
│   │   ├── folderGenerationVisitor.ts
│   │   └── resultResetVisitor.ts
│   ├── types.ts
│   └── xUnitParser.ts
└── main.ts
```

files: configuration:
```
src/client/unittest
├── configurationFactory.ts
├── configuration.ts
├── nosetest
│   └── testConfigurationManager.ts
├── pytest
│   └── testConfigurationManager.ts
└── unittest
    └── testConfigurationManager.ts
```

files: testing frameworks:
```
src/client/unittest
├── nosetest
│   ├── main.ts
│   ├── runner.ts
│   └── services
│       ├── argsService.ts
│       ├── discoveryService.ts
│       └── parserService.ts
├── pytest
│   ├── main.ts
│   ├── runner.ts
│   └── services
│       ├── argsService.ts
│       ├── discoveryService.ts
│       ├── parserService.ts
│       └── testMessageService.ts
└── unittest
    ├── helper.ts
    ├── main.ts
    ├── runner.ts
    ├── services
    │   ├── argsService.ts
    │   ├── discoveryService.ts
    │   └── parserService.ts
    └── socketServer.ts
```

files: UI features
```
src/client/unittest
├── codeLenses
│   ├── main.ts
│   └── testFiles.ts
└── display
    ├── main.ts
    └── picker.ts
```

### components

* config
* test discovery
* code lens
* picker
* runner