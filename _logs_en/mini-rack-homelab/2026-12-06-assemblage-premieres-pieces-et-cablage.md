---
published: true
title: "Assembling the frame, the panels and the power supplies"
date: 2026-12-06
project: mini-rack-homelab
description: "Cutting the extrusions, a frame closed at the bottom and open at the top, nuts and red spacers in the uprights, the power supply tray, a power strip and printed cup washers: the rack is taking shape."
image: "/assets/img/projets/mini-rack-homelab/2026-12-06-assemblage-premieres-pieces-et-cablage/rack-etabli.jpg"
session: ""
state: "in progress"
next_step: "Plug everything in and check that the four servers and the switch work in the rack."
---

{% assign base = '/assets/img/projets/mini-rack-homelab' %}
{% assign img = '/assets/img/projets/mini-rack-homelab/2026-12-06-assemblage-premieres-pieces-et-cablage' %}

![The assembled mini rack: switch and cable pass-through at the top, four ProDesks, red vented panel at the bottom, red handles on top]({{ img | append: '/rack-assemble.jpg' | relative_url }})
*The rack at the end of the evening.*

## Goal

Go from the VibeCAD model to a real rack: cut and assemble the frame, print the parts, mount the panels and tidy away the power supplies. The reasons behind the project are in the article [My homelab (finally) in a 10-inch mini rack](/en/blog/2026/12/mon-homelab-enfin-dans-un-mini-rack-10-pouces/), the dimensions in the documentation [Le rack 10 pouces en profilé 2020](/projets/mini-rack-homelab/rack-10-pouces/) (French).

