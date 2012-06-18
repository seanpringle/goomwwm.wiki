
_Get out of my way, Window Manager!_

Goomwwm is an X11 window manager implemented in C as a cleanroom software project.

## Aims:

* Normal window stacking mode with normal mouse support.
* Keyboard-driven on-demand window tiling with smart placement.
* Fast, lightweight, stateless, minimally decorated, Xinerama-aware.
* EWMH support where ever possible.
* Avoid going down the virtual desktop route.
* Try to fix the Alt-Tab problem.

## Thoughts: Virtual Desktops

Virtual desktops exists to help the user manage multiple, separate tasks. Are they still a good idea, or can we do something better?

Arguments against:

* Modern apps are good at MDI, tabs, and tiling, even terminals (eg, see Yakuake).
* Splitting tasks over multiple desktops means the user has more to remember.
* Virtual Desktops don't seem to be aimed at "muscle memory" usage (maybe that's unfair?)

Questions to answer:

* Possibly virtual desktops are a merely a symptom of poor window switching options?
* Tags instead of desktops should be reviewed. Eg, dwm and friends.

## Thoughts: Window Switching

Window switching should be fast, easy, and automatic. Anything that interrupts the user's thought processes is bad. Muscle-memory solutions seem good?

Discussion:

* http://www.azarask.in/blog/post/solving-the-alt-tab-problem/
* http://cornercases.wordpress.com/2012/05/17/alt-backtick-is-awful/



## License

MIT/X11