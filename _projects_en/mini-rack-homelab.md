---
published: true
title: "Mini-rack homelab"
code: P-40
description: "My homelab in a home-made 10-inch mini rack: 2020 aluminium extrusion, 3D printed panels and mini PCs running Linux."
status: en-cours
updated: 2026-12-08   # dernière activité : ordre de /projets/
tags: [homelab, impression-3d, open-source]
stack: [2020 extrusion, 3D printing, VibeCAD, Ubuntu Server, Docker, ZFS, Home Assistant]
featured: false
featured_order: 99
repo: "https://github.com/Barbatronic/mini-rack-homelab"
image: "/assets/img/projets/mini-rack-homelab/cover.png"
image_caption: "The 10U mini rack in 2020 extrusion, with 3D printed panels and brackets (VibeCAD render)"
links:
  - { label: "Open the rack in VibeCAD", url: "https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad" }
  - { label: "Alban Petit's 10-inch rack (French)", url: "https://albanpetit.com/fr/post/rack-10inch/" }
---

My homelab, housed in a **10-inch rack** I build myself: a 2020 aluminium extrusion frame, 3D printed panels and brackets, and HP mini PCs running the services of the house.

The project has two sides:

- **the hardware**: designing and building the rack, with open files (VibeCAD CAD, STEP, 3MF);
- **the infrastructure**: what runs on it, with which tools, and how it is organised.

The *why* is in the article [My homelab (finally) in a 10-inch mini rack](/en/blog/2026/12/mon-homelab-enfin-dans-un-mini-rack-10-pouces/).

## Inspiration

This rack owes a lot to the one built by my colleague and friend [Alban Petit](https://albanpetit.com/fr/post/rack-10inch/), documented on his website, with his files on [GitHub](https://github.com/albanpetit/homelab). I kept the same frame dimensions so that we can swap parts, and used his files for the power strip brackets. For the rest, I adapted to the hardware I had. His rack is itself inspired by Jeff Geerling's [Mini Rack](https://mini-rack.jeffgeerling.com/).

## The rack

| Item | Value |
|---|---|
| Format | 10 inch, 10U |
| Overall size | 262 × 310 × 486 mm |
| Frame | 2020 extrusion, internal corner connectors |
| Mounting | M5 slide-in nuts in the front slot, positioned by printed spacers |
| Panels | 3D printed, generated at the required height (1U to 4U) |

The frame has no drilled rack rails: equipment is screwed into the slot of the extrusions, and printed spacers put each nut at the right height. Dimensions and design choices are in the documentation.

## What runs in it

Three HP ProDesk 405 G4 mini PCs running Ubuntu Server, a fourth running Home Assistant OS, and a Netgear GS308E switch.

| Machine | Role |
|---|---|
| srv-apps | Applications deployed with Coolify: Homarr dashboard, Beszel monitoring, Portainer |
| srv-jeux | Game servers (Minecraft, Valheim) managed by AMP |
| srv-photos | Immich photo library and central storage on ZFS |
| Home Assistant | Home automation |

## Progress

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-pieds.jpg' | relative_url }}" alt="2020 extrusion frame upside down, printed feet at the corners" loading="lazy"><figcaption>The assembled frame, upside down with its feet up</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg' | relative_url }}" alt="Red printed handle on top of the frame" loading="lazy"><figcaption>One of the two handles</figcaption></figure>
</div>

- Frame: cut and assembled (10U, 310 mm deep), with printed feet, corner plates and handles.
- Panels: parametric generator ready, switch panel designed and checked.
- Servers: all four machines installed and monitored.
- Storage: 2-bay USB enclosure mounted at the top of the rack, first 8 TB drive being filled with the photos recovered from the old NAS.
- Cooling: plate for two 80 mm Arctic fans printed, to be fixed at the back.
