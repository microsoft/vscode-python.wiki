# The Python Ecosystem in Visual Studio Code Roadmap - 2023/24

Our roadmap typically looks out 12-18 months and we establish topics we want to work on. We don't start with our roadmap on a blank sheet. We develop it based on our work from last year <!-- link to previous roadmap when there is an old one -->, the findings we made over the course of the last year, and of course what we heard from you in [issues](https://github.com/microsoft/vscode-python/issues), [discussions](https://github.com/microsoft/vscode-python/discussions), [conferences](https://www.python.org/events/), [Discord](https://aka.ms/python-discord), and [Twitter](https://twitter.com/pythonvscode).

We describe some initiatives as "investigations" or "explorations" which means our goal is to better understand the problem and potential solutions before scheduling actual feature work. Once an investigation is done, we will update our plan, either deferring the initiative or committing to it.

As always, we listen to feedback and adapt our plans if needed.

Legend of annotations:

| Mark            | Description                       |
| --------------- | --------------------------------- |
| unchecked mark  | work not started                  |
| check mark      | work completed                    |
| :runner:        | on-going work                     |
| :muscle:        | stretch goal                      |


## Goal

Our Python support for VS Code is fast, stable, and useful to anyone writing Python code for whatever reason.

### Values
- Performance and stability trumps functionality.
- We use tooling provided and loved by the Python community before creating our own.
- Open source over closed source.
- We treat users the way we expect to be treated: with respect and dignity.


### Themes
- Break the main extension up into per-tool extensions for easier discoverability
- A public API for environment discovery and selection to empower other Python extensions
- Create project templates to empower others to create their own Python-related extensions
- Begin tackling the "getting started" experience
- Work with Pylance to fill in any gaps in their LSP support

<!-- BEGIN -->
## Debugging

- [ ] :runner: Create a separate extension
- [ ] Contribute to debug view for better config UX for discoverability
- [ ] Improve run and debug config experience

## Editing

- [ ] Create a separate Jedi extension

## Testing

- [ ] :runner: Rewrite the code for easier maintainability
   - [ ] :runner: [unittest](https://docs.python.org/3/library/unittest.html#module-unittest)
   - [ ] :runner: [pytest](https://pypi.org/project/pytest/)
   - [ ] Test config redesign
- [ ] Django support
- [ ] Test coverage

## Terminal

- [ ] :runner: Activated terminal support


## REPL

- [ ] Utilize shell integration support
- [ ] Address first line lost when sending code to REPL
- [ ] VS Code-native/first REPL support

## Opinionated Workflows 

- [ ] Create project
- [ ] Environment management
- [ ] Provide APIs for other extensions to participate in the environment workflow/lifecycle

## Environments

- [ ] :runner: Provide trigger points in the UX for helping users create environments
- [ ] Implement support for [PEP 723](https://peps.python.org/pep-0723/) for the Run button

## Engineering

- [ ] :runner: Remove dependency injection

## Web(Assembly)

- [ ] :runner: Get WASI support in CPython to tier 2
- [ ] :runner: Launch some form of browser compute for [vscode.dev](https://vscode.dev)


<!-- END -->

## Summary

These are examples of some of the work we will be focusing on in the next 12-18 months. We continuously tune the plan based on feedback and we will provide more detail in each of our [monthly iteration plans](https://github.com/microsoft/vscode-python/labels/iteration-plan). We will develop our next roadmap in around 12 months from now. Please follow along and let us know what you think!
