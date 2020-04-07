[IPyWidgets](https://ipywidgets.readthedocs.io/en/latest/user_guide.html) (both the default and custom widgets) are supported.

### Basic classes involved
There are some basic parts involved in IPyWidgets support

#### Extension side
On the extension side, there's a number of classes involved in talking to jupyter:

![notebook arch](images/jupyter_notebook.png)

IPyWidgets is supported by rewiring the WebSocket in the picture above like so:

![socket override](images/jupyter_ipywidget_socket.png)

### Kernel Syncing
### Loading 3rd party source
### Debugging this mess
