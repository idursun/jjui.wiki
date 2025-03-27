# Op Log
You can switch to op log view by pressing `o`. 

Op log view is limited to 100 operations to load relatively instantly. 

You can use the preview window (opened by pressing `p`) to display the contents of the selected operation.

Pressing `r` will restore the working directory to the state of that operation, essentially executing `jj op restore <operationid>`. You can always undo this operation by pressing `u`.

![GIF](https://github.com/idursun/jjui/wiki/gifs/jjui_oplog.gif)