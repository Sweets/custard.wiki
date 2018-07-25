At the core of it all, custard manages windows based on commands that are sent to a socket. This file is located at `/tmp/custard.sock`, and expects a certain syntax for commands.

custardctl is bundled with custard, and is a script that will take command line arguments, and essentially convert them into a command that custard can understand and interpret to perform various actions.

# Using custardctl

The basic usage for custardctl is as follows: `custardctl [target] --[action] [arg1] [arg2]`. The target specifies if the action is specific to the window manager, a window, or a workspace. The action is self-explanatory, it is what you are wanting the WM to do, and the argumenst are extra information that may need to be supplied for the action to take place.

The specific targets, as well as possible actions and required arguments are listed below.

## custard

### Actions

#### `halt`

|Arguments|Output to socket|
|-|-|
|N/A|`custard halt`|

Stops custard.

---

#### `configure`

|Arguments|Output to socket|
|-|-|
|`N M`|`custard configure N M`|

Configures custard.

---

Note: `custard` is the default target for custardctl, and does not need to be specified (e.g., running `custardctl --configure groups 5` is perfectly fine, and is preferred even to running `custardctl custard --configure groups 5`).

## window

### Actions

#### `move`

|Arguments|Output to socket|
|-|-|
|`north`|`window move 0`|
|`northwest`, `north-west`, `north_west`|`window move 4`|
|`northeast`, `north-east`, `north_east`|`window move 5`|
|`south`|`window move 1`|
|`southwest`, `south-west`, `south_west`|`window move 6`|
|`southeast`, `south-east`, `south_east`|`window move 7`|
|`west`|`window move 2`|
|`east`|`window move 3`|

Moves the focused window one unit on the grid in the given direction

---

#### `expand`

|Arguments|Output to socket|
|-|-|
|`north`|`window expand 0`|
|`northwest`, `north-west`, `north_west`|`window expand 4`|
|`northeast`, `north-east`, `north_east`|`window expand 5`|
|`south`|`window expand 1`|
|`southwest`, `south-west`, `south_west`|`window expand 6`|
|`southeast`, `south-east`, `south_east`|`window expand 7`|
|`west`|`window expand 2`|
|`east`|`window expand 3`|
|`all`|`window expand 8`|

Expands the focused window one unit on the grid in the given direction

---

#### `contract`

|Arguments|Output to socket|
|-|-|
|`north`|`window contract 0`|
|`northwest`, `north-west`, `north_west`|`window contract 4`|
|`northeast`, `north-east`, `north_east`|`window contract 5`|
|`south`|`window contract 1`|
|`southwest`, `south-west`, `south_west`|`window contract 6`|
|`southeast`, `south-east`, `south_east`|`window contract 7`|
|`west`|`window contract 2`|
|`east`|`window contract 3`|
|`all`|`window contract 8`|

Contracts the focused window one unit on the grid in the given direction

---

#### `raise`

|Arguments|Output to socket|
|-|-|
|N/A|`window raise`|

Puts the window to the top of the stack

---


#### `lower`

|Arguments|Output to socket|
|-|-|
|N/A|`window lower`|

Puts the window to the bottom of the stack

---

#### `attach_to_group`

|Arguments|Output to socket|
|-|-|
|`N`|`window attach_to_group N`|

Attaches the given window to a group, if it is detached

Note: N is the specified group (e.g. `custardctl window --attach_to_group 1` outputs `window attach_to_group N` to the socket, and attaches the focused window to group 1)

---

#### `detach_from_group`

|Arguments|Output to socket|
|-|-|
|`N`|`window detach_from_group N`|

Detaches the given window from a group, if it is attached

Note: N is the specified group (e.g. `custardctl window --detach_from_group 1` outputs `window detach_from_group N` to the socket, and detaches the focused window from group 1)

---

#### `close`

|Arguments|Output to socket|
|-|-|
|N/A|`window close`|

Closes the focused window

---

#### `relocate` (deprecated)

|Arguments|Output to FIFO|
|-|-|
|`N`|N/A|

Moves the focused window to the specified workspace

---

#### `maximize` (deprecated)

|Arguments|Output to socket|
|-|-|
|N/A|N/A|

Resizes the window to take up all units on the grid

---

#### `minimize` (deprecated)

|Arguments|Output to socket|
|-|-|
|N/A|N/A|

Resizes the window to take up the default amount of units on the grid and moves to the default position on the grid

Note: the default position and size of windows is determined by the amount of rows and columns custard is configured with.

If there is an even number of rows, the default Y span is 2 units, otherwise the default is 1. If there is an even number of columns, the default X span is 2 units, otherwise the default is 1.

Windows are always position to be in the center of the screen by default, based on the default X and Y span values.

## group

### Actions

#### `attach`

|Arguments|Output to socket|
|-|-|
|`N`|`group attach N`|

Attaches the given group, if it is detached

Note: N is the specified group (e.g. `custardctl group --attach 1` outputs `group attach N` to the socket, and attaches group 1)

---

#### `detach`

|Arguments|Output to socket|
|-|-|
|`N`|`group detach N`|

Detaches the given group, if it is attached

Note: N is the specified group (e.g. `custardctl group --detach 1` outputs `group detach 1` to the socket, and detaches group 1)

---

#### `focus`

|Arguments|Output to socket|
|-|-|
|`N`|`group focus N`|

Focuses on the given group, detaching any attached groups

Note: N is the specified group (e.g. `custardctl group --focus 1` outputs `group focus 1` to the socket, and focuses on group 1)
