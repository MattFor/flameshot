# The span patch

This fork is Flameshot with one change: on X11 the selection overlay covers every monitor again, so
one selection can cross from one monitor to the next. Flameshot 14 dropped that and asks which
monitor to capture instead ([#4894](https://github.com/flameshot-org/flameshot/issues/4894)). When
upstream brings it back, this fork is retired.

The change is in `src/utils/screengrabber.cpp` (`selectMonitorAndCrop` keeps the whole desktop) and
`src/widgets/capture/capturewidget.cpp` (the overlay spans the desktop). It applies when
"Capture Active Monitor" is off. With it on, the overlay opens on the monitor under the cursor, as
upstream. Wayland is unchanged.

To span every monitor, the overlay bypasses the window manager, as Flameshot 13 did. Some window
managers then do not give it the keyboard focus. Focus it with `xdotool windowfocus`.

## Keeping it current

```sh
fork/update
```

That fast-forwards to what is published and merges the newest upstream release. Then it builds,
installs into `~/.local` and pushes the merge. When the install is already current, it does
nothing. On the other machine, the same command pulls the merge and installs it.

It needs cmake, ninja, a C++ compiler and the Qt 6 base, tools and SVG development files. Keep the
distribution's Flameshot package installed for its libraries: the build in `~/.local` takes
precedence over it.

## Going back to stock Flameshot

```sh
xargs rm -f < build/install_manifest.txt
```

The distribution's package then takes over again.
