VS Code tries to provide project-wide IntelliSense for Python. However, there are some cases where VS Code is limited to working only with your currently opened files and is unable to load the other files that make up your Python project.

This can happen in a few instances:

- You are working with Python code on [github.dev](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor) and VS Code is running in the browser.
- You open a file from a virtual file system (such as when using the [GitHub Repositories](https://marketplace.visualstudio.com/items?itemName=GitHub.remotehub) extension).
- The project is currently loading. Once loading completes, you will start getting project-wide IntelliSense for it.
In these cases, VS Code's IntelliSense will operate in partial mode. Partial mode tries its best to provide IntelliSense for any JavaScript or TypeScript files you have open, but is limited and is not able to offer any cross-file IntelliSense features.