# Environment APIs

These APIs provide a way for extensions to work with by python environments available in the user's machine as found by the Python extension.

## Functions

- ```typescript
  getActiveEnvironmentPath(resource?: Resource): EnvironmentPath;
  ```

    Returns the path to the python binary selected by the user or as in the settings. This is just the path to the python binary, this does not provide activation or any other activation command. The `resource` if provided will be used to determine the python binary in a multi-root scenario. If resource is `undefined` then the API returns what ever is set for the workspace.

    Params:

    -   `resource` : Uri of a file or workspace folder. This is used to determine the env in a multi-root scenario. If `undefined`, then the API returns what ever is set for the workspace.

- ```typescript
  updateActiveEnvironmentPath(
      environment: string | EnvironmentPath | Environment,
      resource?: Resource,
  ): Promise<void>;
  ```

    Sets the active environment path for the python extension for the resource. Configuration target will always be the workspace folder.

    Params:

    -   `environment` : Full path to environment folder or python executable for the environment. Can also pass the environment itself.
    -   `resource` : [optional] File or workspace to scope to a particular workspace folder.

- ```typescript
  readonly all: Environment[];
  ```

    Carries environments found by the extension at the time of fetching the property. Note this may not contain all environments in the system as a refresh might be going on.

    This function addresses the API request https://github.com/microsoft/vscode-python/issues/16994


- ```typescript
  resolveEnvironment(
      environment: Environment | EnvironmentPath | string,
  ): Promise<ResolvedEnvironment | undefined>;
  ```

    Returns details for the given environment, or `undefined` if the env is invalid.

    Params:
    - environment: Full path to environment folder or python executable for the environment. Can also pass the environment id or the environment itself.


- ```typescript
  refreshEnvironments(options?: RefreshOptions, token?: CancellationToken): Promise<void>;
  ```

    This API will trigger environment discovery, but only if it has not already happened in this VSCode session.
    Useful for making sure env list is up-to-date when the caller needs it for the first time.

    To force trigger a refresh regardless of whether a refresh was already triggered, see option `RefreshOptions.forceRefresh`.

    Params:

    -   options: `RefreshOptions`
        -   forceRefresh: When `true`, force trigger a refresh regardless of whether a refresh was already triggered. Note this can be expensive so it's best to only use it if user manually triggers a refresh.

## Events

### `onDidChangeEnvironments`

This event is triggered when the known environment list changes, like when a environment is found, existing environment is removed, or some details changed on an environment.

Events:

-   "add": New environment is added.
-   "remove": Existing environment in the list is removed.
-   "update": New information found about existing environment.

This event addresses the API request from Jupyter extension https://github.com/microsoft/vscode-python/issues/17004

Event Type: `EnvironmentsChangeEvent`

### `onDidChangeActiveEnvironmentPath`

Event triggered when either user selects an interpreter or `updateActiveEnvironmentPath` results in a change.

Event Type: `ActiveEnvironmentPathChangeEvent`

# Interfaces

## EnvPathType

```typescript
export type EnvironmentPath = {
    /**
     * The ID of the environment.
     */
    readonly id: string;
    /**
     * Path to environment folder or path to python executable that uniquely identifies an environment. Environments
     * lacking a python executable are identified by environment folder paths, whereas other envs can be identified
     * using python executable path.
     */
    readonly path: string;
};
```

## EnvironmentsChangeEvent 

```typescript
export type EnvironmentsChangeEvent = {
    readonly env: Environment;
    /**
     * * "add": New environment is added.
     * * "remove": Existing environment in the list is removed.
     * * "update": New information found about existing environment.
     */
    readonly type: 'add' | 'remove' | 'update';
};
```

## ActiveEnvironmentPathChangeEvent

```typescript
export type ActiveEnvironmentPathChangeEvent = EnvironmentPath & {
    /**
     * Workspace folder the environment changed for.
     */
    readonly resource: WorkspaceFolder | undefined;
};
```


## RefreshOptions 

```typescript
export type RefreshOptions = {
    /**
     * When `true`, force trigger a refresh regardless of whether a refresh was already triggered. Note this can be expensive so
     * it's best to only use it if user manually triggers a refresh.
     */
    forceRefresh?: boolean;
};
```

