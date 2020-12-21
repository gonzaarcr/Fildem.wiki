
## Purpose

Fildem menu is an app to (try to) bring back the global menu like it was on the Unity Desktop Environment. I think it was a really functional DE, and a lot of people seem to think that. I added the [ability to unmaximize the window from the top panel](https://github.com/gonzaarcr/unmaximize-gnome-ext), a [colourful window switcher](https://github.com/gonzaarcr/unity-like-switcher-gnome-ext) to recognize apps at a glance, and a [better overview](https://extensions.gnome.org/extension/3759/cleaner-overview/), all inspired by Unity

## State of the art

Unluckily I don’t know how much this app will live, Gnome has made clear they will [remove support for loadable modules](https://gitlab.com/lestcape/Gnome-Global-AppMenu/-/issues/116). So even though global menus and searchable huds are becoming a trend (Gimp has a menu on the right click and a hud) it seems Gnome devs have made their mind.

Luckily, a lot of other distros are willing to keep this trend, so maybe there’s a future for this.

## Installation

### Ubuntu 20

You can install the modules with

```
sudo apt install libbamf3-dev bamfdaemon libkeybinder-3.0-dev appmenu-gtk2-module appmenu-gtk3-module unity-gtk-module-common
```

And install the python dependency:

```
pip3 install fuzzysearch
```

And then configure the following files:

- Create the file `~/.gtkrc-2.0` and append `gtk-modules="appmenu-gtk-module"`
- The file `~/.config/gtk-3.0/settings.ini` should have the line `gtk-modules="appmenu-gtk-module"` under [Settings]. If it doesn’t exist create it and paste the following

```
[Settings]
gtk-modules="appmenu-gtk-module"
```

### Arch

I got it to run on a vm, since Arch is so customizable I can’t guaranted it will work on all system, but the modules installed were

```
pacman -S bamf appmenu-gtk-module libkeybinder3 libdbusmenu-gtk2 libdbusmenu-gtk3 libdbusmenu-qt5
```

You also have to install `fuzzysearch` with pip (`pip3 install fuzzysearch`) and edit the files explained on the Ubuntu section.

## Customization

### Menu always visible

If you don’t want to have to hover the menu to view it, change `FORCE_SHOW_MENU` in `extension.js` to `true`, and reload the shell (Alt+F2, r).

### AppMenu Button always visible

The AppMenu button is the gnome button that appears on the top panel. You can set `SHOW_APPMENU_BUTTON` to `true` if you want that. If you are using Unite extension, you can set the button to show the app name instead of the title, otherwise it will be to long and the menu will appear at the right side of the panel.

### Remove space in between buttons

In some gnome themes, the buttons have a small spacing beetween them. This can make the buttons easy to miss and unfocusing our window if it’s not maximized. To fix this, add this somewhere on your `gnome-shell.css` theme:

```
#panel #panelLeft {
  spacing: 0px; }
#panel #panelLeft .panel-button {
  spacing: 0px; }
```

## Running the program at startup

If you manage to make the program work and want to have it running automatically at startup you can add an entry to `gnome-session-properties` with the name of the program and the path to execute it.

## Customization

## State of the apps

The tracking of the apps that don’t work is being made on [this issue](https://github.com/gonzaarcr/Fildem/issues/24). Here is a non-extensive list of the most common apps:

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
- SmartGit ✓

## Developer docs

As the future of the project is uncertain, I want to leave here something that will help event if this project stop working: documentation. I think that that was the most challenging of doing this, the “research” which was a trial and error on all the possibilities. Is really stressful to develop this way, so I hope this helps with the future developer of similar projects.

### DBus

DBus is a messaging system that can be used to communicate between processes. Is generally used when some program wants to expose some state or capability to be used from the outside, for example, to inhibit suspension or to enable some actions with the media keys.

A bus from a program is described by three things: a name (in the form of reverse-DNS or application ID, which the bus sever will resolve to a a unique name like `:1.27`), an object path (of the form `/org/freedesktop/UPower`, which are containers for interfaces) and an interface (of the form `org.freedesktop.UPower`).

The interfaces are the ones that provide the communication through methods, properties and signals. I won’t go in-depth, but basically, they are what they sound like, methods are functions that accept parameters and return a value, properties have an internal state that can be set or obtained, and you can subscribe to signal to know when a certain event has happened.

For more information I recommend [this post](https://www.andyholmes.ca/articles/dbus-in-gjs.html#introduction-to-dbus) from Andy Holmes.

### Menus and actions

The actions that are triggered by each menu are special. They are not just a simple function, they are an object that is exported through DBus, and that’s what we care about. These can be retrieved and activated from the outside, like a global menu or a HUD.

### The different menus API

And this is the point when reality strikes. You would think that you just have to do a get and that’s it, but you’d be wrong.

// TODO service, com.canonical.Register; Qt and Appmenu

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