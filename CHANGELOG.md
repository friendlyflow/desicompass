# Changelog

## Unreleased

- Ctrl+Shift+M in the superkey's tutorial and Store explains only the modes the superkey has. It listed the app's too, such as the tab switcher and goto mode.

## 0.2.8

Runs sicompass 0.2.16 and loginsicompass 0.2.7.

- The superkey and the bar show colours as they are written. They were too light.
- In the superkey the mark before a row is said, and shown in braille, by its letters: `ra` for the arrow right, nothing for the dash, and `la` before the name of the parent. An empty row says "blank".
- In the superkey every key in a field says what it did, and a typed key is heard once, whatever Orca's echo is set to. Where Orca hears the keyboard, the field is a real text field to it, so its own echo by character, word and sentence works.
- Ctrl+M lists the keys that work on the line you are on. It was `m`.
- The tutorial and the Store in the superkey are the ones from sicompass 0.2.16. The Store shows what is installed at every level right after an install or uninstall.

## 0.2.7

Runs sicompass 0.2.11 and loginsicompass 0.2.6.

- Reduce motion in the superkey's accessibility settings, shared with sicompass and the login screen, and as `services.desicompass.accessibility.reduceMotion` in the NixOS module. It holds every animation still.
- The superkey draws only when something changed, through sicompass-ui 0.2.8, so while it is open and nothing happens it uses next to no processor time. sicompass and the login screen do the same.
- The tutorial in the superkey is the one from sicompass 0.2.11, with its section Animation, with CSS. The Store in the superkey can install games, which draw on a canvas with sound.

## 0.2.6

Runs sicompass 0.2.8 and loginsicompass 0.2.4.

- A mouse, a touchpad and a touch screen work in the session. A click on a window gives it the keyboard, and a cursor is drawn: from the pointer's first move until the next key, so someone who only uses keys never sees it. It is a hand over what a click uses and a text beam over a field, and it grows with the font scale in the accessibility settings.
- In the superkey and the bar, a click uses a line at once, a click on the line above the list goes back, a right click is Escape, and a swipe goes back or inside, through sicompass-ui 0.2.5.
- The Store and the tutorial in the superkey are the ones from sicompass 0.2.8, and the tutorial has a Mouse and touch section.

## 0.2.5

Runs sicompass 0.2.7 and loginsicompass 0.2.3.

- In the superkey and the bar, Ctrl+Left and Ctrl+Right move by word in every text, Ctrl+Backspace and Ctrl+Delete delete a word, and Ctrl+Home and Ctrl+End go to the start and end of a field. Home and End go along the row of any grid, through sicompass-ui 0.2.4.
- The Store and the tutorial in the superkey are the ones from sicompass 0.2.7, and the tutorial says the new keys.
- The login screen has its own beginner's manual on Tab, and the row you are on is outlined.

## 0.2.4

Runs sicompass 0.2.5 and loginsicompass 0.2.2.

- The Store and the beginner's manual in the superkey are the ones from sicompass 0.2.5: the photo album and the video store are in the Store, in a media category, and the update banner says what it cannot update.
- Pages from plugins arrive much faster, through sicompass-sdk 0.9.14.

## 0.2.3

Runs sicompass 0.2.4 and loginsicompass 0.2.2.

- The superkey and the bar look like the app: icons in the prefixes, a back arrow on the parent line, links and buttons that stand out, and a rounded border on the row you are on. `f` searches, and Tab opens the beginner's manual.
- Packages for Debian, Ubuntu, Mint, Fedora, RHEL and openSUSE: a `.deb`, an `.rpm` and an archive, built on Ubuntu 22.04 and installed in a bare system before they are published.
- Programs you start from a session no longer inherit `LD_LIBRARY_PATH`, which made them load the compositor's libraries and die.

## 0.2.2

Runs sicompass 0.2.3 and loginsicompass 0.2.1.

- The Store in the superkey (Super+S twice quickly) turns on cloud sync when you pay for Sicompass Cloud, the same as in sicompass: a plugin's "enable cloud sync" checkbox appears in sicompass once you hold the service, and the superkey's Store ticks it for the plugins the service covers. The Store pages say which plugins that is.
- A renewed subscription reaches the Store here too, so a monthly subscription no longer looks expired after a month.

## 0.2.1

Runs sicompass 0.2.1 and loginsicompass 0.2.1.

### The superkey

- Tap Super for the superkey: windows, controls, settings and programs in one
  list. Escape closes it, and it has no tabs or undo.
- Super+T opens the tutorial, and its programs section follows what you install.
- Super+S opens the superkey's settings, and Super+S twice quickly opens the
  Store, which sicompass leaves out in a session.
- Super+D says the time and date.

### The bar

- A clock, status icons, notifications and a tray. Status and Notifications are
  also sections of the superkey.
- It can show the keys being pressed (Settings > Bar > show key strokes).

### Accessibility

- `services.desicompass.accessibility.*` sets the accessibility settings, shared
  by the session, the superkey and the login screen.
- Orca gets the keyboard (`org.freedesktop.a11y.KeyboardMonitor`).
- The greeter's D-Bus daemon has writable XDG directories.

### Building and the dev session

- A dev session, which runs its own packages built by Nix.
  `services.desicompass.dev.plugins` hands it plugins built from local checkouts.
- The TTY backend is built by default, and `cargo run` runs `desicompass`.
