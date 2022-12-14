# Choose your own 🐜 adventure!

- VS Code on the desktop?
  - Does the Python extension at least load?
    - [Yes](#the-extension-loads)
    - [No](#the-extension-wont-even-start)
- VS Code on the web? (i.e. [vscode.dev](https://vscode.dev/) or [github.dev](https://github.dev/))
  - [Yes](#web) (short answer: click [here](https://github.com/microsoft/vscode-python/issues/new/))
- `raise RuntimeError("you should never reach here ...")`

# Desktop

## The extension loads

1. Run the `Python: Report Issue...` command from the [command palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette) (**note**: the "Python" part of that command is **IMPORTANT** as this is **not** `Help: Report Issue...`; that's a different command!).
2. Notice the new window that looks something like the following (the text in the "Steps to Reproduce" section may be different, but there will be _some_ text prefilled):

![Screenshot of the "Report Issue" window opened via the `Python: Report Issue...` command](https://user-images.githubusercontent.com/54418/145110420-811310d5-323a-4bf3-be6d-52810ec51e4e.png)

3. Fill in the details of the bug where there are `XXX` markers (you will have a chance to add screenshots and GIFs momentarily).
4. Click the green `Create on GitHub` button.
5. Attach any screenshots or GIFs to help explain the bug you are experiencing.
6. Submit the issue on GitHub.

### Performance issue

Please attach a [CPU profile of your running extensions](https://github.com/Microsoft/vscode/wiki/Performance-Issues#profile-the-running-extensions) to the issue after you create it.


## The extension won't even start

1. Run the `Help: Report Issue...` command from the [command palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette).
2. Notice the new window that looks something like the following (notice the empty "Steps to Reproduce" which separates this command from `Python: Report Issue...`):

![Screenshot of the "Report Issue" window opened via the `Help: Report Issue...` command](https://user-images.githubusercontent.com/54418/145116178-a159d6b6-2811-4a71-9c3d-a93e002bf5ee.png)

3. Set `File on` to `An extension`.
4. Set `Extension` to `Python`.
5. Fill in `Title` and `Steps to Reproduce`.
6. Click the green `Create on GitHub` button.
7. Add any screenshots or GIFs to the issue.
8. Submit the issue on GitHub.

# Web

Create a new issue by following [this link](https://github.com/microsoft/vscode-python/issues/new/).

***

[Short link to this page](https://aka.ms/pvsc-bug)
