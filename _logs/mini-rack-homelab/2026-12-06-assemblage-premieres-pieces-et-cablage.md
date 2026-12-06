---
published: true
title: "Assemblage du cadre, des façades et des alimentations"
date: 2026-12-06
project: mini-rack-homelab
description: "Coupe des profilés, cadre fermé en bas et ouvert en haut, écrous et cales rouges dans les montants, bac des alimentations, multiprise et rondelles cuvettes imprimées : le rack prend forme."
image: "/assets/img/projets/mini-rack-homelab/2026-12-06-assemblage-premieres-pieces-et-cablage/rack-etabli.jpg"
session: ""
state: "en cours"
next_step: "Tout brancher et vérifier que les quatre serveurs et le switch fonctionnent dans le rack."
---

{% assign base = '/assets/img/projets/mini-rack-homelab' %}
{% assign img = '/assets/img/projets/mini-rack-homelab/2026-12-06-assemblage-premieres-pieces-et-cablage' %}

![Le mini-rack assemblé : switch et passe-câble en haut, quatre ProDesk, façade rouge ajourée en bas, poignées rouges sur le dessus]({{ img | append: '/rack-assemble.jpg' | relative_url }})
*Le rack à la fin de la soirée.*

## Objectif

Passer du modèle VibeCAD à un vrai rack : couper et assembler le cadre, imprimer les pièces, monter les façades et ranger les alimentations. Le pourquoi du projet est dans l'article [Mon homelab (enfin) dans un mini-rack 10 pouces]({% post_url 2026-12-06-mon-homelab-enfin-dans-un-mini-rack-10-pouces %}), les cotes dans la doc [Le rack 10 pouces en profilé 2020](/projets/mini-rack-homelab/rack-10-pouces/).

