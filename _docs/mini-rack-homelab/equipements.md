---
published: true
title: "Équipements et supports"
project: mini-rack-homelab
order: 2
date: 2026-12-06 19:00:00 +0100
description: "Cotes d'intégration du HP ProDesk 405 G4 Mini et du switch Netgear GS308E, et la façade 1U du switch."
---

Pour chaque équipement, je relève les cotes utiles et je dessine une enveloppe 3D simplifiée dans VibeCAD. Elle sert à placer les supports et les façades sans avoir l'appareil sous la main.

## Prévu dans le rack

- les mini-PC HP ProDesk 405 G4 Desktop Mini, 1U chacun ;
- 1 switch Netgear GS308E, 1U ;
- un panneau de brassage et un panneau à brosse ;
- alimentation : une multiprise C13 4 prises pour les mini-PC (câbles C14 vers C5) et une multiprise Schuko 4 prises pour les transformateurs. Moins de 250 W au total. Les supports de la multiprise reprennent les fichiers d'[Alban Petit](https://albanpetit.com/fr/post/rack-10inch/).

Le stockage (boîtier USB 2 baies) reste hors du rack, à cause des vibrations et de la place.

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/serveurs-empiles.jpg' | relative_url }}" alt="Quatre mini-PC HP étiquetés srv-jeux, srv-home assistant, srv-photos et srv-apps, empilés sous le switch Netgear" loading="lazy"><figcaption>Les quatre ProDesk et le switch, avant le rack</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cables-avant.jpg' | relative_url }}" alt="Blocs d'alimentation, câbles réseau et multiprises emmêlés sur l'établi" loading="lazy"><figcaption>Alimentations et câbles à ranger</figcaption></figure>
</div>

## HP ProDesk 405 G4 Desktop Mini

Même boîtier que l'EliteDesk 800 G4 Mini et le ProDesk 400 G3 Mini.

Cotes ci-dessous : origine au coin avant gauche du dessous, façade vers soi.

| Élément | Valeur | Source |
|---|---|---|
| Largeur × profondeur × hauteur | 177 × 175 × 34,2 mm | Fiche HP |
| Trous du dessous | 4 trous, VESA 100 × 100, taraudés M4 | Modèles communautaires |
| Position en largeur | 38,5 et 138,5 mm (centrés) | Modèle MakerWorld |
| Position depuis la façade | 45 et 145 mm | Modèle MakerWorld |
| Trou de passage dans un support | Ø 4,5 mm | Modèle MakerWorld |
| Découpe de façade | 177,1 × 34,2 mm, angles R6 | Modèle MakerWorld |

Le motif VESA est centré en largeur, mais **pas en profondeur** : il est décalé de 7 mm vers l'arrière. Un modèle STEP de ProDesk 400 G6 Mini (même gabarit) le confirme, à 0,5 mm près (44,5 contre 45 mm depuis la façade). Garder des trous oblongs ou Ø 4,5 dans les supports.

Sous le PC : une zone d'appui d'environ 3,9 mm de haut et 4 pieds. Hauteur totale avec les pieds : environ 39 mm.

HP ne publie pas de modèle 3D du boîtier. L'enveloppe dessinée comprend le corps à arêtes longues R6, la zone d'appui, les pieds et les 4 trous M4. Repère : origine au centre de la façade ; X largeur, Y profondeur (0 = façade), Z hauteur.

À vérifier au pied à coulisse avant une série.

## Netgear GS308E

Switch 8 ports Gigabit, monté ports vers l'avant.

| Élément | Valeur | Source |
|---|---|---|
| Boîtier | 158 × 101 × 29 mm (avec pieds) | Fiche Netgear |
| Boîtier mesuré, sans pieds | 158,5 × 101,5 × 26,5 mm | Mesure communautaire |
| Fentes de fixation sous le switch | 2, à ± 37,3 mm du centre et 31,5 mm de la face avant | Support Printables |
| Poids | 0,5 kg | Fiche Netgear |

Le support de référence (« NetGear GS308E 10" Mini Rack » de fuzzymakes, Printables, CC BY-SA 4.0) pose le switch à plat sur un plateau, ses fentes sur deux ergots, sans vis. Ses trous sont à 237 mm d'entraxe : il n'est pas compatible avec ce rack (242 mm).

### Façade 1U du switch

Dessinée dans VibeCAD à partir de la façade générée, avec toutes les esquisses entièrement cotées :

- façade 1U 262 × 43,65 × 3 mm, vis à 242 mm, chanfreins avant 0,4 mm et coins 3 mm ;
- arrière plein de 221,4 mm × 5 mm ;
- fenêtre de 158,9 × 26,9 mm : le switch sans pieds plus 0,2 mm par côté, il affleure l'avant ;
- variante complète : plateau de 5 mm sur 89 mm de profondeur, flancs de 6 mm, 2 ergots (base 9,5 × 3,5 mm, sommet 5 × 2 mm, hauteur 2,4 mm) dans les fentes du switch.

Le 3MF est orienté face avant sur le plateau.
