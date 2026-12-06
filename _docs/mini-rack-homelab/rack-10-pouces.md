---
published: true
title: "Le rack 10 pouces en profilé 2020"
project: mini-rack-homelab
order: 1
date: 2026-12-07 08:00:00 +0100
description: "Cotes du cadre 10U, fixation des équipements dans la rainure du profilé, cales imprimées et façades générées."
---

<div class="callout" markdown="1">
<p class="callout-title">Inspiration</p>

Ce rack s'inspire du rack 10 pouces d'[Alban Petit](https://albanpetit.com/fr/post/rack-10inch/) ([fichiers sur GitHub](https://github.com/albanpetit/homelab)). Mêmes dimensions de cadre, pour que nos pièces soient interchangeables, et mêmes supports de multiprise. Le reste est adapté à mon matériel.
</div>

Le rack est un cadre en profilé aluminium 2020. Il n'a pas de montants de rack percés : les équipements se vissent sur des écrous à glisser dans la rainure avant des montants, et des cales imprimées en 3D placent chaque écrou à la hauteur normalisée.

{% include model-3d.html src="/assets/img/projets/mini-rack-homelab/mini-rack.glb" poster="/assets/img/projets/mini-rack-homelab/cover.png" alt="Le mini-rack 10U en 3D : cadre en profilé 2020, façades, poignées, pieds et multiprise" caption="Le rack exporté de VibeCAD : faites-le tourner à la souris." load_on_click=true %}

[Ouvrir le rack dans VibeCAD](https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad) · [le fichier .vibecad sur GitHub](https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad)

## Le fichier VibeCAD

Tout le rack tient dans un seul projet VibeCAD, [`mini-rack-homelab.vibecad`](https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad). Le [lien d'ouverture](https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad) le charge directement dans le navigateur, sans rien installer : l'atelier **Pièces** montre chaque pièce et son historique, l'atelier **Assemblage** montre les liaisons et la vue éclatée.

L'assemblage est construit par blocs, du plus petit au plus grand :

| Bloc | Contenu | Liaisons |
|---|---|---|
| EnsembleLargeur | 1 traverse de 222 mm + 2 raccords d'angle 3 voies | 6 |
| CadreFacade | 2 montants de 486 mm + 2 EnsembleLargeur : un cadre avant ou arrière | 9 |
| Cadre | 2 CadreFacade + 4 traverses de côté de 270 mm + 4 coins inférieurs + 4 pieds | 31 |
| PowerPlug | La multiprise : corps et deux flasques, importés | 2 |
| Assemblage | Cadre, façades, poignées et multiprise | 12 |

- **Profilés** : fonction *Profilé* de VibeCAD (V-slot 20 × 20), une pièce par longueur, insérée plusieurs fois.
- **Raccord d'angle 3 voies** : composant de la [bibliothèque VibeCAD-Components](https://github.com/Barbatronic/VibeCAD-Components).
- **Façades** : 4 façades 1U ProDesk, la façade 1U du switch GS308E avec son plateau, une façade 1U passe-câbles RJ45, et une façade arrière provisoire : l'arrière n'est pas encore décidé.
- **Pièces imprimées** : poignées, coins inférieurs et pieds, dessinés dans le projet.
- **Matières** : aluminium pour le cadre, PLA noir et rouge pour les façades et les poignées, PETG noir pour les pieds. Le bouton *Matières* affiche les couleurs réelles.
- **Paramètres** : `largeurInterne` (222), `ProfondeurInterne` (270), `Hauteur` (486).

Le GLB de la visionneuse ci-dessus est l'export *Assemblage → Exporter → GLB* de ce projet.

## Normes du 10 pouces

| Mesure | Valeur |
|---|---|
| Largeur de façade | 254 mm |
| Entraxe des vis (standard) | 236,5 mm |
| 1U | 44,45 mm |
| Trous dans une U | à 6,35, 22,225 et 38,1 mm du bas de l'U |
| Écarts entre trous | 15,875 – 15,875 – 12,7 mm |
| Profondeur | non normalisée |

## Cadre retenu : 10U, 310 mm de profondeur

Avec la vis au centre de la rainure, **passage intérieur = entraxe des vis − 20 mm**. Avec l'entraxe standard de 236,5 mm, il ne resterait que 216,5 mm de passage. J'ai gardé le passage du rack d'Alban Petit, **222 mm**, pour pouvoir échanger nos pièces, ce qui place les vis à **242 mm d'entraxe**.

| Mesure | Valeur |
|---|---|
| Hors tout | 262 × 310 × 486 mm |
| Passage intérieur | 222 mm |
| Entraxe des vis | 242 mm |
| Montants | 4 × 486 mm |
| Traverses avant et arrière | 4 × 222 mm |
| Traverses de côté | 4 × 270 mm |
| Façades | 262 mm de large, au ras du cadre |

Formules : montant = N × 44,45 + 2 × 20 + 2 mm de jeu (N = nombre d'U) ; traverse de côté = profondeur − 40 mm.

<div class="callout" markdown="1">
<p class="callout-title">Modules du commerce</p>

Un module 10 pouces du commerce ou téléchargé est prévu pour 236,5 mm d'entraxe. Sur ce rack, il lui faut des trous oblongs d'au moins 10,5 mm, ou des trous repris en CAO. Les façades de ce projet sont dessinées directement pour 242 mm.
</div>

## Assemblage du cadre

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/coupe-profiles.jpg' | relative_url }}" alt="Profilé 2020 noir calé sur une scie à onglet" loading="lazy"><figcaption>Coupe des profilés à la scie à onglet</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/profiles-coupes.jpg' | relative_url }}" alt="Profilés 2020 noirs coupés à longueur, rangés par lots" loading="lazy"><figcaption>Montants et traverses coupés</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/equerre-interne.jpg' | relative_url }}" alt="Équerre interne en L pour profilé 2020" loading="lazy"><figcaption>Équerre interne, serrée par vis sans tête</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/coin-assemble.jpg' | relative_url }}" alt="Coin du cadre : trois profilés assemblés sans pièce visible" loading="lazy"><figcaption>Un coin assemblé : les connecteurs restent dans les rainures</figcaption></figure>
</div>

- Kit de connecteurs internes : 10 connecteurs d'angle 3 voies et 20 équerres en L, serrés par vis sans tête. Les 8 coins prennent 8 connecteurs 3 voies.
- Les connecteurs se montent dans les rainures intérieures et arrière des montants. **La rainure avant reste libre** pour les écrous et les cales.
- L'arrière des façades (10 mm) reste devant les traverses avant (20 mm) : pas de conflit avec les connecteurs. Au-delà de 18 mm de profondeur d'arrière, vérifier aux U du haut et du bas.

## Fixation des équipements

Un équipement ne se visse jamais directement dans le cadre : il est porté par une **façade imprimée**, et c'est la façade qui se visse sur les montants.

<figure class="schema"><svg viewBox="0 0 800 470" role="img" aria-label="Empilage des écrous et des cales dans la rainure avant d'un montant"><defs><marker id="m5" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrow" d="M0,0 L10,5 L0,10 z"/></marker></defs><rect class="b" x="150" y="25.0" width="50.0" height="425.0"/><text class="t-s t-m" x="175.0" y="15.0" text-anchor="middle">suite jusqu'à 10U</text><line class="w-dash" x1="175.0" y1="25.0" x2="175.0" y2="450"/><rect class="b-soft" x="155" y="394.1" width="40.0" height="55.9"/><line class="w" x1="146" y1="422.1" x2="126" y2="422.1"/><text class="t-s" x="120.0" y="426.1" text-anchor="end">cale 22,35</text><rect class="b-ink" x="155" y="369.1" width="40.0" height="25.0"/><rect class="b-soft" x="155" y="314.8" width="40.0" height="54.4"/><line class="w" x1="146" y1="341.9" x2="126" y2="341.9"/><text class="t-s" x="120.0" y="345.9" text-anchor="end">cale 21,75</text><rect class="b-ink" x="155" y="289.8" width="40.0" height="25.0"/><rect class="b-soft" x="155" y="283.0" width="40.0" height="6.8"/><line class="w" x1="146" y1="286.4" x2="126" y2="286.4"/><text class="t-s" x="120.0" y="290.4" text-anchor="end">cale 2,7</text><rect class="b-ink" x="155" y="258.0" width="40.0" height="25.0"/><rect class="b-soft" x="155" y="203.6" width="40.0" height="54.4"/><line class="w" x1="146" y1="230.8" x2="126" y2="230.8"/><text class="t-s" x="120.0" y="234.8" text-anchor="end">cale 21,75</text><rect class="b-ink" x="155" y="178.6" width="40.0" height="25.0"/><rect class="b-soft" x="155" y="171.9" width="40.0" height="6.8"/><line class="w" x1="146" y1="175.2" x2="126" y2="175.2"/><text class="t-s" x="120.0" y="179.2" text-anchor="end">cale 2,7</text><rect class="b-ink" x="155" y="146.9" width="40.0" height="25.0"/><rect class="b-soft" x="155" y="92.5" width="40.0" height="54.4"/><line class="w" x1="146" y1="119.7" x2="126" y2="119.7"/><text class="t-s" x="120.0" y="123.7" text-anchor="end">cale 21,75</text><rect class="b-ink" x="155" y="67.5" width="40.0" height="25.0"/><line class="w-dash" x1="200.0" y1="397.5" x2="680" y2="397.5"/><text class="t-h" x="660.0" y="347.0" text-anchor="middle">U1</text><line class="w-dash" x1="200.0" y1="286.4" x2="680" y2="286.4"/><text class="t-h" x="660.0" y="235.9" text-anchor="middle">U2</text><line class="w-dash" x1="200.0" y1="175.2" x2="680" y2="175.2"/><text class="t-h" x="660.0" y="124.8" text-anchor="middle">U3</text><line class="w-dash" x1="200.0" y1="64.1" x2="680" y2="64.1"/><rect class="b-dash" style="fill:none" x="150" y="176.2" width="470" height="109.1"/><text class="t-s t-b" x="220.0" y="234.8" text-anchor="start">FAÇADE 1U · 262 mm, vis à 242 mm</text><rect class="w" x="164.0" y="267.0" width="22" height="7" rx="3.5"/><circle class="b" cx="175.0" cy="270.5" r="5"/><rect class="w" x="164.0" y="187.6" width="22" height="7" rx="3.5"/><circle class="b" cx="175.0" cy="191.1" r="5"/><line class="w" x1="191.0" y1="191.1" x2="216" y2="200.1"/><text class="t-s" x="220.0" y="204.1" text-anchor="start">vis M5 × 10 dans un trou oblong</text><text class="t-s t-m" x="208.0" y="385.6" text-anchor="start">trou bas · 6,35</text><text class="t-s t-m" x="208.0" y="306.2" text-anchor="start">trou haut · 38,1</text><rect class="b-ink" x="380" y="422.0" width="16" height="10"/><text class="t-s" x="404.0" y="431.0" text-anchor="start">écrou à glisser M5, 10 mm</text><rect class="b-soft" x="380" y="437.0" width="16" height="10"/><text class="t-s" x="404.0" y="446.0" text-anchor="start">cale imprimée</text></svg><figcaption>Vue de face du bas d'un montant avant : les cales imprimées placent chaque écrou dans l'axe d'un trou normalisé. Cotes en mm, oreilles à deux trous par U.</figcaption></figure>

1. **Les écrous et les cales s'empilent dans la rainure avant** de chaque montant, en partant du bas : une cale, un écrou, une cale, un écrou… Les cales imposent la hauteur de chaque écrou : rien à mesurer ni à serrer pendant le montage.
2. **Tout le montant est rempli.** Chaque U a ses deux écrous en place, même sans équipement : on peut ajouter ou déplacer une façade sans tout démonter.
3. **La façade se visse** avec deux vis M5 × 10 par côté, dans des trous oblongs (2 mm de marge) qui rattrapent les écarts d'impression et d'empilage.
4. **L'équipement repose sur la façade** : plateau et ergots pour le switch, façade à sa forme pour les ProDesk.

| Élément | Choix |
|---|---|
| Écrous | À glisser, M5, pour rainure de 6 mm, 10 mm de long |
| Vis | M5 × 10 (le M6 ne rentre pas dans un 2020) |
| Quantité | 2 écrous par U sur 4 montants : 80 écrous pour 10U |
| Accès | Par le haut des montants : les raccords d'angle laissent la rainure avant ouverte |

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/ecrou-traverse.jpg' | relative_url }}" alt="Écrou à glisser dans la rainure d'une traverse" loading="lazy"><figcaption>Écrou à glisser dans une traverse</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/ecrous-rainure.jpg' | relative_url }}" alt="Base du cadre avec deux écrous dans la rainure avant" loading="lazy"><figcaption>Écrous en place dans la rainure avant</figcaption></figure>
</div>

## Cales imprimées

Les écrous sont empilés dans la rainure, séparés par des cales imprimées. Pour un écrou de 10 mm de long :

**Cale = écart entre deux trous − longueur de l'écrou.**

| Entre | Cale |
|---|---|
| Bas du montant et premier trou de U1 | 22,35 mm |
| Deux trous d'une même U | 5,875 mm |
| Trou haut d'une U et trou bas de la suivante | 2,7 mm |
| Trou du haut et trou du bas d'une même U (oreilles 1U à 2 trous) | 21,75 mm |
| Même trou d'une U à la suivante | 34,45 mm |

Mesurer ses écrous au pied à coulisse avant d'imprimer : la longueur change d'un fournisseur à l'autre.

Les cales ont une section en T qui suit celle de l'écrou, un jeu latéral, une correction de longueur et des chanfreins haut et bas, pour une impression debout sans support.

## Façades

Les façades sont générées de 1U à 4U :

- largeur 262 mm, hauteur N × 44,45 − 0,8 mm, épaisseur 3 mm ;
- trous oblongs aux positions des écrous, avec 2 mm de marge ;
- chanfrein de 0,4 mm sur la face avant (bords et trous), coins chanfreinés à 3 mm ;
- à l'arrière, un bloc plein de 10 mm qui occupe la largeur intérieure entre les montants (0,3 mm de jeu par côté), à creuser en CAO selon l'équipement.

Elles s'impriment face avant sur le plateau, sans support.

Le modèle paramétrique de la façade 1U est un projet VibeCAD en 9 étapes, avec les paramètres `largeur`, `hauteur`, `epaisseur`, `entraxe`, `jeu`, `profondeur_arriere`, `chanfrein_coins` et `chanfrein_avant`. Repère : origine au centre de la face avant ; X largeur, Y profondeur (0 = face avant), Z hauteur.

## Pièces imprimées du cadre

Le cadre reçoit aussi des pièces imprimées : des plaques d'angle et des pieds sous le cadre, deux poignées sur le dessus, fixées par écrous à glisser dans les traverses, et un support qui range les blocs d'alimentation.

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/plaques-angle.jpg' | relative_url }}" alt="Quatre plaques d'angle triangulaires noires sur le plateau d'impression" loading="lazy"><figcaption>Plaques d'angle</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/pieds-impression.jpg' | relative_url }}" alt="Quatre pieds noirs imprimés sur le plateau" loading="lazy"><figcaption>Pieds</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/pied-insert.jpg' | relative_url }}" alt="Pied imprimé tenu entre deux doigts, écrou noyé dans un logement hexagonal" loading="lazy"><figcaption>Pied, écrou noyé dans son logement</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-pieds.jpg' | relative_url }}" alt="Cadre retourné, plaques d'angle et pieds montés aux coins" loading="lazy"><figcaption>Plaques d'angle et pieds montés</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/poignees-impression.jpg' | relative_url }}" alt="Deux poignées rouges sur le plateau d'impression" loading="lazy"><figcaption>Poignées</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg' | relative_url }}" alt="Poignée rouge vissée sur la traverse haute du cadre" loading="lazy"><figcaption>Poignée montée sur le cadre</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/support-impression.jpg' | relative_url }}" alt="Support noir à trois emplacements pour les blocs d'alimentation, en cours d'impression" loading="lazy"><figcaption>Support des alimentations</figcaption></figure>
</div>

## Panneaux latéraux et arrière

Pas encore décidés. Pour l'arrière, la façade du modèle est provisoire. Pour les côtés, le système d'Alban me plaît : chaque panneau porte quatre supports d'angle et une poignée, et vient se coller sur quatre connecteurs vissés sur le cadre. Supports et connecteurs contiennent un aimant néodyme ; on retire le panneau en tirant sur la poignée. Ses pièces sont dans [son dépôt](https://github.com/albanpetit/homelab/tree/main/mcad/main/stl).

## Fichiers

Le projet VibeCAD de l'ensemble et son rendu sont sur [GitHub](https://github.com/Barbatronic/mini-rack-homelab). [Ouvrir le rack dans VibeCAD](https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad), directement dans le navigateur.
