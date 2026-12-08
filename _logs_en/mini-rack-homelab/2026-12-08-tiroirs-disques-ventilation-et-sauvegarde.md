---
published: true
title: "Drive drawers, fans and backing up the photos"
date: 2026-12-08
project: mini-rack-homelab
description: "A bracket for the two hard drive drawers, a grille for two 80 mm Arctic fans, a stiffened RJ45 cable pass-through and a second power strip: the top of the rack is filled, and recovering the photos from the old NAS into Immich has started."
image: "/assets/img/projets/mini-rack-homelab/2026-12-08-tiroirs-disques-ventilation-et-sauvegarde/rack-face.jpg"
session: ""
state: "in progress"
next_step: "Let Immich import and analyse the whole photo library, then add more fans."
---

{% assign img = '/assets/img/projets/mini-rack-homelab/2026-12-08-tiroirs-disques-ventilation-et-sauvegarde' %}

![The complete mini rack: drive drawers at the top, switch, cable pass-through, four labelled ProDesks and a red vented panel at the bottom]({{ img | append: '/rack-face.jpg' | relative_url }})
*The rack at the end of the evening, drive drawers at the top.*

## Goal

Finish the top of the rack with the two hard drive drawers, prepare the cooling and redo the cable pass-through that failed in the [previous log]({% link _logs_en/mini-rack-homelab/2026-12-06-assemblage-premieres-pieces-et-cablage.md %}). All with one urgent task: getting the photos off my old NAS to safety.

## Why it is urgent

My old NAS, a Synology DS214, was dying. The drive that held my photos was starting to get corrupted. I recovered as much data as I could, and I am now backing it up to a new 8 TB drive. I will mirror it with a second drive later: for now this is an emergency, and saving and recovering the data comes first.

![Dusty Synology DS214 with empty bays, standing on a desk]({{ img | append: '/synology-ds214.jpg' | relative_url }})
*The Synology DS214, drives removed.*

## The drive drawer bracket

Last night I designed the bracket for the two hard drive drawers in VibeCAD. The enclosure takes 2U and two thirds of the rack's width. The remaining third is left open for later (a Raspberry Pi or a KVM, as planned in the last review).

<div class="gallery">
  <figure><img src="{{ img | append: '/tiroirs-support-cao.jpg' | relative_url }}" alt="VibeCAD model of the drawer bracket and the fan plate" loading="lazy"><figcaption>The drawer bracket and the fan plate in VibeCAD</figcaption></figure>
  <figure><img src="{{ img | append: '/rack-cao-face.jpg' | relative_url }}" alt="Complete rack in VibeCAD seen from the front, drawers at the top" loading="lazy"><figcaption>The complete rack, front view</figcaption></figure>
  <figure><img src="{{ img | append: '/rack-cao-arriere.jpg' | relative_url }}" alt="Complete rack in VibeCAD seen from the back, plate with two fans" loading="lazy"><figcaption>Back view, with the fan plate</figcaption></figure>
</div>

I printed it and mounted it in the rack: it went well. The drawers slide in and out from the front without taking anything apart.

<div class="gallery is-landscape">
  <figure><img src="{{ img | append: '/tiroirs-switch.jpg' | relative_url }}" alt="Two-drawer Cenmate enclosure mounted above the Netgear switch, empty slot on the left" loading="lazy"><figcaption>The two drawers above the switch</figcaption></figure>
  <figure><img src="{{ img | append: '/tiroir-ouvert.jpg' | relative_url }}" alt="Hand pulling a drive drawer out of the enclosure in the rack" loading="lazy"><figcaption>A drawer pulled out</figcaption></figure>
</div>

## Second power strip

The second 4-socket power strip has arrived. It completes the rack's power: I can now plug in the drawer enclosure and the last mini PC, srv-photos, the one running Immich.

![Rack seen at three quarters, two power strips fixed on the left side]({{ img | append: '/rack-trois-quarts.jpg' | relative_url }})
*The two power strips on the side of the rack.*

## The cable pass-through, stiffened

In the last log, the TPU insert of the cable pass-through kept popping out of the panel: it was not stiff enough. I added solid ribs in several places across the middle of the part in the model. This time it works very well, and it gives the whole rack a very finished look.

<div class="gallery is-landscape">
  <figure><img src="{{ img | append: '/passe-cable-renforts-cao.jpg' | relative_url }}" alt="VibeCAD model of the TPU insert, its fingers split by solid ribs" loading="lazy"><figcaption>The insert and its solid ribs</figcaption></figure>
  <figure><img src="{{ img | append: '/passe-cable-rj45.jpg' | relative_url }}" alt="Braided RJ45 cables coming out of the switch and through the black insert of the red panel" loading="lazy"><figcaption>Mounted, RJ45 cables in place</figcaption></figure>
