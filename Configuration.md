custard is configured via a set of custardctl commands. These commands can be run at any time during custard's runtime.

There are fifteen modifiable settings within custard. Each setting is changed with the `--configure` flag in custardctl.

## Configuring the virtual grid

custard creates a virtual grid that windows are moved and sized about. By default, there is only two rows and three columns. The grid may also be offset from the top, left, right, or bottom of the screen, as well as create gaps between windows.

The settings related to the virtual grid, as well as their default values, are listed below.

|Setting|Default Value|Possible Values|
|-|-|-|
|`grid_rows`|2|Any positive integer|
|`grid_columns`|3|Any positive integer|
|`grid_gap`|0|Any positive integer|
|`grid_margin_top`|0|Any positive integer|
|`grid_margin_bottom`|0|Any positive integer|
|`grid_margin_left`|0|Any positive integer|
|`grid_margin_right`|0|Any positive integer|

Note that in custard, gaps are called margins. `grid_margin_top`, `grid_margin_bottom`, `grid_margin_left` and `grid_margin_right` all offset the virtual grid from the sides of the screen.


## Window Borders

### Types and sizes

Windows can have one of four border types, as well as a specific size.

If the border size is `Single`, the total border size is that value of `border_outer_size`.

|Setting|Default value|Possible values|
|-|-|-|
|`border_type`|0|Any positive number less than 4|
|`border_inner_size`|0|Any positive number|
|`border_outer_size`|0|Any positive number|

### Border colors

Borders can use up to three different colors depending on the border type. You can also swap colors using the invert color setting, but a specific set of conditions applies to how this setting works based on the used border type.

|Setting|Default value|Possible values|Conditions|
|-|-|-|-|
|`border_focused_color`|`#FFFFFF`|0x000000 - 0xFFFFFF|Only shown when a window is focused|
|`border_unfocused_color`|`#676767`|0x000000 - 0xFFFFFF|Only shown when a window is not focused|
|`border_background_color`|`#000000`|0x000000 - 0xFFFFFF|Only shown if the border type is either `Double` or `Triple`|
|`border_invert_colors`|`False`|`True` or `False`|Conditions outlined below|

If `invert_colors` is set to `True`, then custard will swap the focused and unfocused colors. If the border type is set to `Single`, this setting will swap the focused color with the background color. If the border type is set to either `Double` or `Single`, then the setting will swap based on the focused state. If a given window is focused, the background and focused colors are swapped, and if a given window is not focused, the background and unfocused colors are swapped.

## Miscellaneous

|Setting|Default value|Possible values|Description
|-|-|-|-|
|`debug_mode`|`False`|`True`, `False`|Outputs debug information to STDERR|
|`groups`|2|Any positive integer that is greater than 0 and less than 17|The number of groups that are usable|