# Choose your own 🐜 adventure!

This page outlines how to file a bug on the Python extension. If you are facing an issue with the [Python Debugger](https://github.com/microsoft/vscode-python-debugger), you can follow the same steps outlined below, but use "Python Debugger" as the extension name in the `Report Issue` command (`Python Debugger: Report Issue...`). 

 
- VS Code on the desktop?
  - Does the Python extension at least load?
    - [Yes](#the-extension-loads)
    - [No](#the-extension-wont-even-start)
- VS Code on the web? (i.e. [vscode.dev](https://vscode.dev/) or [github.dev](https://github.dev/))
  - [Yes](#web) (short answer: click [here](https://github.com/microsoft/vscode-python/issues/new/))
- `raise RuntimeError("you should never reach here ...")`

# Desktop

## The extension loads

1. Run the `Python: Report Issue...` command from the [command palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette) (**note**: If the command is missing, please follow the [instructions below](https://github.com/microsoft/vscode-python/wiki/Reporting-a-bug#the-extension-wont-even-start))

![Screenshot of the "Report Issue" window opened via the `Python: Report Issue...` command](https://user-images.githubusercontent.com/54418/145110420-811310d5-323a-4bf3-be6d-52810ec51e4e.png)

3. Fill in the details of the bug where there are `XXX` markers (you will have a chance to add screenshots and GIFs momentarily).
4. Click the green `Create on GitHub` button.
5. Attach any screenshots or GIFs to help explain the bug you are experiencing.
6. Submit the issue on GitHub.


### Gathering Detailed Logs

1. Run `Developer: Set Log Level...` from the Command Palette.
2. Select `Trace`.
3. Run `Developer: Reload Window`.
4. Reproduce the problem.
5. Open the Output panel (`View` → `Output`) and select `Python` in the dropdown.
6. Copy the output and attach it to the issue.

Tip: Logs can contain file paths or environment details. Please review/redact secrets before sharing.

After collecting logs, you can set the log level back to `Info` (or your preferred level).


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
