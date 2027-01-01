# x-lib-window

Windows for [x-lang](https://github.com/jonruttan/x-lang), written in x: a
picture shown in a window, its keys, mouse and gamepad, and its sound. Three
front ends answer one message set, so a program written to `Sdl` runs on any
of them.

x-lib-window holds the bundle `window`. It is a library: it has modules and
no entry, so there is nothing to start with `x -l`. A program imports what it
uses.

```x
(import window/sdl)
(Sdl available?)
```

## Modules

| Module | Class | |
|---|---|---|
| `window/sdl` | `Sdl` | a window, its events and its sound through the host's SDL3, loaded with dlopen |
| `window/web` | `Web` | the same messages in a browser tab, over a WebSocket, with nothing outside x |
| `window/linux` | `Linux` | the same messages on the Linux console: the framebuffer, input devices and ALSA |

`poll` answers which keys are pressed. A program that takes text asks for
what they type as well, by the keyboard's own layout:

```x
(Sdl text! win #t)
(Sdl poll)   ; ('key-down 50 1 #f), then ('text "@")
```

## Using it

Installed under x's `bundles/` directory, an import of a `window/` module
finds it with nothing declared:

```sh
make install
```

A bundle that depends on it says so in its `bundle.xon`:

```x
(requires-bundle "window" "v0.1.0" "jonruttan/x-lib-window")
```

`window/sdl` needs libSDL3 on the host. `tests/sdl3-install.sh` puts it
where the module looks: Homebrew's on macOS, a build from source on Linux.

## Working on it

```sh
make check
```

```sh
make doctest
```

## Licence

MIT No Attribution.
