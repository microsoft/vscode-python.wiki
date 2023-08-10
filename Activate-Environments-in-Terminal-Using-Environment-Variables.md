Python extension now activates selected environment in terminal without sending any activation commands ([#11039](https://github.com/microsoft/vscode-python/issues/11039)). Traditionally, terminal prompts are generally used to indicate whether a Python env is currently activated in terminal:

![image](https://github.com/microsoft/vscode-python/assets/13199757/0c96d87c-7e06-4e2e-bb32-d3834b45b1c2)

However now, in some cases, the indicator might not be present at all. Nonetheless, please be assured that the environment is still activated.

Pro tips:

- You can hover over the terminal tab to see which environment is currently activated in terminal:

    <img src="https://github.com/microsoft/vscode-python/assets/13199757/b8e43b02-0794-49b5-9353-050714ca2bf5" width=500 />

- Click "Show environment contributions" if you're interested in which specific environment variables were applied to activate this terminal:

    ![image](https://github.com/microsoft/vscode-python/assets/13199757/ac24828b-50f3-4635-b696-f7bfefa3a3ea)

