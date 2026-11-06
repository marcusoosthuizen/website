---
title: Custom Fedora Image
description: My own immutable system!
categories:
  - Projects
tags:
  - misc
params:
  completed: true

---

For my laptop and server, I run a custom fedora image made using [bluebuild](https://blue-build.org/). It is based off [uBlue](https://universal-blue.org/)'s base image that their other projects such as [Bazzite](https://bazzite.gg/) derive from.

[My Laptop OS](https://github.com/marcusoosthuizen/desktop-os) runs a simple window manager setup using [Niri](https://github.com/niri-wm/niri) and [Noctalia Shell](https://noctalia.dev/shell). The image comes preinstalled with many applications I use daily like [Zen](https://zen-browser.app/) and [Zed](https://zed.dev/). New applications are installed via [flatpaks](https://flathub.org/) as the whole os is [immutable](https://linuxvox.com/blog/immutable-linux/), meaning it is read-only during normal use, so you can’t directly change system files at runtime. When the system updates, it's done through automated image releases on the github page. This allows the system to be rolled back to earlier states if something breaks, making it a very stable system.

System configurations are automatically synced with my [dotfiles repo](https://github.com/marcusoosthuizen/dotfiles) and cli and dev tools are installed via [Mise](https://mise.jdx.dev/).

![](/images/setup.webp)

[My Server](https://github.com/marcusoosthuizen/server-os) also runs a custom image but with less changes than my laptop, only adding mise and other commandline tools.

For more detailed info, check out the github pages for my [laptop](https://github.com/marcusoosthuizen/desktop-os) & [server](https://github.com/marcusoosthuizen/server-os) os!