## Extension API Usage

### Get the python extension api

```typescript
const extension = extensions.getExtension('ms-python.python');
if (extension) {
    if (!extension.isActive) {
        await extension.activate();
    }
    const pythonApi: IExtensionApi & IProposedExtensionAPI = extension.exports as IExtensionApi & IProposedExtensionAPI;
}
```

### Get the active environment to run some script

```typescript
// This will return something like /usr/bin/python
const environment = pythonApi.environment.getActiveEnvironmentPath();

if (environment) {
    // run your script here.
    // Use `environment.path` remember that this path may point to a folder and not the python binary.
    // Depends entirely on how the env was created.
    // E.g., `conda create -n myenv python` ensures the env has a python binary
    // `conda create -n myenv` does not include a python binary.
}
```

### Change the current active environment

```typescript
await pythonApi.environment.updateActiveEnvironment('/bin/usr/python');
```

### Get notified when active environment is changed

```typescript
let currentActivePython = undefined;
extContext.subscriptions.push(
    pythonApi.environment.onDidChangeActiveEnvironment((e: ActiveEnvironmentPathChangeEvent) => {
        currentActivePython = e.path;
    }),
);
// Get currently selected environment.
currentActivePython = pythonApi.environment.getActiveEnvironmentPath()?.path;
```

### Get current known environments regardless of refresh state

```typescript
// Use this way if you don't really want to wait for the extension to fully load the info
const environments = pythonApi.environment.all;
```

### Detect new environments or changes to the interpreters list

```typescript
const environments: string[] | undefined;
extContext.subscriptions.push(
    pythonApi.environment.onDidEnvironmentsChanged((e: EnvironmentsChangeEvent) => {
        if (environments) {
            // handle changes here based on add, remove, update
        }
    }),
);

// Get the current list of environments.
environments = pythonApi.environment.all;
```

### Get all details for a particular environment

```typescript
const detail = pythonApi.environment.resolveEnvironment(`usr/bin/python`);
```

### Get all details for all environments in the machine

```typescript
// Trigger a full refresh and wait for it to complete.
await pythonApi.environment.refreshEnvironments();
const environments = pythonApi.environment.all;
```

### Look for a particular environment and set it

```typescript
    const envs = pythonApi.environment.all;
    const foundPath = envs.find(p => p.path.toLowerCase().indexOf('path/to/env') >= 0);
    if (foundPath) {
        await pythonApi.environment.updateActiveEnvironment(foundPath.path);
    } else{
        // Could not find the path, maybe a refresh is needed?
        await pythonApi.environment.refreshEnvironments();
    }
    const foundPath = paths.find(p => p.path.toLowerCase().indexOf('path/to/env') >= 0);
    if (foundPath) {
        await pythonApi.environment.updateActiveEnvironment(foundPath.path);
    } else{
        // Environment not found in the system.
    }
```

## Icebox following requests

### Allow to register a provider

```typescript
registerEnvironmentProvider(
    environmentProvider: IEnvironmentProvider,
    metadata: EnvironmentProviderMetadata,
): Promise<Disposable>;

// TODO: Figure out whether to return a promise or not
```

### Request for API on how to run environments

```typescript
run: {
    // Functions would only require the arguments. The env provider can internally decide on the commands.
    exec: Function;
    shellExec: Function; // Only for backwards compatibility.
    execObservable: Function;
    /**
     * Uses a VSCode terminal.
     * */
    terminalExec: () => void;
    /**
     * Any environment variables that can be used to activate the environment, if supported.
     * If not provided, Python extension itself uses the other execution APIs to calculate it.
     */
    env?: { [key: string]: string | null | undefined };
};
```

### Request for getEnvironmentVariables and onDidChangeGetEnvironmentVariables

https://github.com/microsoft/vscode-python/issues/15112 This can be problematic, although the request asks for `PYTHONPATH`, in a activated environment scenario we will have to provide activated environment variables, and somehow also detect environment variable changes when new packages are introduced to the environment which can make those environment changes. At this point we provide the detail about the environment type, it is up to the consumer to get the variables as they are needed.

We could revisit this when we have better activation story for ourselves.
