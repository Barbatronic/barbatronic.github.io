---
published: true
title: "My homelab (finally) in a 10-inch mini rack"
date: 2026-12-06 19:00:00 +0100
description: "An idea on my mind since the summer, six mini PCs saved from the skip and a NAS that died at the same time: my homelab is taking shape, in a 10-inch rack made of 2020 extrusion."
tags: [homelab, 3d-printing, self-hosting]
project: mini-rack-homelab
image: "/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg"
image_caption: "The 2020 extrusion frame and its printed handles"
---

A homelab has been on my mind since this summer. I had started experimenting on my desktop PC, and I already had an architecture in mind, meant to run on two PCs.

Then I was able to rescue six HP ProDesk G4 mini PCs that were headed for the skip. With these machines at hand, I could finally move from experiments to something real. I started installing them.

And at the same time, bad luck: at the end of November, my Synology NAS died. A DS214 from 2014, a single 3 TB drive, no redundancy: first a system partition warning, then a crashed volume and bad sectors. On it: the family photos and terabytes of video footage from the makerspace and the French robotics cup.

I managed to copy almost all the photos before shutting it down. Seven files are missing. Not much, but enough to ask the question: where is my data, and what happens if that drive dies too?

## Not a great state of affairs

Taking stock, I found about 5.6 TB spread across:

- the dead NAS;
- an old 4 TB LaCie USB drive, formatted for Mac;
- Google Photos and Google Drive;
- the desktop PC.

The services were no better. The family game servers (Minecraft, Valheim) ran on my desktop PC. So did [CollectIO](/projets/collect-io/), the catalogue of my film and comic collection. The PC had to be on for anyone to play or browse the collection, and CollectIO's backup sat on the same drive as its database. Home Assistant lived on yet another machine.

Nothing dramatic taken one by one. But all together, it is fragile and hard to keep track of.

## What I wanted

- **Dedicated machines**, always on, independent of my workstation.
- **A copy of the photos at home**, on top of Google Photos, which I keep in parallel as the off-site copy.
- **Central storage** on proper NAS drives, ready to become a mirror.
- **Everything documented**: every install, every pitfall, so I can redo or repair without rediscovering everything.
- **A tidy setup**: something that sits in a corner and does not look like a pile of boxes and cables.

## One machine per role

The six rescued machines are HP ProDesk 405 G4 Desktop Minis: 177 × 175 × 34 mm. Instead of running everything on two PCs, as first planned, I put four into service, one per role. One for applications, one for games, one for photos and storage, one for Home Assistant. If one fails, the others keep running. If I break something while tinkering with the applications, the game servers are not affected.

<div class="duo"><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/serveurs-empiles.jpg' | relative_url }}" alt="Four HP mini PCs stacked under a Netgear switch, each labelled with its name" loading="lazy"><figcaption>The four ProDesks and the switch</figcaption></figure><figure><div class="schema"><svg viewBox="0 0 360 316" role="img" aria-label="One machine per role, all on the switch"><rect class="b-ink" x="10" y="8" width="340" height="36"/><text class="t-b t-i" x="180" y="31" text-anchor="middle">SWITCH NETGEAR GS308E</text><line class="w" x1="26" y1="44" x2="26" y2="272"/><line class="w" x1="26" y1="86" x2="50" y2="86"/><rect class="b" x="50" y="62" width="300" height="48"/><text class="t-b" x="64" y="83" text-anchor="start">SRV-JEUX</text><text class="t-s t-m" x="64" y="100" text-anchor="start">Minecraft, Valheim</text><line class="w" x1="26" y1="148" x2="50" y2="148"/><rect class="b" x="50" y="124" width="300" height="48"/><text class="t-b" x="64" y="145" text-anchor="start">HOME ASSISTANT</text><text class="t-s t-m" x="64" y="162" text-anchor="start">home automation</text><line class="w" x1="26" y1="210" x2="50" y2="210"/><rect class="b" x="50" y="186" width="300" height="48"/><text class="t-b" x="64" y="207" text-anchor="start">SRV-PHOTOS</text><text class="t-s t-m" x="64" y="224" text-anchor="start">Immich, ZFS storage</text><line class="w" x1="26" y1="272" x2="50" y2="272"/><rect class="b" x="50" y="248" width="300" height="48"/><text class="t-b" x="64" y="269" text-anchor="start">SRV-APPS</text><text class="t-s t-m" x="64" y="286" text-anchor="start">Coolify, Homarr, monitoring</text></svg></div><figcaption>One role per machine</figcaption></figure></div>

