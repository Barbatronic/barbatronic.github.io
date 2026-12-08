---
published: true
title: "Mini-rack homelab"
code: P-40
description: "Mon homelab dans un mini-rack 10 pouces fait maison : profilé 2020, façades imprimées en 3D et mini-PC sous Linux."
status: en-cours
updated: 2026-12-08   # dernière activité : ordre de /projets/
tags: [homelab, impression-3d, open-source]
stack: [Profilé 2020, Impression 3D, VibeCAD, Ubuntu Server, Docker, ZFS, Home Assistant]
featured: false
featured_order: 99
repo: "https://github.com/Barbatronic/mini-rack-homelab"
image: "/assets/img/projets/mini-rack-homelab/cover.png"
image_caption: "Le mini-rack 10U en profilé 2020, façades et supports imprimés en 3D (rendu VibeCAD)"
links:
  - { label: "Ouvrir le rack dans VibeCAD", url: "https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad" }
  - { label: "Le rack 10 pouces d'Alban Petit", url: "https://albanpetit.com/fr/post/rack-10inch/" }
---

Mon homelab rangé dans un **rack 10 pouces** que je fabrique moi-même : un cadre en profilé aluminium 2020, des façades et des supports imprimés en 3D, et des mini-PC HP qui font tourner les services de la maison.

Le projet a deux volets :

- **le matériel** : la conception et la fabrication du rack, avec des fichiers ouverts (CAO VibeCAD, STEP, 3MF) ;
- **l'infrastructure** : ce qui tourne dessus, avec quels outils, et comment c'est organisé.

Le *pourquoi* est dans l'article [Mon homelab (enfin) dans un mini-rack 10 pouces](/blog/2026/12/mon-homelab-enfin-dans-un-mini-rack-10-pouces/).

## Inspiration

Ce rack s'inspire beaucoup de celui de mon collègue et ami [Alban Petit](https://albanpetit.com/fr/post/rack-10inch/), documenté sur son site, ses fichiers sur [GitHub](https://github.com/albanpetit/homelab). J'ai repris les mêmes dimensions de cadre pour qu'on puisse échanger nos pièces, et ses fichiers pour les supports de la multiprise. Pour le reste, je me suis adapté au matériel que j'avais. Son rack s'inspire lui-même du [Mini Rack](https://mini-rack.jeffgeerling.com/) de Jeff Geerling.

## Le rack

| Élément | Valeur |
|---|---|
| Format | 10 pouces, 10U |
| Hors tout | 262 × 310 × 486 mm |
| Cadre | Profilé 2020, connecteurs d'angle internes |
| Fixation des modules | Écrous à glisser M5 dans la rainure avant, calés par des entretoises imprimées |
| Façades | Imprimées en 3D, générées à la hauteur voulue (1U à 4U) |

Le cadre n'utilise pas de montants de rack percés : les modules se vissent dans la rainure des profilés, et des cales imprimées placent chaque écrou à la bonne hauteur. Le détail des cotes et des choix est dans la doc.

## Ce qui tourne dedans

Trois mini-PC HP ProDesk 405 G4 sous Ubuntu Server, un quatrième sous Home Assistant OS, un switch Netgear GS308E.

| Machine | Rôle |
|---|---|
| srv-apps | Applications déployées avec Coolify : tableau de bord Homarr, supervision Beszel, Portainer |
| srv-jeux | Serveurs de jeux (Minecraft, Valheim) gérés par AMP |
| srv-photos | Photothèque Immich et stockage central sur ZFS |
| Home Assistant | Domotique |

## Avancement

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-pieds.jpg' | relative_url }}" alt="Cadre en profilé 2020 retourné, pieds imprimés aux coins" loading="lazy"><figcaption>Le cadre assemblé, retourné pieds vers le haut</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg' | relative_url }}" alt="Poignée rouge imprimée sur le haut du cadre" loading="lazy"><figcaption>Une des deux poignées</figcaption></figure>
</div>

- Cadre : coupé et assemblé (10U, 310 mm de profondeur), avec pieds, plaques d'angle et poignées imprimés.
- Façades : générateur paramétrique prêt, façade du switch dessinée et vérifiée.
- Serveurs : les quatre machines sont installées et supervisées.
- Stockage : boîtier USB 2 baies installé en haut du rack, premier disque de 8 To en cours de remplissage avec les photos récupérées de l'ancien NAS.
- Ventilation : plaque pour deux ventilateurs Arctic de 80 mm imprimée, à fixer à l'arrière.
