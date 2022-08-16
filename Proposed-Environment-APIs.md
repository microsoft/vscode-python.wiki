# Environment APIs

These APIs provide a way for extensions to work with by python environments available in the user's machine as found by the Python extension.

## Functions

### `getActiveEnvironmentPath(resource?:Resource): Promise<EnvPathType|undefined>`

Returns the path to the python binary selected by the user or as in the settings. This is just the path to the python binary, this does not provide activation or any other activation command. The `resource` if provided will be used to determine the python binary in a multi-root scenario. If resource is `undefined` then the API returns what ever is set for the workspace.

Params:

-   `resource` : Uri of a file or workspace.

### `getEnvironmentDetails(path: string, options?: EnvironmentDetailsOptions): Promise<EnvironmentDetails | undefined>`

Returns details for the given environment. Details such as absolute interpreter path, sys-prefix (needed by Jupyter extension), version, type (conda, pyenv, etc).

Params:

-   `path` : Full path to environment folder or interpreter whose details you need.
-   `options` : `EnvironmentDetailsOptions`
    -   `useCache` : When `true`, cache is checked first for any data, returns even if there is partial data.

### `getEnvironmentPaths(): Promise<EnvPathType[] | undefined>`

Returns paths to environments that uniquely identifies an environment found by the extension at the time of calling. This API will _not_ trigger a refresh. If a refresh is going on it will _not_ wait for the refresh to finish. This will return what is known so far. To get complete list `await` on promise returned by `getRefreshPromise()`.

Virtual environments lacking an interpreter are identified by environment folder paths, whereas other envs can be identified using interpreter path.

### `setActiveEnvironment(path: string, resource?: Resource): Promise<void>`

Sets the active environment path for the python extension for the resource. Configuration target will always be the workspace folder.

Params:

-   `path`: Full path to environment folder or interpreter to set.
-   `resource`: Uri of a file or workspace to scope to a particular workspace folder.

This function addresses the API request https://github.com/microsoft/vscode-python/issues/16994

### `refreshEnvironments(options?: RefreshEnvironmentsOptions): Promise<EnvPathType[] | undefined>`

This API will re-trigger environment discovery. Extensions can wait on the returned promise to get the updated environment list. If there is a refresh already going on then it returns the promise for that refresh.

Params:

-   options: `RefreshEnvironmentsOptions`
    -   clearCache:When `true`, this will clear the cache before environment refresh is triggered.

### `getRefreshPromise():Promise<void> | undefined`

Returns a promise for the ongoing refresh. Returns `undefined` if there are no active refreshes going on.

## Events

### `onDidEnvironmentsChanged`

This event is triggered when the known interpreters list changes, like when a interpreter is found, or removed.

Events:

-   "add": New environment is added.
-   "remove": Existing environment in the list is removed.
-   "update": New information found about existing environment.
-   "clear-all": Remove all of the items in the list. (This is fired when refresh is triggered.)

This event addresses the API request from Jupyter extension https://github.com/microsoft/vscode-python/issues/17004

Event Type: `EnvironmentsChangedParams`

### `onDidActiveEnvironmentChanged`

Event triggered when either user selects an interpreter or `setActiveEnvironmentPath` results in a change.

Event Type: `ActiveEnvironmentChangedParams`

# Interfaces

## EnvPathType

```typescript
export interface EnvPathType {
    /**
     * Path to environment folder or path to interpreter that uniquely identifies an environment.
     * Virtual environments lacking an interpreter are identified by environment folder paths,
     * whereas other envs can be identified using interpreter path.
     */
    path: string;
    pathType: 'envFolderPath' | 'interpreterPath';
}
```

## EnvironmentDetailsOptions

```typescript
export interface EnvironmentDetailsOptions {
    useCache: boolean; // When `true`, cache is checked first for any data, returns even if there is partial data.
}
```

## RefreshEnvironmentsOptions

```typescript
export interface RefreshEnvironmentsOptions {
    clearCache?: boolean; // When `true`, this will clear the cache before environment refresh is triggered.
}
```

## EnvironmentsChangedParams

```typescript
export interface EnvironmentsChangedParams {
    /**
     * Path to environment folder or path to interpreter that uniquely identifies an environment.
     * Virtual environments lacking an interpreter are identified by environment folder paths,
     * whereas other envs can be identified using interpreter path.
     */
    path?: string;
    type: 'add' | 'remove' | 'update' | 'clear-all';
}
```

## ActiveEnvironmentChangedParams

```typescript
export interface ActiveEnvironmentChangedParams {
    /**
     * Path to environment folder or path to interpreter that uniquely identifies an environment.
     * Virtual environments lacking an interpreter are identified by environment folder paths,
     * whereas other envs can be identified using interpreter path.
     */
    path: string;
    resource?: Uri;
}
```

## Extension API Usage

### Get the environments api

```typescript
const extension = extensions.getExtension('ms-python.python');
if (extension) {
    if (!extension.isActive) {
        await extension.activate();
    }
    const api: IExtensionApi & IProposedExtensionAPI = extension.exports as IExtensionApi & IProposedExtensionAPI;
}
```

### Get the active environment to run some script

```typescript
// This will return something like /usr/bin/python
const environment = await pythonApi.getActiveEnvironmentPath();

if (environment) {
    // run your script here.
    // Use `environment.path` remember that this path may point to a folder and not the python binary.
    // Depends entirely on how the env was created.
    // E.g., `conda create -n myenv python` ensures the env has a python binary
    // `conda create -n myenv` does not include a python binary.
}
```

### Get current known environments regardless of refresh state

```typescript
// Use this way if you don't really want to wait for the extension to fully load the info
const environments = await pythonApi.getEnvironmentPaths();
```

### Get all environments with details

```typescript
// Ensure that python extension has finished loading all the information about the environments
await pythonApi.getRefreshPromise();

const environments = await pythonApi.getEnvironmentPaths();

const promises = environments.map((environment) => pythonApi.getEnvironmentDetails(environment));
const details = await Promise.all(promises);
```

### Trigger a refresh and wait for all the details

```typescript
// This triggers a refresh without clearing the cache. See options param for more details.
const interpreters = await pythonApi.refreshEnvironment();
```

### Detect new environments or changes to the interpreters list

```typescript
const environments: string[] | undefined;
extContext.subscriptions.push(
    pythonApi.onDidEnvironmentsChanged((e: EnvironmentsChangedParams) => {
        if (environments) {
            // handle changes here based on add, remove, update, clear-all
        }
    }),
);

// Get the current list of environments.
environments = await pythonApi.getEnvironmentPaths();
```

### Change the current active environment

```typescript
await pythonApi.setActiveEnvironment('/bin/usr/python');
```

### Get notified when active environment is changed

```typescript
let currentActivePython = undefined;
extContext.subscriptions.push(
    pythonApi.onDidActiveEnvironmentChanged((e: ActiveEnvironmentChangedParams) => {
        currentActivePython = e.path;
    }),
);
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
