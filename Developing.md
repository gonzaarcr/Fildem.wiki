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
- D-Feet — app to view and interact with the DBus
- `dbus-send` and `dbus-monitor` — command line tools to send and monitor the bus, respectively

For gnome extensions:

- [Gnome extensions web](extensions.gnome.org/) — Copying others is always a good way to learn
- [Gjs API docs](https://gjs-docs.gnome.org) 
- [The Gnome Sheel itself](https://gitlab.gnome.org/GNOME/gnome-shell/-/tree/master/js/ui)
- [View output of print commands](https://stackoverflow.com/a/25068964) — the old print/log, it never fails

Gtk:

- [Vala docs](https://valadoc.org/)