The complete model: [open the rack in VibeCAD](https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad), right in the browser. The [`mini-rack-homelab.vibecad`](https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad) file and the rest of the sources are in the [GitHub](https://github.com/Barbatronic/mini-rack-homelab) repository.

## Cutting the extrusions

On Saturday I cut the 2020 extrusions with the mitre saw: 4 uprights of 486 mm, 4 crossbars of 222 mm and 4 side crossbars of 270 mm. I deburred every cut carefully. No trouble afterwards.

<div class="gallery">
  <figure><img src="{{ base | append: '/coupe-profiles.jpg' | relative_url }}" alt="Black 2020 extrusion held on a mitre saw" loading="lazy"><figcaption>Cutting on the mitre saw</figcaption></figure>
  <figure><img src="{{ base | append: '/profiles-coupes.jpg' | relative_url }}" alt="Black 2020 extrusions cut to length, sorted in batches" loading="lazy"><figcaption>Uprights and crossbars cut</figcaption></figure>
</div>

## Frame: closed at the bottom, open at the top

I moved away a little from Alban's rack for the assembly:

- **At the bottom**, the corners are joined with internal corner connectors.
- **At the top**, I left the corners open so that I can slide nuts into the slots later. The top crossbars are held by simple L brackets. This is not in the VibeCAD model yet, which has corner connectors at all eight corners.

Before closing the frame, I already slid some nuts into the rails. I can add more from the top, but this gives me fixing points that are already in place.

<div class="gallery">
  <figure><img src="{{ base | append: '/coin-assemble.jpg' | relative_url }}" alt="Bottom corner of the frame: three extrusions joined with no visible part" loading="lazy"><figcaption>Bottom corner, internal connector</figcaption></figure>
  <figure><img src="{{ base | append: '/ecrou-traverse.jpg' | relative_url }}" alt="Top crossbar with a nut to slide into the slot" loading="lazy"><figcaption>Top crossbar, nut already in place</figcaption></figure>
  <figure><img src="{{ base | append: '/ecrous-rainure.jpg' | relative_url }}" alt="Base of the frame with two nuts in the front slot" loading="lazy"><figcaption>Nuts slid into the front rail</figcaption></figure>
</div>

## Prints

- the brackets for the four ProDesks;
- the panel and the shelf for the Netgear switch;
- the bottom tray, which holds the power supplies;
- the 4 corner plates that carry the feet, under the frame;
- the TPU feet, screwed into the corner plates with an M8 screw;
- the 2 handles, which I redesigned: they are not Alban's.

<div class="gallery">
  <figure><img src="{{ base | append: '/support-impression.jpg' | relative_url }}" alt="Black ProDesk brackets on the printer bed" loading="lazy"><figcaption>The ProDesk brackets being printed</figcaption></figure>
  <figure><img src="{{ base | append: '/plaques-angle.jpg' | relative_url }}" alt="Four black triangular corner plates on the print bed" loading="lazy"><figcaption>Corner plates for the feet</figcaption></figure>
  <figure><img src="{{ base | append: '/poignees-impression.jpg' | relative_url }}" alt="Two red handles on the print bed" loading="lazy"><figcaption>The two handles</figcaption></figure>
  <figure><img src="{{ base | append: '/pieds-impression.jpg' | relative_url }}" alt="Black TPU feet on the print bed" loading="lazy"><figcaption>The TPU feet</figcaption></figure>
  <figure><img src="{{ base | append: '/pied-insert.jpg' | relative_url }}" alt="TPU foot held in a hand, with an M8 screw in it" loading="lazy"><figcaption>A foot with its M8 screw</figcaption></figure>
</div>

I then assembled the whole frame, and fitted the feet and the handles.

<div class="gallery">
  <figure><img src="{{ base | append: '/cadre-pieds.jpg' | relative_url }}" alt="Extrusion frame upside down, feet up, while the feet are fixed to the corners" loading="lazy"><figcaption>The frame upside down, feet up, while fixing them</figcaption></figure>
  <figure><img src="{{ base | append: '/cadre-poignees.jpg' | relative_url }}" alt="Red printed handle on top of the frame" loading="lazy"><figcaption>A handle in place</figcaption></figure>
</div>

## Nuts and spacers in the uprights

Once the frame was standing, I stacked the nuts and the red spacers in the front slot of the uprights, so that each nut ends up at the right height.

Two differences from what I had planned:

- **Two nuts per U, not three** as on a standard rack. Given the size of the equipment, two screws are enough. At worst, I will remove them.
- **No small spacers between two U.** They are only 2.7 mm thick and tended to slip out sideways. I left them out and set the nuts by hand. That is rather a good thing, because I had to adjust my panels a little during assembly.

<div class="gallery">
  <figure><img src="{{ img | append: '/ecrous-cales.jpg' | relative_url }}" alt="Bag of slide-in nuts and a pile of red printed spacers in front of the frame" loading="lazy"><figcaption>M5 nuts and red spacers</figcaption></figure>
  <figure><img src="{{ img | append: '/montants-cales.jpg' | relative_url }}" alt="Front uprights of the frame filled with nuts and red spacers" loading="lazy"><figcaption>The uprights filled</figcaption></figure>
  <figure><img src="{{ img | append: '/cadre-debout.jpg' | relative_url }}" alt="10U frame standing, red spacers visible along the full height of the uprights" loading="lazy"><figcaption>The frame standing</figcaption></figure>
</div>

## Power supplies

I sorted out the power bricks of the four PCs and put them in the bottom tray, held by a strap. The cables on the PC side (barrel plug) are very long, but there is not much I can do about it. On the mains side, they are more than 1.50 m long: I ordered 50 cm cables. In the meantime, I fitted the ones I had so I could run my tests.

<div class="gallery">
  <figure><img src="{{ img | append: '/alimentations-vrac.jpg' | relative_url }}" alt="Four black power bricks and their tangled cables on the workbench" loading="lazy"><figcaption>To begin with</figcaption></figure>
  <figure><img src="{{ img | append: '/alimentations-bac.jpg' | relative_url }}" alt="Four power bricks lined up in the red tray, held by a strap" loading="lazy"><figcaption>Tidied into the tray</figcaption></figure>
  <figure><img src="{{ img | append: '/bac-installe.jpg' | relative_url }}" alt="Red power supply tray installed at the bottom of the frame" loading="lazy"><figcaption>The tray in place, at the bottom of the rack</figcaption></figure>
  <figure><img src="{{ img | append: '/alimentations-cablees.jpg' | relative_url }}" alt="Power supplies in the tray with their mains cables plugged in" loading="lazy"><figcaption>Mains cables plugged in</figcaption></figure>
</div>

## Power strip

I was planning to reuse Alban's power strip brackets. When taking it apart, I realised that my power strip has neither the same spacing nor the same fixing system as his. In the end, it mounts very well without them. So I fitted it as it is. A second one is on its way, because I need more than four sockets.

![Metal power strip fixed directly on an upright of the rack]({{ img | append: '/multiprise.jpg' | relative_url }})
*The power strip, fixed without a printed bracket.*

## Cup washers

I did have M5 screws, but they were too long for the thickness of the printed panels. So I printed cup washers, alternating red and black. They make up the length, work with 12 mm screws and make the whole thing look a bit nicer.

![Netgear switch panel screwed to the upright with two red cup washers]({{ img | append: '/rondelles-cuvettes.jpg' | relative_url }})
*Two red cup washers on the switch panel.*

## The assembled rack

Everything is installed: the switch at the top, the four ProDesks, and the power supply tray at the bottom.

<div class="gallery">
  <figure><img src="{{ img | append: '/rack-monte.jpg' | relative_url }}" alt="Rack lying on the workbench: switch, four labelled ProDesks and red vented panel" loading="lazy"><figcaption>The panels in place</figcaption></figure>
  <figure><img src="{{ img | append: '/rack-face.jpg' | relative_url }}" alt="Rack standing, seen at three quarters from the front, network cables plugged into the switch" loading="lazy"><figcaption>Front view</figcaption></figure>
  <figure><img src="{{ img | append: '/rack-cote.jpg' | relative_url }}" alt="Rack seen from the side, cables running down to the power supply tray" loading="lazy"><figcaption>Side view</figcaption></figure>
</div>

![The assembled mini rack on the workbench, red handles and vented panel at the bottom]({{ img | append: '/rack-etabli.jpg' | relative_url }})
*The rack is taking shape.*

## Tonight's small failure: the cable pass-through

The last part is a cable pass-through under the switch, meant to hold the RJ45 cables in one place. It comes in two parts: a red PLA panel with a slot, and a TPU insert with small fingers that grip the cables.

It is not quite there yet. The red part is fine, and the idea of the fingers works. But the insert is not properly held in the panel, and the TPU lacks stiffness in places: it needs ribs. No time to rework it tonight: I am changing the files and will reprint it tomorrow.

<div class="gallery">
  <figure><img src="{{ img | append: '/passe-cable-facade.jpg' | relative_url }}" alt="Red panel under the switch, with a horizontal slot for the network cables" loading="lazy"><figcaption>The red panel and its slot</figcaption></figure>
  <figure><img src="{{ img | append: '/passe-cable-tpu-impression.jpg' | relative_url }}" alt="Black TPU insert with thin fingers on the print bed" loading="lazy"><figcaption>The TPU insert with fingers, being printed</figcaption></figure>
  <figure><img src="{{ img | append: '/passe-cable-monte.jpg' | relative_url }}" alt="Pass-through mounted under the switch, braided network cables going through the insert" loading="lazy"><figcaption>Mounted, cables in place</figcaption></figure>
  <figure><img src="{{ img | append: '/passe-cable-detail.jpg' | relative_url }}" alt="Close-up of the TPU insert sticking out of the red panel, a network cable going through it" loading="lazy"><figcaption>The insert is not held properly yet</figcaption></figure>
</div>

## Review

I am quite happy with the result, it looks great. But several points still need work:

- **The cabling takes up a lot of space.** There is very little room left inside, and it is still a bit of a mess. The 50 cm cables should already help a lot, but I will need a real solution.
- **The top of the rack needs to be freed up.** I still have a little room at the top, and I need to fit the two hard drive drawers for the backups there. I will look at how to move the power supply down to leave more space above.
- **Only one U left at the top.** The two drawers take 2U, which leaves just one U to finish the rack. I do not know yet what I will put there: a screen, controls, or one of my spare ProDesks, for testing or redundancy.
- **Room next to the drawers.** The two drawers only take two thirds of the width. In the remaining third, I could fit a Raspberry Pi for my experiments, or a KVM to manage the machines remotely, which would not be a bad idea.
- **Cooling is not handled yet.** As long as the rack is open, it is not a big issue. But there is no air intake from below: I will need to think about it before closing the sides.
- **The side panels are not chosen yet.** I do not know which solution I will go for.

## What is left to do

- [ ] Redo the cable pass-through: holding the TPU insert in the panel, ribs, reprint.
- [ ] Plug everything in and check that the servers and the switch work.
- [ ] Replace the mains cables with the 50 cm ones.
- [ ] Add the second power strip.
- [ ] Tidy the cabling to free up space inside.
- [ ] Move the power supply down and install the two hard drive drawers at the top (2U).
- [ ] Choose what goes next to the drawers: Raspberry Pi or KVM.
- [ ] Choose what goes in the last U: screen, controls or an extra ProDesk.
- [ ] Plan the cooling, with an air intake from below.
- [ ] Choose a solution for the side panels.
- [ ] Update the VibeCAD model: L brackets at the top, cup washers, cable pass-through.