Le modèle complet : [ouvrir le rack dans VibeCAD](https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad), directement dans le navigateur. Le fichier [`mini-rack-homelab.vibecad`](https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad) et le reste des sources sont dans le dépôt [GitHub](https://github.com/Barbatronic/mini-rack-homelab).

## Coupe des profilés

Samedi, j'ai coupé les profilés 2020 à la scie à onglet : 4 montants de 486 mm, 4 traverses de 222 mm et 4 traverses de côté de 270 mm. J'ai bien ébavuré chaque coupe. Aucun souci pour la suite.

<div class="gallery">
  <figure><img src="{{ base | append: '/coupe-profiles.jpg' | relative_url }}" alt="Profilé 2020 noir calé sur une scie à onglet" loading="lazy"><figcaption>Coupe à la scie à onglet</figcaption></figure>
  <figure><img src="{{ base | append: '/profiles-coupes.jpg' | relative_url }}" alt="Profilés 2020 noirs coupés à longueur, rangés par lots" loading="lazy"><figcaption>Montants et traverses coupés</figcaption></figure>
</div>

## Cadre : fermé en bas, ouvert en haut

Je me suis un peu écarté du rack d'Alban pour l'assemblage :

- **En bas**, les coins sont assemblés avec les connecteurs d'angle internes.
- **En haut**, j'ai laissé les coins ouverts pour pouvoir glisser des écrous dans les rainures plus tard. Les traverses du haut sont tenues par de simples équerres en L. Ce n'est pas encore dans le modèle VibeCAD, qui a des connecteurs d'angle aux huit coins.

Avant de fermer, j'ai déjà passé des écrous dans les rails. Je pourrai en rajouter par le haut, mais ça me fait des points de fixation déjà en place.

<div class="gallery">
  <figure><img src="{{ base | append: '/coin-assemble.jpg' | relative_url }}" alt="Coin inférieur du cadre : trois profilés assemblés sans pièce visible" loading="lazy"><figcaption>Coin du bas, connecteur interne</figcaption></figure>
  <figure><img src="{{ base | append: '/ecrou-traverse.jpg' | relative_url }}" alt="Traverse du haut avec un écrou à glisser dans la rainure" loading="lazy"><figcaption>Traverse du haut, écrou déjà en place</figcaption></figure>
  <figure><img src="{{ base | append: '/ecrous-rainure.jpg' | relative_url }}" alt="Base du cadre avec deux écrous dans la rainure avant" loading="lazy"><figcaption>Écrous passés dans le rail avant</figcaption></figure>
</div>

## Impressions

- les racks des quatre ProDesk ;
- la façade et le plateau du switch Netgear ;
- le bac du bas, qui range les alimentations ;
- les 4 plaques d'angle qui portent les pieds, sous le cadre ;
- les pieds en TPU, vissés dans les plaques d'angle par une vis M8 ;
- les 2 poignées, que j'ai redessinées : ce ne sont pas celles d'Alban.

<div class="gallery">
  <figure><img src="{{ base | append: '/support-impression.jpg' | relative_url }}" alt="Racks noirs des ProDesk sur le plateau de l'imprimante" loading="lazy"><figcaption>Les racks des ProDesk en cours d'impression</figcaption></figure>
  <figure><img src="{{ base | append: '/plaques-angle.jpg' | relative_url }}" alt="Quatre plaques d'angle triangulaires noires sur le plateau d'impression" loading="lazy"><figcaption>Plaques d'angle pour les pieds</figcaption></figure>
  <figure><img src="{{ base | append: '/poignees-impression.jpg' | relative_url }}" alt="Deux poignées rouges sur le plateau d'impression" loading="lazy"><figcaption>Les deux poignées</figcaption></figure>
  <figure><img src="{{ base | append: '/pieds-impression.jpg' | relative_url }}" alt="Pieds noirs en TPU sur le plateau d'impression" loading="lazy"><figcaption>Les pieds en TPU</figcaption></figure>
  <figure><img src="{{ base | append: '/pied-insert.jpg' | relative_url }}" alt="Pied en TPU tenu dans la main, une vis M8 prise dedans" loading="lazy"><figcaption>Un pied avec sa vis M8</figcaption></figure>
</div>

J'ai ensuite assemblé tout le cadre, puis posé les pieds et les poignées.

<div class="gallery">
  <figure><img src="{{ base | append: '/cadre-pieds.jpg' | relative_url }}" alt="Cadre en profilé retourné, pieds vers le haut, pendant la fixation des pieds aux coins" loading="lazy"><figcaption>Le cadre retourné, pieds vers le haut, pendant leur fixation</figcaption></figure>
  <figure><img src="{{ base | append: '/cadre-poignees.jpg' | relative_url }}" alt="Poignée rouge imprimée sur le haut du cadre" loading="lazy"><figcaption>Une poignée en place</figcaption></figure>
</div>

## Écrous et cales dans les montants

Une fois le cadre debout, j'ai empilé les écrous et les cales rouges dans la rainure avant des montants, pour que chaque écrou tombe à la bonne hauteur.

Deux écarts par rapport à ce que j'avais prévu :

- **Deux écrous par U, pas trois** comme sur un rack classique. Vu la taille des équipements, deux vis suffisent. Au pire, je les enlèverai.
- **Pas de petites cales entre deux U.** Elles ne font que 2,7 mm et avaient tendance à partir sur les côtés. Je les ai laissées de côté et j'ai réglé les écrous à la main. C'est plutôt une bonne chose, parce que j'ai dû ajuster un peu mes façades au montage.

<div class="gallery">
  <figure><img src="{{ img | append: '/ecrous-cales.jpg' | relative_url }}" alt="Sachet d'écrous à glisser et tas de cales rouges imprimées devant le cadre" loading="lazy"><figcaption>Écrous M5 et cales rouges</figcaption></figure>
  <figure><img src="{{ img | append: '/montants-cales.jpg' | relative_url }}" alt="Montants avant du cadre remplis d'écrous et de cales rouges" loading="lazy"><figcaption>Les montants garnis</figcaption></figure>
  <figure><img src="{{ img | append: '/cadre-debout.jpg' | relative_url }}" alt="Cadre 10U debout, cales rouges visibles sur toute la hauteur des montants" loading="lazy"><figcaption>Le cadre debout</figcaption></figure>
</div>

## Alimentations

J'ai trié les blocs d'alimentation des quatre PC et je les ai rangés dans le bac du bas, tenus par une sangle. Les câbles côté PC (prise jack) sont très longs, mais je ne peux pas y faire grand-chose. Côté secteur, ils font plus de 1,50 m : j'ai commandé des câbles de 50 cm. En attendant, j'ai monté ceux que j'avais pour pouvoir faire mes essais.

<div class="gallery">
  <figure><img src="{{ img | append: '/alimentations-vrac.jpg' | relative_url }}" alt="Quatre blocs d'alimentation noirs et leurs câbles emmêlés sur l'établi" loading="lazy"><figcaption>Au départ</figcaption></figure>
  <figure><img src="{{ img | append: '/alimentations-bac.jpg' | relative_url }}" alt="Quatre blocs d'alimentation alignés dans le bac rouge, tenus par une sangle" loading="lazy"><figcaption>Rangés dans le bac</figcaption></figure>
  <figure><img src="{{ img | append: '/bac-installe.jpg' | relative_url }}" alt="Bac rouge des alimentations installé en bas du cadre" loading="lazy"><figcaption>Le bac en place, en bas du rack</figcaption></figure>
  <figure><img src="{{ img | append: '/alimentations-cablees.jpg' | relative_url }}" alt="Alimentations dans le bac avec leurs câbles secteur branchés" loading="lazy"><figcaption>Câbles secteur branchés</figcaption></figure>
</div>

## Multiprise

Je comptais reprendre les supports de multiprise d'Alban. Au démontage, je me suis rendu compte que ma multiprise n'a pas du tout le même écartement ni le même système de fixation que la sienne. Finalement, elle s'installe très bien sans. Je l'ai donc montée telle quelle. Une deuxième arrive, parce qu'il me faut plus de quatre prises.

![Multiprise métallique fixée directement sur un montant du rack]({{ img | append: '/multiprise.jpg' | relative_url }})
*La multiprise, fixée sans support imprimé.*

## Rondelles cuvettes

J'avais bien des vis M5, mais trop longues pour l'épaisseur des façades imprimées. J'ai donc imprimé des rondelles cuvettes, en rouge et noir en alternance. Elles rattrapent la longueur, passent avec des vis de 12 mm et rendent l'ensemble un peu plus joli.

![Façade du switch Netgear vissée sur le montant avec deux rondelles cuvettes rouges]({{ img | append: '/rondelles-cuvettes.jpg' | relative_url }})
*Deux rondelles cuvettes rouges sur la façade du switch.*

## Le rack monté

Tout est installé : le switch en haut, les quatre ProDesk, et le bac des alimentations en bas.

<div class="gallery">
  <figure><img src="{{ img | append: '/rack-monte.jpg' | relative_url }}" alt="Rack couché sur l'établi : switch, quatre ProDesk étiquetés et façade rouge ajourée" loading="lazy"><figcaption>Les façades en place</figcaption></figure>
  <figure><img src="{{ img | append: '/rack-face.jpg' | relative_url }}" alt="Rack debout vu de trois quarts avant, câbles réseau branchés au switch" loading="lazy"><figcaption>Vu de face</figcaption></figure>
  <figure><img src="{{ img | append: '/rack-cote.jpg' | relative_url }}" alt="Rack vu de côté, câbles qui descendent vers le bac des alimentations" loading="lazy"><figcaption>Vu de côté</figcaption></figure>
</div>

![Le mini-rack monté sur l'établi, poignées rouges et façade ajourée en bas]({{ img | append: '/rack-etabli.jpg' | relative_url }})
*Le rack prend forme.*

## Le petit raté du soir : le passe-câble

La dernière pièce est un passe-câble sous le switch, qui doit tenir les câbles RJ45 au même endroit. Il est en deux parties : une façade rouge en PLA avec une fente, et un insert en TPU avec de petites languettes qui pincent les câbles.

Ce n'est pas encore ça. La pièce rouge est bonne, et l'idée des languettes fonctionne. Mais l'insert n'est pas fixé proprement dans la façade, et le TPU manque de tenue à certains endroits : il lui faut des raidisseurs. Pas le temps de reprendre ça ce soir : je modifie les fichiers et je le réimprime demain.

<div class="gallery">
  <figure><img src="{{ img | append: '/passe-cable-facade.jpg' | relative_url }}" alt="Façade rouge sous le switch, avec une fente horizontale où passent les câbles réseau" loading="lazy"><figcaption>La façade rouge et sa fente</figcaption></figure>
  <figure><img src="{{ img | append: '/passe-cable-tpu-impression.jpg' | relative_url }}" alt="Insert noir en TPU à fines languettes sur le plateau d'impression" loading="lazy"><figcaption>L'insert TPU à languettes, à l'impression</figcaption></figure>
  <figure><img src="{{ img | append: '/passe-cable-monte.jpg' | relative_url }}" alt="Passe-câble monté sous le switch, câbles réseau tressés qui passent dans l'insert" loading="lazy"><figcaption>Monté, câbles en place</figcaption></figure>
  <figure><img src="{{ img | append: '/passe-cable-detail.jpg' | relative_url }}" alt="Gros plan sur l'insert TPU qui dépasse de la façade rouge, câble réseau qui le traverse" loading="lazy"><figcaption>L'insert n'est pas encore bien tenu</figcaption></figure>
</div>

## Bilan

Je suis plutôt content du rendu, ça fait super bien. Mais il reste plusieurs points à reprendre :

- **Le câblage prend beaucoup de place.** Il reste très peu d'espace à l'intérieur, et c'est encore un peu le bazar. Les câbles de 50 cm devraient déjà bien aider, mais il faudra trouver une vraie solution.
- **Il faut libérer le haut du rack.** Il me reste un peu de place en haut, et je dois y mettre les deux tiroirs de disque dur pour les sauvegardes. Je vais regarder comment descendre l'alimentation pour laisser plus de place au-dessus.
- **Plus qu'une U de libre en haut.** Les deux tiroirs prennent 2U, ce qui ne laisse plus qu'une U pour terminer le rack. Je ne sais pas encore ce que j'y mettrai : un écran, des commandes, ou un des ProDesk qui me restent, pour faire des essais ou de la redondance.
- **De la place à côté des tiroirs.** Les deux tiroirs n'occupent que les deux tiers de la largeur. Dans le tiers restant, je pourrais loger un Raspberry Pi pour mes essais, ou un KVM pour administrer les machines à distance, ce qui ne serait pas une mauvaise idée.
- **La ventilation n'est pas encore traitée.** Tant que le rack est ouvert, ce n'est pas un gros souci. Mais il n'y a aucune entrée d'air par le dessous : il faudra y penser avant de fermer les côtés.
- **Les carters latéraux ne sont pas choisis.** Je ne sais pas encore quelle solution je vais prendre.

## Ce qui reste à faire

- [ ] Reprendre le passe-câble : fixation de l'insert TPU dans la façade, raidisseurs, réimpression.
- [ ] Tout brancher et vérifier que les serveurs et le switch fonctionnent.
- [ ] Remplacer les câbles secteur par les câbles de 50 cm.
- [ ] Ajouter la deuxième multiprise.
- [ ] Ranger le câblage pour gagner de la place à l'intérieur.
- [ ] Descendre l'alimentation et installer les deux tiroirs de disque dur en haut (2U).
- [ ] Choisir quoi mettre à côté des tiroirs : Raspberry Pi ou KVM.
- [ ] Choisir quoi mettre dans la dernière U : écran, commandes ou ProDesk de plus.
- [ ] Prévoir la ventilation, avec une entrée d'air par le dessous.
- [ ] Choisir une solution pour les carters latéraux.
- [ ] Mettre à jour le modèle VibeCAD : équerres en L en haut, rondelles cuvettes, passe-câble.
