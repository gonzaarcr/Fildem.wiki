
## Purpose

Fildem menu is an app to (try to) bring back the global menu like it was on the Unity Desktop Environment. I think it was a really functional DE, and a lot of people seem to think that. I added the [ability to unmaximize the window from the top panel](https://github.com/gonzaarcr/unmaximize-gnome-ext), a [colorful window switcher](https://github.com/gonzaarcr/unity-like-switcher-gnome-ext) to recognize apps at a glance, and a [better overview](https://extensions.gnome.org/extension/3759/cleaner-overview/), all inspired by Unity

## State of the art

Unlickily I don’t know how much this app will live, Gnome has made clear they will [remove support for loadable modules](https://gitlab.com/lestcape/Gnome-Global-AppMenu/-/issues/116). So even though global menus and searchable huds are becoming a trend (Gimp has a menu on the right click and a hud) it seems Gnome devs have made their mind.

Luckily, a lot of other distros are willing to keep this trend, so maybe there’s a future for this.

## Installation

// TODO paste README

## State of the apps

The tracking of the apps that don’t work is made in [this issue](https://github.com/gonzaarcr/Fildem/issues/24). Here is a non extensive list of the most common apps:

- Chrome ✓
- Audacity ✓ — You have to remove `UBUNTU_MENUPROXY=0` from `/usr/share/applications/audacity.desktop`
- Firefox/Thunderbird ✗ — The menu is not exported. On Arch there’s a patched version `firefox-appmenu` and `thunderbird-appmenu`
- Gnome apps ✗ — Most of them doesn’t even have a menu to export, this are the ones that do have:
  - Gedit
  - Gnome terminal
- Gimp ✓
- Sublime text/merge ✓ — Doesn’t work on Wayland
- Qt apps ✓ — No Qt app work on Manjaro, I still don’t know why. I haven’t tested Qt5 apps, if you know someone (without compiling) please tell me
- Viewnior ✓
- Electron apps ✓
- Jetbrain IDEs ✗ — There seems to be a bug according to [this](https://youtrack.jetbrains.com/issue/IDEA-169904)

## Developer docs

As the future of the project is uncertain, I want to leave here something that will help event if this project stop working: documentation. I think that that was the most challenging of doing this, the “research” which basically was a trial and error on all the possibilities. Is really stressful to develop this way, so I hope this helps with the future developer of similar projects.

### DBus

### Menus and actions

### The different menus API

### Gnome extensions

### Tools and projects

A big part of developing is the tools that one used. Those apps or knowledge that you “wish have known before”. Some projects to read and someone to copy are also always useful. So here are some useful names and links:

- [gnomehud](https://github.com/hardpixel/gnome-hud) — the app that seed the question _Can I?_
- [Gnome-Global-AppMenu](https://gitlab.com/lestcape/Gnome-Global-AppMenu) — A deprecated gnome shell extension that added a global menu
- Dfeet — app to view and interact with the DBus
- `dbus-send` and `dbus-monitor` — command line tools to send and monitor the bus, respectively

For gnome extensions:

- [Gnome extensions web](extensions.gnome.org/) — Copying others is always a good way to learn
- [Gjs API docs](https://gjs-docs.gnome.org) 
- [The Gnome Sheel itself](https://gitlab.gnome.org/GNOME/gnome-shell/-/tree/master/js/ui)
- [View output of print commands](https://stackoverflow.com/a/25068964) — the old print/log, it never fails

Gtk:

- [Vala docs](https://valadoc.org/)