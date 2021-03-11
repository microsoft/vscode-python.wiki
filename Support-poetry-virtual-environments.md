## Motivation

<!--What problem are we trying to solve and how do is this tied to our business objectives? Why do we think this particular feature is going to further the objectives?-->
Support for poetry environments is currently our [highest upvoted feature request on github](https://github.com/microsoft/vscode-python/issues/8372). It attempts to solve problems with all predating tools to manage Python packages: virtualenv, pip, pipenv, etc by being an all-in-one tool, and hence is becoming increasingly popular.

## Scope

<!--For the feature, are there specific goals we want to meet, and non-goals that we have decided we do not need to address?-->
- Discover environments created using Poetry
- Identify if a provided custom interpreter path belongs to a Poetry environment
- Install dev tools using Poetry when related poetry environment is selected

Things we decided we need not address,
- _Activate environment using poetry CLI:_

    `poetry shell` command is similar to `pipenv shell`, which has its issues [#4404](https://github.com/microsoft/vscode-python/issues/4404). Besides, we don't need to activate these environments via poetry, as it manages `venv`/`virtualenv` environments which can directly be activated using the activate scripts.
- _Run scripts using poetry CLI_:

    `poetry run` command can be useful to run scripts if for some reason activating poetry environment doesn't work properly. But that is not the case observed with these environments for now, so we need not use it.

## Design

### Identification

- Global poetry environments
- Local poetry environments

### Discovery

- Global poetry locator
- Workspace poetry locator

Each locator extends `FSWatchingLocator` for file watching, and will use the existing [`ILocator` interface](https://github.com/microsoft/vscode-python/blob/ddf3b3fbe3c72e39481318fef8328428e5642186/src/client/pythonEnvironments/base/locator.ts#L131)

### Installer



## Alternative Considered

There is almost always more than one way to solve a problem. What alternatives were considered? Why did we choose the approach in this doc? This section is important to ensure we have done due diligence and considered alternatives. We would often look at space/time tradeoffs here, or constraints imposed by existing architecture or resulting from dependencies outside of our control.

## Architecture

What is the high-level architecture of the proposed solution? This is a good time to make sure we are not over-engineering and subscribing to pattern-itis. We can typically describe the architecture primarily in the form of one or more diagrams. See the C4 model for a good way to do this. Note that for a simpler component this section may not be required.

## APIs

If this new work exposes public APIs for consumption by others, document them here. Note that the APIs may be emergent (TDD can help with this), so this section may be updated later, unless delaying the final design of the APIs would be blocking clients of the APIs, in which case we may need to front-load the work in this section. Sometimes APIs are documented separately in reference documentation, but it makes sense to start with the design doc while the API is still being agreed on.

## Special Considerations

Discussion of novel algorithms used or designed, cryptography usage, threat model, privacy (including use of PII), scalability, resource requirements, etc.

## Telemetry and Experimentation

How will we measure success of the feature? Are there experiments we want to conduct that we need to account for during implementation? What telemetry might we need? Are we going to want dashboards for product health and feature usage, and will we have the data for those?

## Testing Strategy

How will the feature be tested? Where are the right “seams” for unit testing? Are there integration test concerns? Will manual testing be required, and who will carry that out at what cadence? How will coverage data be collected and processed?