</div>

## A grille for the fans

I had some 80 mm Arctic F8 Silent fans in stock. I printed a plate with two grilles to mount two of them. It will be fixed to the back of the rack and will handle the lower airflow.

<div class="gallery">
  <figure><img src="{{ img | append: '/grille-ventilateurs.jpg' | relative_url }}" alt="Black printed plate with two round grilles in a triangulated pattern" loading="lazy"><figcaption>The printed plate</figcaption></figure>
  <figure><img src="{{ img | append: '/ventilateur-arctic.jpg' | relative_url }}" alt="80 mm Arctic F8 Silent fan on a cutting mat" loading="lazy"><figcaption>An Arctic F8 Silent</figcaption></figure>
  <figure><img src="{{ img | append: '/ventilateurs-montes-arriere.jpg' | relative_url }}" alt="Two fans screwed to the back of the plate, cables hanging" loading="lazy"><figcaption>Both fans screwed to the back</figcaption></figure>
  <figure><img src="{{ img | append: '/ventilateurs-montes-grille.jpg' | relative_url }}" alt="Front of the plate, fans visible behind the grilles" loading="lazy"><figcaption>Grille side</figcaption></figure>
</div>

Two fans will not be enough. I will add more in other places to improve the cooling.

## Immich, to replace Google Photos

<p><a href="https://immich.app/"><img src="{{ img | append: '/immich/immich-logo.svg' | relative_url }}" alt="Immich logo: a flower with five coloured petals and the word immich" style="width: 280px; max-width: 70%; border: 0;"></a></p>

[Immich](https://immich.app/) is a free and open source photo library (AGPL-3.0 licence) that you install on your own server. To me, it is Google Photos, with the same polished interface and the same habits, but at home, on my own machine.

![Montage of Immich screenshots: photo timeline, map, viewer with its details panel, and mobile app (people, places, albums, backup)]({{ img | append: '/immich/immich-interface.jpg' | relative_url }})
*Immich's web app and mobile app. Screenshot: [Immich](https://github.com/immich-app/immich) project, AGPL-3.0.*

What you get:

- **a web app**, to browse, search and share your photos from any browser;
- **Android and iOS apps**, which automatically back up the phone's photos to the server, just like Google Photos;
- **face recognition**: Immich groups photos by person, all you have to do is give them a name;
- **smart search**: type "beach", "dog" or "birthday cake" and Immich finds the photos, with no tags entered by hand;
- **a map** of every geotagged photo, **shared albums** with the family, and **memories** ("one year ago") to rediscover old photos.

![A person's page in Immich: all their photos grouped by date]({{ img | append: '/immich/immich-visages.jpg' | relative_url }})
*Face recognition: every photo of a person, found automatically. Screenshot: [Immich documentation](https://docs.immich.app/).*

### Why it is great

- **My photos stay at home.** All the processing, including the machine learning behind faces and search, runs on my machine. Nothing goes to Big Tech, nothing is used to train a model or to target ads.
- **No subscription.** No more paying every month for storage that grows every year: the only limit is the size of my drives.
- **No lock-in.** The code is public and the project very active. If it ever stops, my photos are still plain files on my drive.
- **The comfort of a mainstream app.** This is what sets it apart from a lot of self-hosted software: the whole family can use it without knowing anything about servers.

To try it without installing anything, there is an **[online demo](https://demo.immich.app/)**. To go further:

- the website: [immich.app](https://immich.app/);
- the documentation: [docs.immich.app](https://docs.immich.app/);
- the source code: [github.com/immich-app/immich](https://github.com/immich-app/immich).

## The backup in progress

Right now I am copying all the recovered data to the 8 TB drive. Then I will let Immich take care of everything: import, thumbnail generation, face recognition, search indexing. Given the amount of data, it may take a while: I will leave it running for several hours, maybe several days.

## Review

I am very happy, it is moving forward. The drawers are in place, every machine is powered, and the cable pass-through is finally the way I wanted it. Above all, the photos are being put somewhere safe, and the drive will then be used for my backups.

## What is left to do

- [x] Redo the cable pass-through: solid ribs in the TPU insert, reprint.
- [x] Add the second power strip.
- [x] Install the two hard drive drawers at the top (2U).
- [ ] Finish copying the data and let Immich process everything.
- [ ] Add a second 8 TB drive as a mirror.
- [ ] Fix the fan plate to the back of the rack and wire it up.
- [ ] Add more fans to complete the cooling.
- [ ] Replace the mains cables with the 50 cm ones.
- [ ] Choose what goes next to the drawers: Raspberry Pi or KVM.
- [ ] Choose a solution for the side panels.
