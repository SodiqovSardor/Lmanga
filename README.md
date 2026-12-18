# Lmanga

A super lightweight, GPU-accelerated manga reader in C++17 for Linux,
targeting Cutefish OS. Native Wayland client (no X11), EGL + OpenGL ES 2.0,
zero third-party libraries beyond the system ones below (vendored
single-files: `stb_image.h` for decoding, miniz for CBZ/ZIP).

## Build

```sh
sudo apt install build-essential libwayland-dev libegl-dev libgles-dev wayland-protocols
make
```

Protocol C files are generated with `wayland-scanner` and committed in
`src/protocols/`, so the build needs no extra tools. To regenerate them:

```sh
P=/usr/share/wayland-protocols
wayland-scanner client-header $P/stable/xdg-shell/xdg-shell.xml src/protocols/xdg-shell-client-protocol.h
wayland-scanner private-code  $P/stable/xdg-shell/xdg-shell.xml src/protocols/xdg-shell-protocol.c
wayland-scanner client-header $P/stable/viewporter/viewporter.xml src/protocols/viewporter-client-protocol.h
wayland-scanner private-code  $P/stable/viewporter/viewporter.xml src/protocols/viewporter-protocol.c
wayland-scanner client-header $P/staging/fractional-scale/fractional-scale-v1.xml src/protocols/fractional-scale-v1-client-protocol.h
wayland-scanner private-code  $P/staging/fractional-scale/fractional-scale-v1.xml src/protocols/fractional-scale-v1-protocol.c
```

## Run

```sh
./lmanga <folder-of-images | folder-of-.cbz-chapters | image | book.cbz>

A folder containing `.cbz` chapter files is read as one continuous
book: chapters in natural order, pages flowing across chapter
boundaries. Loose images and `.cbz` files may be mixed in one folder.
```

Must run inside a Wayland session (Cutefish OS is Wayland-only).

## Controls

The GUI is a warm-paper overlay: floating ivory pills (chapter title +
page counter top-left, fit/RTL/fullscreen/chapters/help top-right,
`<`/scrubbable slider/`>` bottom-center) that fade in on mouse movement
and out after ~2.5 s idle, leaving just the page and a 2px amber
progress hairline at the bottom edge. Chapter (`C`) and help (`?`)
open as paper cards. Press `?` for the in-app help panel.

| Key / mouse | Action |
|---|---|
| `←` / `→` | prev / next page (swapped in RTL mode) |
| `Space`, `PgDn` / `PgUp` | next / previous page (scrolls within a tall page first) |
| `Home` / `End` | first / last page |
| `[` / `]` | previous / next chapter |
| `C` | chapter list panel |
| click left/right third | next/prev page (respecting RTL) |
| wheel | scroll; at the page edge, turn the page |
| drag | pan (clamped to page bounds) |
| double-click, `F11` | fullscreen |
| `R` | toggle right-to-left (manga) reading order — on by default |
| `F` | cycle fit-page → fit-width → fit-height → original size |
| `+` / `−`, `Ctrl`+scroll | zoom in / out (at cursor for scroll) |
| `Esc` | close panel, or quit |

The last-read page per book is remembered in
`~/.local/state/lmanga/state` and restored on reopen. Set
`LMANGA_DEBUG=1` for input/render diagnostics on stderr.

## Design notes

- Event-driven loop: blocks on the Wayland fd when idle (near-0% CPU/GPU);
  redraws only on input, resize, or page change. `wl_surface.frame`
  callbacks pace redraws but never gate them — a watchdog continues if a
  callback is lost, so the UI can never freeze waiting for one.
- Crisp rendering: `wp_fractional_scale_v1` + `wp_viewporter`; the EGL
  buffer is `round(logical × scale)` and mapped 1:1. Falls back to the
  `wl_output` integer scale, then to 1.
- Pages decode on a background thread (prev/current/next); the GL thread
  only uploads textures. At most 3 textures are kept.
- Pages are sorted naturally (`page2` before `page10`).
- Raw evdev keycodes from `wl_keyboard.key` — no xkbcommon.

## Test each step (development history)

1. Window + EGL clear colour: `make && ./lmanga .` — dark window, Esc quits.
2. Textured quad: a checkerboard shows before any page loads / with no pages.
3. One image: `./lmanga some-page.jpg`
4. View modes/zoom/pan: `F`, `+`/`−`, Ctrl+scroll, drag, arrows.
5. Folder navigation: `./lmanga ~/manga/chapter1`
6. CBZ: `./lmanga book.cbz`
7. Preload: page flips are instant after the first visit to a spread.
8. Scaling: on a scaled output the image stays 1:1 (no compositor blur).
# Lmanga
# Lmanga
