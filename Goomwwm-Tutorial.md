Goomwwm: Tutorial
=================

*   [First Steps](#start)
*   [The Default Screen](#defaultscreen)
*   [Launching an Application](#launching)
*   [Switching Windows](#switching)
    *   [Popup Switcher](#switcher)
    *   [Fast Switching](#fastswitch)
    *   [Other Switching](#otherswitch)
*   [Moving Windows](#moving)
    *   [Basic 3x3 Grid](#gridmove)
    *   [Snap to Edges](#snapmove)
*   [Resizing Windows](#resizing)
    *   [Growing and Shrinking](#grow)
    *   [Horizontal and Vertical Maximizing](#maxhv)
    *   [Horizontal and Vertical Tiling](#tiling)
    *   [Expanding and Contracting](#expand)
    *   [Swapping Positions](#swapping)
    *   [Splitting the Screen](#splitting)
    *   [Putting it all together!](#together)
*   [Window Tagging](#tagging)
*   [Config File](#config)
*   [Window Rules](#rules)
    *   [Examples](#rulexamples)
*   [Sloppy Focus](#sloppy)

First Steps
-----------

*   Make sure [dmenu](http://tools.suckless.org/dmenu) is installed (many Linux distros have a package).
*   Decide how to [start goomwwm](start) on your system.

Below, we will refer to the **Mod** key. By default, this means Mod4 which is usually the left Windows key. When we say **Mod-key**, it means first press and hold down **Mod**, then press **key**, then release both.

The Default Screen
------------------

After starting goomwwm, you should see a blank screen! A small greeting message will appear in the bottom right corner to let you know goomwwm is alive.

![tutorial-greeting](https://github.com/seanpringle/goomwwm/assets/37839445/a9e51c5a-bf52-48c4-9316-82dd70a2d152)

There are no built-in panels, icons, or desktop menus. The screen background is not set by goomwwm either; it will be the default X cross hatch pattern or whatever desktop graphic was placed there by your login manager.

In the screenshots here, the X background was made plain black and the mouse pointer nicer by running:

    xsetroot -solid black
    xsetroot -cursor_name left_ptr
    

This sort of thing is often done in .xinitrc beforehand.

Launching an Application
------------------------

Pres **Mod-x**. A dmenu window will appear at the top of the screen and list every application in your $PATH.

![tutorial-dmenu](https://github.com/seanpringle/goomwwm/assets/37839445/49741f22-9c1f-4cf7-88fe-2974efafc128)

Start typing the name of an application you wish to start, for example **xterm**. As you type, dmenu will reduce the list of options to show only those containing the characters you have input. Once the list is small enough, use the arrow keys to select the correct application. Finally, press the return (or enter) key to start the selected application.

![tutorial-xterm-1](https://github.com/seanpringle/goomwwm/assets/37839445/ac28d6a0-25f9-480f-9199-a8a49e505d7b)

Start another xterm window. Notice that the active window with keyboard focus has a blue border while inactive windows have a gray border. This is all the decoration windows ever get, except for a some small coloured squares you might spot flashing briefly in window corners; these are just a visual feedback aid.

> To close the active window, use **Mod-Escape**.

Switching Windows
-----------------

### Popup Switcher

Obviously you can use the mouse to click on any window to activate and raise it, just like most popular stacking window managers. For keyboard based window switching many environments use _Alt-Tab_ to switch via some sort of visual most-recently-used list. goomwwm uses **Mod-Tab** to give you a window list which can be used in a similar way to dmenu: you can type to filter the list, use the arrow keys to navigate, and press return to select a window.

![tutorial-switching-1](https://github.com/seanpringle/goomwwm/assets/37839445/95d04e89-7fc9-4202-95b1-c167a2649ad8)

### Fast Switching

*   Use **Mod-c** to cycle through a stack of windows underneath the active window.
*   Switch by _direction_ to visible windows using **Mod-i,j,k,l** to go up, left, down, and right respectively (like arrow keys).
*   Minimize a window with **Mod-/** (slash). You can restore it using the **Mod-Tab** switcher, or with an external panel or taskbar.

### Other Switching

You're also free to use your favourite EWMH-friendly panel, dock, or taskbar. These should work normally with goomwwm.

> For yet more window switching options, see the [man page](manpage), specifially, the **\-1** through **\-9** command line options.

Moving Windows
--------------

As with any stacking window manager, the mouse can be used to move windows. But, since goomwwm has no title bars to grab, we must use the **Mod** key with the mouse buttons. Press **Mod-Button1** on the xterm window and drag it around.

### Basic 3x3 Grid

Great, so the mouse works! But, goomwwm's strength lies with the keyboard. Play with **Mod-Left** and **Mod-Right** (the arrow keys). The xterm should move horizontally across the screen. Notice that the three positions are aligned-left, centered, and aligned-right.

![tutorial-xterm-2](https://github.com/seanpringle/goomwwm/assets/37839445/760ebab1-7470-4e36-883d-a832721bc3e0)
![tutorial-xterm-1](https://github.com/seanpringle/goomwwm/assets/37839445/32cde997-3b0a-40c0-86b2-54277c79292b)
![tutorial-xterm-3](https://github.com/seanpringle/goomwwm/assets/37839445/4c6f5d96-4ccb-4ff1-8729-4745ee7b8e68)

As you may have guessed, **Mod-Up** and **Mod-Down** do the same vertically.

![tutorial-xterm-4](https://github.com/seanpringle/goomwwm/assets/37839445/3fc417e1-8db5-46a6-936f-4422c46e6b8b)
![tutorial-xterm-1](https://github.com/seanpringle/goomwwm/assets/37839445/89726a9a-745c-4521-b9f7-32c783a3e407)
![tutorial-xterm-5](https://github.com/seanpringle/goomwwm/assets/37839445/4a543284-aef0-45d0-8058-e5888b32b958)

> If you have a **multi-head** setup, the same Mod-Left/Right/Up/Down will move windows between monitors.

### Snap to Edges

Open two or more xterm windows and play with **Mod-Shift-Left**/Right/Up/Down. The active window should move around snapping to the edges of other windows and the screen. Notice that both leading and trailing edges of the active window will snap in turn.

[](tutorial-xterm-16.jpg)[](tutorial-xterm-17.jpg)[](tutorial-xterm-18.jpg)
![tutorial-xterm-16](https://github.com/seanpringle/goomwwm/assets/37839445/a61ac24f-dac5-4188-9a28-b21a815137c0)
![tutorial-xterm-17](https://github.com/seanpringle/goomwwm/assets/37839445/3a1801a2-7918-48a8-b152-17f437ecd22e)
![tutorial-xterm-18](https://github.com/seanpringle/goomwwm/assets/37839445/c0a422de-61d5-4846-bf49-3c9e235fee5f)

> Window layout changes can be undone with **Mod-u**, up to ten steps back. If you make a mistake, just undo it.

Resizing Windows
----------------

### Growing and Shrinking

Using the mouse again: **Mod-Button3** will resize a window however you like.

Using the keyboard, center the xterm and try **Mod-PageUp** and **Mod-PageDown**. The xterm should grow through four basic sizes:

*   1/9th of screen size (1/3 width, 1/3 height)
*   1/4th of screen size (1/2 width, 1/2 height)
*   4/9th of screen size (2/3 width. 2/3 height)
*   Full screen

[](tutorial-xterm-6.jpg)[](tutorial-xterm-7.jpg)[](tutorial-xterm-8.jpg)
![tutorial-xterm-6](https://github.com/seanpringle/goomwwm/assets/37839445/fb1c99c6-8d53-4aac-87ad-1f4853ff5f0e)
![tutorial-xterm-7](https://github.com/seanpringle/goomwwm/assets/37839445/837b7117-19e2-4bdd-8a26-677078e4e91a)
![tutorial-xterm-8](https://github.com/seanpringle/goomwwm/assets/37839445/a74389f3-2f31-4eb6-9367-144168f14d26)

You can imagine full screen, right? :-)

Combine these sizes with moving around the 3x3 grid. You might notice some window tiling starting to happen, but we'll get to that below...

> If you need even finer incremental resizing, try out **Mod-Shift-PageUp** and **Mod-Shift-PageDown**.

### Horizontal and Vertical Maximizing

Resize the xterm to 1/4th screen size and center it. Now press **Mod-End** several times. The xterm should toggle between its current width and maximum width.

[](tutorial-xterm-7.jpg)[](tutorial-xterm-9.jpg)
![tutorial-xterm-7](https://github.com/seanpringle/goomwwm/assets/37839445/d33ca416-fb60-4940-b8a0-35541cf9071a)
![tutorial-xterm-9](https://github.com/seanpringle/goomwwm/assets/37839445/eb206292-01e0-4d1a-80ef-a3aa6e897a2a)

Of course, **Mod-Home** does the same for maximum height:

[](tutorial-xterm-7.jpg)[](tutorial-xterm-10.jpg)
![tutorial-xterm-7](https://github.com/seanpringle/goomwwm/assets/37839445/5493f71f-47f3-44d2-bcd7-abd033b1f903)
![tutorial-xterm-10](https://github.com/seanpringle/goomwwm/assets/37839445/f1d6d2df-9556-4638-9c37-f2e302b89f6f)

Now try growing and shrinking the xterm while H-max or V-max is active. Notice how the maximized states are respected, allowing new combinations of width and height.

> You might notice more coloured squares flashing in window corners when toggling settings. Green means **on**. Red means **off**.

### Horizontal and Vertical Tiling

Bouncing windows around the 3x3 grid and using the fixed size increments allows a simple form of [window tiling](https://en.wikipedia.org/wiki/Tiling_window_manager). But, sometimes more complex layouts are needed. Start two xterm windows of the _same size_ and place them in the _same position_ on screen. Now press **Mod-h**. The windows horizontally tile within the same space:

[](tutorial-xterm-7.jpg)[](tutorial-xterm-11.jpg)
![tutorial-xterm-7](https://github.com/seanpringle/goomwwm/assets/37839445/23241673-648b-4679-a519-4ad21773da36)
![tutorial-xterm-11](https://github.com/seanpringle/goomwwm/assets/37839445/2c738123-4adf-4dae-ad4a-548ba7410c88)

The same may be done for vertical tiling with **Mod-v**. Reverse tiling -- untiling? -- can be done with **Mod-Shift-h**/**v**.

Tiling is not just limited to two windows: any number of windows with the same tag, position, and size will tile.

### Expanding and Contracting

The secret weapon for more complex tiling is window expansion and contraction. Start two xterm windows and place them in different, _non-overlapping_ positions. Focus one, and press **Mod-Return** (enter key). The xterm should expand to fill the surrounding empty space.

[](tutorial-xterm-12.jpg)[](tutorial-xterm-13.jpg)
![tutorial-xterm-12](https://github.com/seanpringle/goomwwm/assets/37839445/475f547f-bdda-4a44-a0ad-fbad8ff9c283)
![tutorial-xterm-13](https://github.com/seanpringle/goomwwm/assets/37839445/be2b26dd-b9a9-4b69-b018-a2c63b210eac)

This works for any number of windows with just one rule: _windows that are fully visible will not be obscured_. Windows that are partially obscured are considered empty space, and may be covered by the expanded window.

Contracting a window with **Mod-BackSpace** is a litter trickier. The window will shrink until it finds a contiguous empty space within its original area. If it completely obscures the empty space initially, you may have to roughly center it over the gap.

[](tutorial-xterm-14.jpg)[](tutorial-xterm-15.jpg)
![tutorial-xterm-14](https://github.com/seanpringle/goomwwm/assets/37839445/bb5db06d-b821-4040-9911-7b5315e03538)
![tutorial-xterm-15](https://github.com/seanpringle/goomwwm/assets/37839445/d2f83969-fe1f-4c45-ae40-325a673a98f2)

> Windows can also be _duplicated_. Place the active window over another and press **Mod-d**; it will resize to match.

### Swapping Positions

Pure-tiling window managers generally have some way of quickly swapping windows between tiles. This makes it easy to have a large **master** area and a smaller **stacking** area, and to swap windows in and out of the _master_ area.

Goomwwm can do this too, but without requiring strict tiling layouts. Open two windows, make them different sizes, and tile them edge to edge. Now experiment with **Mod-Shift-i**/**j**/**k**/**l** treating i/j/k/l like arrow keys. The two windows will swap their positions and sizes.

[](tutorial-swap-1.jpg)[](tutorial-swap-2.jpg)
![tutorial-swap-1](https://github.com/seanpringle/goomwwm/assets/37839445/fa770efa-cfcc-4ff5-ac19-4bdb0d9ac904)
![tutorial-swap-2](https://github.com/seanpringle/goomwwm/assets/37839445/a7f08525-87cd-43a9-9908-080e697157a2)

This also works like a toggle in most cases; ie, _swapping back_ should choose the same two windows.

### Splitting the Screen

Besides fanatical neatness, there are two common reasons to tile windows:

1.  Comparing two windows side by side (documents, web pages, images, etc). Usually a 50/50 screen split is needed because both windows are equally important.
2.  Working on a main task while monitoring one or more secondary tasks. In this case a 66/34 screen split is nicer allowing more space for the main task.

It also seems likely that most people split their screen horizontally because of our modern wide-screen monitors.

Try out **Mod-\[** (left square bracket) and **Mod-\]**. These keys make the active window large (66% screen width), vertically maximized, and place it on the left and right respectively. Because V-max is turned on, **Mod-PageUp** and PageDown can then be used to quickly change the width. An easy way to start off your tiling layout!

### Putting it all together!

The following layouts were created entirely using the keyboard. Once you get used to the controls, the process is at least as fast as most manual tiling window managers, and probably much faster than anything you can do with the mouse.

[](tutorial-layout-1.jpg)[](tutorial-layout-2.jpg)[](tutorial-layout-3.jpg)[](tutorial-layout-4.jpg)
![tutorial-layout-1](https://github.com/seanpringle/goomwwm/assets/37839445/b85f8ce6-9d1a-458b-945a-3bc9e1e1a48e)
![tutorial-layout-2](https://github.com/seanpringle/goomwwm/assets/37839445/6d8abd63-c56a-4c0d-8afa-0d6ca6ce30a6)
![tutorial-layout-3](https://github.com/seanpringle/goomwwm/assets/37839445/0b267485-fec7-4d3c-bfc8-ca573de8638e)
![tutorial-layout-4](https://github.com/seanpringle/goomwwm/assets/37839445/02131e90-8b05-4df9-bb4a-84b5ba2f326a)

Who ever thought a stacking window manager couldn't tile? :-)

Window Tagging
--------------

Tagging windows in goomwwm is quite similar to the way [dwm](http://dwm.suckless.org/) does it. It's a method of grouping windows so they can be raised _en masse_, and particularly effective because windows can be in more than one tag. EWMH pagers see tags as desktops, which is actually a perfectly fine way to think about and use them at first, but you will soon notice differences, and possibilities!

There are nine numeric tags selected by **Mod-F1** through **Mod-F9**. There is always a _current tag_ which is simply the last one you selected. New windows get automatically assigned to the current tag. **Mod-t** toggles a window's membership of the current tag.

> Raising tags, unlike desktops, simply raises all windows in the tag group without hiding everything else. Use **Mod-o** to show only windows in the current tag.

Config File
-----------

All goomwwm options can be specified on the command line, so a config file can be as simple as a bash script. But, for convenience, goomwwm will also look for and load **~/.goomwwmrc** at startup.

Config file format is as follows:

*   Each line sets a command line option:
    *   Options have their leading hyphen (-) removed.
    *   Arguments do not need quoting.
*   Comment lines start with a hash (#) symbol.
*   Empty lines are fine.

For example, consider the following command line:

    goomwwm -border 3 -modkey "control,mod1" -1 firefox -2 konsole
    

The equivalent config file would be:

    border 3
    modkey control,mod1
    1 firefox
    2 konsole
    

For all possible options and arguments, see the [man page](manpage).

Window Rules
------------

Rules allow windows to be automatically configured when they first start, such as:

*   Tag a window.
*   Ignore a window completely.
*   Preset a window's size and position.
*   Prevent a window from stealing focus, or require it to do so.
*   Preset EWMH states like: fullscreen, above, below, sticky, maximize\_horz/vert.

Rules match windows based on WM\_CLASS, application name, or window title.

### Examples

**firefox** always in tag 9:

    goomwwm -rule "firefox tag9"
    

**xterm** covering the right half of the screen:

    goomwwm -rule "xterm right,medium,maximize_vert"
    

**pidgin** never stealing focus and stacking on the bottom right:

    goomwwm -rule "pidgin block,bottom,right,small"
    

**xfce4-notifyd** alerts never managed nor stealing focus:

    goomwwm -rule "xfce4-notifyd ignore"
    

See the [man page](manpage) for a list of all available rules.

Sloppy Focus
------------

By default, goomwwm uses click-to-focus. To use sloppy focus mode, start goomwwm with:

    goomwwm -focusmode sloppy
    

This changes behavior in three ways:

1.  Focus changes when the mouse pointer enters a window.
2.  Windows do not automatically raise on focus. You have to **Mod-Click** to raise a window.
3.  When using keyboard driven focus changes, the mouse pointer will warp to the active window.

There is also a variant to limit focus change to the current tag:

    goomwwm -focusmode sloppytag
    

To customize this behavior further, see the [man page](manpage).