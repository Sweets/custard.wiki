At the core of it all, custard manages windows based on commands that are sent to the named pipe/FIFO. This file is located at `/tmp/custard.fifo`, and expects a certain syntax for commands.

custardctl is bundled with custard, and is a script that will take command line arguments, and essentially convert them into a command that custard can understand and interpret to perform various actions.

# Using custardctl

The basic usage for custardctl is as follows: `custardctl [target] -[action] [arg]`. The target specifies if the action is specific to the window manager, a window, or a workspace. The action is self-explanatory, it is what you are wanting the WM to do, and the argument is extra information that may need to be supplied for the action to take place.

The specific targets, as well as possible actions and required arguments are listed below.

## custard

### Actions

#### `stop`

|Arguments|Output to FIFO|
|-|-|
|N/A|`+0.0.0;`|

Stops custard.

---

#### `focus`

|Arguments|Output to FIFO|
|-|-|
|`north`|`+0.2.0;`|
|`south`|`+0.2.1;`|
|`west`|`+0.2.2;`|
|`east`|`+0.2.3;`|

Redirect focus to a window in a cardinal direction.

---

Note: `custard` is the default target for custardctl, and does not need to be specified (e.g., running `custardctl -focus north` is perfectly fine, and is preferred even to running `custardctl custard -focus north`).

## window

### Actions

#### `move`

|Arguments|Output to FIFO|
|-|-|
|`north`|`+1.0.0;`|
|`south`|`+1.0.1;`|
|`west`|`+1.0.2;`|
|`east`|`+1.0.3;`|

Moves the focused window one unit on the grid in the given direction

---

#### `expand`

|Arguments|Output to FIFO|
|-|-|
|`north`|`+1.1.0;`|
|`south`|`+1.1.1;`|
|`west`|`+1.1.2;`|
|`east`|`+1.1.3;`|

Expands the focused window one unit on the grid in the given direction

---

#### `contract`

|Arguments|Output to FIFO|
|-|-|
|`north`|`+1.2.0;`|
|`south`|`+1.2.1;`|
|`west`|`+1.2.2;`|
|`east`|`+1.2.3;`|

Contracts the focused window one unit on the grid in the given direction

---

#### `relocate`

|Arguments|Output to FIFO|
|-|-|
|`N`|`+1.3.N;`|

Moves the focused window to the specified workspace

Note: N is the specified workspace (e.g. `custardctl window -relocate 1` outputs `+1.3.1;` to the FIFO, and moves the focused window to workspace 1)

---

#### `maximize`

|Arguments|Output to FIFO|
|-|-|
|N/A|`+1.5.0;`|

Resizes the window to take up all units on the grid

---

#### `minimize`

|Arguments|Output to FIFO|
|-|-|
|N/A|`+1.6.0;`|

Resizes the window to take up the default amount of units on the grid and moves to the default position on the grid

Note: the default position and size of windows is determined by the amount of rows and columns custard is configured with.

If there is an even number of rows, the default Y span is 2 units, otherwise the default is 1. If there is an even number of columns, the default X span is 2 units, otherwise the default is 1.

Windows are always position to be in the center of the screen by default, based on the default X and Y span values.

---

#### `close`

|Arguments|Output to FIFO|
|-|-|
|N/A|`+1.4.0;`|

Closes the focused window

---

## workspace

### Actions

#### `attach`

|Arguments|Output to FIFO|
|-|-|
|`N`|`+2.0.N;`|

Attaches the given workspace, if it is detached

Note: N is the specified workspace (e.g. `custardctl workspace -attach 1` outputs `+2.0.1;` to the FIFO, and attaches workspace 1)

---

#### `detach`

|Arguments|Output to FIFO|
|-|-|
|`N`|`+2.1.N;`|

Detaches the given workspace, if it is attached

Note: N is the specified workspace (e.g. `custardctl workspace -detach 1` outputs `+2.1.1;` to the FIFO, and detaches workspace 1)

---

#### `focus`

|Arguments|Output to FIFO|
|-|-|
|`N`|`+2.2.N;`|

Focuses on the given workspace, detaching any attached workspaces

Note: N is the specified workspace (e.g. `custardctl workspace -focus 1` outputs `+2.2.1;` to the FIFO, and focuses on workspace 1)

---

# Outputting commands to the FIFO manually

Should you ever need to output a command to custard's FIFO manually, find the required action above and use the `Output to FIFO`.

```
# Example, if we needed to focus on workspace #3 manually.
$ echo "+2.2.3;" > /tmp/custard.fifo
```