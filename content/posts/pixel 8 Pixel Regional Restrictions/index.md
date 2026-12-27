+++
title = "bypassing region restrictions on pixel 8"
description = "future guide to myself on how i got hotspot working on my pixel 8"
date = 2026-12-27
# updated = 2026-11-27
draft = false

[taxonomies]
categories = ["Guides"]
tags = ["pixel 8", "lineage OS", "custom ROM", "FU google"]

[extra]
lang = "en"
toc = true           # Enables the floating Table of Contents
copy = true          # Adds a Copy button to code blocks
mermaid = true       # Enables Mermaid diagrams
+++
---
°l||l°l||l°l||l°l||l°l||l°l||l°l||l°l||l°l||l°l||l°
# introduction :

since i got my pixel 8 from ebay a couple of features havent worked due to the nature of my unsupported location. (hotspot 2.4/5/6ghz - 5G - vowifi ...).

as i found out later on this was no hardware problem but merely another episode of Google’s arbitrary geo-lock [***bullshit***](https://support.google.com/pixelphone/thread/257672674/pixel-8-hotspot-not-working-immediately-switches-off-error?hl=en).

well now i'v had enought of this shit already, plus i'v always wanted to put a custom rom and root it anyway.

---

# game plan :

now to bypass this restriction we need to understand it first:

- google restricts cellular and wireless feature using a country allowlist.
- the country is detectmited on the radio hardware layer CountryCode given gotten from the cell towers it connected to. thus bypassing any form of ip spoofing - vpn tunneling ...
- when airplane mode avtive the country code is retreived from nearby wifi routers (802.11d country information)

### solution : Pixel-Regional-Restrictions-Disabler
[Pixel-Regional-Restrictions-Disabler](https://github.com/klab7/Pixel-Regional-Restrictions-Disabler) is a magisk module taht bypasses all that by overriding some stuff i wont pretend i understand.

![Pixel-Regional-Restrictions-Disabler](reposhot-klab7-Pixel-Regional-Restrictions-Disabler.png)

**the game plan** : 
install lineageOS --> root with magisk --> install the module --> fuck up google.

---

# executing the plan : 
**installing lineageOS** : follow the officel install [guide](https://wiki.lineageos.org/devices/shiba/install/), as the guide states, this will wipe ur device, soo backups are a must before starting. 

> [!WARNING]
> the guide is straightforward and easy to whoever follows all the instrcution and heeds all its warning. i recommend reading throught eveything step by step and preparing any files prior to starting.

**root with magisk**  : there are multiple [guides](https://topjohnwu.github.io/Magisk/install.html) for this step on the internet, but generally this step involves sideloading a package into ur phone in bootlaoder or fastboot mode from a pc.

**installing the module** : should be a standard magisk module install ;)

![instructions](inst.png)

**enjoy** : enjoy ur reclaimed hardware.

<!-- ![freedome](freedom.png) -->

<figure style="text-align: center; margin: 2rem 0;">
  <img src="freedom.png" alt="Freedom comic by xkcd" style="max-width: 85%; border-radius: 8px; filter: invert(0.88);" loading="lazy">
  <figcaption style="font-size: 0.9em; opacity: 0.75; margin-top: 0.5rem;">
    freedom by xkcd
  </figcaption>
</figure>

> [!TIP]
> [delta](https://delta.shadoe.dev/) can be used to add some much needed controle to the hotspot feature. 
(from my experiece the app is unstable, crashes regularly requiring manual force restarts)