For storage, no new off-the-shelf NAS: a 2-bay USB enclosure connected to the photo server, one 8 TB WD Red Plus drive to start with, and ZFS. The second drive will come later, to turn it into a mirror without rebuilding anything.

## Why a 10-inch rack

Four mini PCs, a switch, power supplies and cables on a shelf quickly turn into a tangle of wires. The 10-inch rack is the right format for this kind of hardware: 254 mm wide, enough for a mini PC or a small switch per unit, small enough to sit on a piece of furniture.

<div class="duo"><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cables-avant.jpg' | relative_url }}" alt="Power bricks, network cables and power strips tangled on the workbench" loading="lazy"><figcaption>My setup, before the rack</figcaption></figure><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/rack-alban-petit.jpg' | relative_url }}" alt="Alban Petit&#39;s finished 10-inch rack, side view with its clear panels" loading="lazy"><figcaption>Alban&#39;s rack, tidy. Photo: <a href="https://albanpetit.com/fr/post/rack-10inch/">Alban Petit</a></figcaption></figure></div>

The idea comes from my colleague and friend Alban Petit, who built his own in 2020 extrusion and [documented it on his website](https://albanpetit.com/fr/post/rack-10inch/) (in French), with his files on [GitHub](https://github.com/albanpetit/homelab). I drew heavily on it. I kept the same frame dimensions, so that we can swap parts, and used his files for the power strip brackets. For the rest, I adapted to the hardware I had at hand.

You can buy 10-inch racks, but I wanted to build mine:

- **2020 extrusion** is something I know well, it is in all my machines and robots;
- **depth is not standardised**: I used the same as Alban's rack (310 mm), like the rest of the frame;
- **panels and brackets** I print myself, shaped to each device;
- and it is a good test bench for [VibeCAD](/projets/vibecad/), which I use to design the parts.

The catch is that 2020 extrusion is not a drilled rack rail. Equipment is fixed in the front slot with M5 slide-in nuts, and these nuts must land exactly at the standard heights. The solution: printed spacers stacked between the nuts. I also had to choose a screw spacing slightly wider than the standard (242 mm instead of 236.5) to keep a 222 mm inner opening, the same as on Alban's rack. So my panels are home-made, generated by a small tool that puts the holes in the right place.

The whole rack is designed in [VibeCAD](/projets/vibecad/).

![The 10U mini rack in VibeCAD]({{ '/assets/img/projets/mini-rack-homelab/cover.png' | relative_url }})
*The rack in VibeCAD. [Open the model in VibeCAD](https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad), right in the browser.*

## What's next

The four servers are running, monitored and gathered in a dashboard. The frame is cut and assembled, with its printed feet and handles, and the first panel (the switch one) is ready to print. I have not chosen the side panels yet; Alban's magnetic system is tempting. I still need to bring the storage online, recover what is left on the NAS drive, and import all the photos.

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/coupe-profiles.jpg' | relative_url }}" alt="2020 extrusion on a mitre saw" loading="lazy"><figcaption>Cutting the extrusions</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-pieds.jpg' | relative_url }}" alt="Extrusion frame upside down, printed feet at the corners" loading="lazy"><figcaption>The frame upside down, feet up</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg' | relative_url }}" alt="Red printed handle on top of the frame" loading="lazy"><figcaption>The handles</figcaption></figure>
</div>

I document everything on the [project page](/en/projects/mini-rack-homelab/): the rack and how it is built on one side, the infrastructure and its tools on the other. The CAD files are on [GitHub](https://github.com/Barbatronic/mini-rack-homelab).
