goomwwm: _Get out of my way, Window Manager!_

Goomwwm is an X11 window manager implemented in C as a cleanroom software project.

## Aims:

* Fast, lightweight, stateless, minimally decorated, Xinerama-aware, EWMH wherever possible.
* Normal window stacking mode with mouse support: move/resize, click-to-focus.
* **Keyboard-driven window move/resize with pseudo-tiling.**
* Use the Windows key (Mod4, Super) for all key combos. As OSX uses Cmd.
* **Smart window placement, enough that window move/resize is simply intuitive.**
* Fix the generally prevalent Alt-Tab window switching problem.
* POSSIBILITY: Avoid going down the virtual desktop route?

## Observations on Window Managers:

* Various X11 window managers (or full desktop environments) can do some of the above, but there seem to always be quirks or outright bugs (wmctrl helps). The tiling window managers all have fairly strict designs that each appeal to a small group but never the masses (this is not necessarily bad?)
* MS Windows has always been able to tile windows, but it needs mouse interaction and has fairly inflexible layout options without third-party tools.
* Apple OSX has intelligent window placement, but maximize/minimize is inconsistent across different apps. Third-party tools are needed almost always.

## Thoughts: Window Move/Resize with Keyboard

* Divide the screen into a virtual 3x3 grid.
* MODKEY + Left/Right/Up/Down moves active window in the 3x3 grid.
* Window base sizes are:
    * 1/9th of screen, 1/3 width, 1/3 height
    * 1/4th of screen, 1/2 width, 1/2 height
    * 4/9th of screen, 2/3 width, 2/3 height
    * Full screen
    * (or any combination of above widths/heights)
    * (... or any size at all when using mouse.)
* MODKEY + PageUp/PageDown increase and decrease window size through above increments.
* MODKEY + Home/End increase only height increments. MODKEY + Insert/Delete do width.
* EWMH _NET_WM_STATE_MAXIMIZED_HORZ and _VERT supported.

The keyboard-driven window sizes plus various controls allow many combinations and layouts for "tiling", while remaining a stacking/floating window manager.

Mouse-driven sizing could co-operate with intelligent snap to size-increment and/or window edge.

## Thoughts: Window Move/Resize with Mouse

Pretty standard fair. As we're minimalist for now with no title bars to grab, need a MODKEY:

* MODKEY + Button1 moves window.
* MODKEY + Button3 resizes window.
* Windows snap to screen edges (maybe other windows too?)
* Windows can be partially off screen on any edge.

## Thoughts: Window Switching

Window switching should be fast, easy, and automatic. Anything that interrupts the user's thought processes is bad. Muscle-memory solutions seem good?

* Traditional Alt-Tab switching in most-recently-used order is only useful for the top two windows.
* OSX Expose is not the final answer, as it is not a muscle-memory solution.
* Gnome-shell/Unity solutions fit somewhere between the above.

### Discussion:

* http://www.azarask.in/blog/post/solving-the-alt-tab-problem/
* http://cornercases.wordpress.com/2012/05/17/alt-backtick-is-awful/

### Ideas: 

#### Commonly Used Windows

MODKEY + Number(0-9) uses a user-supplied application name for a case-insensitive search of WM_CLASS, binary name, and window title. If found, raise and focus. If not found, start the app.

* Command line example: -1 chromium -2 firefox -3 thunar -4 pidgin

This seems to work fine with most modern apps that set WM_CLASS nicely, and/or add their name to the end of window titles.

#### General Window Switcher

MODKEY + Tab could shows a list of windows in most-recently-used order. Similar to traditional Alt-Tab, but:

* Showing: Icon, WM_CLASS, and full title.
* Searchable by WM_CLASS or title.
* Vertical list is easier to read quickly.

For starters, use a vertical dmenu-driven list.

* http://code.google.com/p/superswitcher/ was a good idea, but it has bugs.
* http://www.ntwind.com/software/vistaswitcher.html is a nice design.

## Thoughts: Virtual Desktops

Virtual desktops exist to help the user manage multiple, separate tasks. Are they still a good idea, or can we do something better?

* Modern apps are good at MDI, tabs, and tiling, even terminals (eg, Yakuake).
* Splitting tasks over multiple desktops means the user has more to remember, and forget.
* Possibly virtual desktops are a merely a symptom of poor window switching options?
* Using tags instead of desktops should be reviewed. Eg, dwm and friends.

## License

MIT/X11