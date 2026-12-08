---
published: true
title: "Tiroirs de disques, ventilateurs et sauvegarde des photos"
date: 2026-12-08
project: mini-rack-homelab
description: "Support des deux tiroirs de disque dur, grille pour deux ventilateurs Arctic de 80 mm, passe-câble RJ45 rigidifié et deuxième multiprise : le haut du rack est occupé, et la récupération des photos de l'ancien NAS vers Immich est lancée."
image: "/assets/img/projets/mini-rack-homelab/2026-12-08-tiroirs-disques-ventilation-et-sauvegarde/rack-face.jpg"
session: ""
state: "en cours"
next_step: "Laisser Immich importer et analyser toute la photothèque, puis ajouter des ventilateurs."
---

{% assign img = '/assets/img/projets/mini-rack-homelab/2026-12-08-tiroirs-disques-ventilation-et-sauvegarde' %}

![Le mini-rack complet : tiroirs de disques en haut, switch, passe-câble, quatre ProDesk étiquetés et façade rouge ajourée en bas]({{ img | append: '/rack-face.jpg' | relative_url }})
*Le rack à la fin de la soirée, tiroirs de disques en haut.*

## Objectif

Terminer le haut du rack avec les deux tiroirs de disque dur, préparer la ventilation et reprendre le passe-câble raté au [log précédent]({% link _logs/mini-rack-homelab/2026-12-06-assemblage-premieres-pieces-et-cablage.md %}). Le tout avec une urgence : mettre à l'abri les photos de mon ancien NAS.

## Pourquoi c'est urgent

Mon ancien NAS, un Synology DS214, était en perdition. Le disque qui contenait mes photos commençait à se corrompre. J'ai récupéré le maximum de données, et je les sauvegarde maintenant sur un nouveau disque de 8 To. Je ferai un miroir avec un deuxième disque plus tard : pour l'instant, on est dans l'urgence, il faut d'abord sauver et récupérer les données.

![Synology DS214 poussiéreux, baies vides, posé sur un bureau]({{ img | append: '/synology-ds214.jpg' | relative_url }})
*Le Synology DS214, disques retirés.*

## Le support des tiroirs de disques

Hier soir, j'ai dessiné dans VibeCAD le support des deux tiroirs de disque dur. Le boîtier prend 2U et les deux tiers de la largeur du rack. Le tiers restant est laissé ouvert pour plus tard (Raspberry Pi ou KVM, comme prévu au dernier bilan).

<div class="gallery">
  <figure><img src="{{ img | append: '/tiroirs-support-cao.jpg' | relative_url }}" alt="Modèle VibeCAD du support des tiroirs et de la plaque des ventilateurs" loading="lazy"><figcaption>Le support des tiroirs et la plaque des ventilateurs dans VibeCAD</figcaption></figure>
  <figure><img src="{{ img | append: '/rack-cao-face.jpg' | relative_url }}" alt="Rack complet dans VibeCAD vu de face, tiroirs en haut" loading="lazy"><figcaption>Le rack complet, vu de face</figcaption></figure>
  <figure><img src="{{ img | append: '/rack-cao-arriere.jpg' | relative_url }}" alt="Rack complet dans VibeCAD vu de l'arrière, plaque à deux ventilateurs" loading="lazy"><figcaption>Vu de l'arrière, avec la plaque des ventilateurs</figcaption></figure>
</div>

Je l'ai imprimé et fixé dans le rack : ça s'est bien passé. Les tiroirs se glissent et se retirent par l'avant sans démonter quoi que ce soit.

<div class="gallery is-landscape">
  <figure><img src="{{ img | append: '/tiroirs-switch.jpg' | relative_url }}" alt="Boîtier Cenmate à deux tiroirs installé au-dessus du switch Netgear, logement libre à gauche" loading="lazy"><figcaption>Les deux tiroirs au-dessus du switch</figcaption></figure>
  <figure><img src="{{ img | append: '/tiroir-ouvert.jpg' | relative_url }}" alt="Main qui sort un tiroir de disque du boîtier dans le rack" loading="lazy"><figcaption>Un tiroir sorti</figcaption></figure>
</div>

## Deuxième multiprise

J'ai reçu la deuxième multiprise 4 prises. Elle finalise l'alimentation du rack : je peux brancher le boîtier des tiroirs et le dernier mini-PC, srv-photos, celui qui fait tourner Immich.

![Rack vu de trois quarts, deux multiprises fixées sur le côté gauche]({{ img | append: '/rack-trois-quarts.jpg' | relative_url }})
*Les deux multiprises sur le côté du rack.*

## Le passe-câble, version rigidifiée

Au dernier log, l'insert en TPU du passe-câble sortait de la façade : il n'était pas assez rigide. J'ai ajouté dans le modèle des renforts pleins à plusieurs endroits, au centre de la pièce. Cette fois, ça fonctionne très bien, et ça donne un aspect très fini à l'ensemble.

<div class="gallery is-landscape">
  <figure><img src="{{ img | append: '/passe-cable-renforts-cao.jpg' | relative_url }}" alt="Modèle VibeCAD de l'insert TPU, languettes coupées par des renforts pleins" loading="lazy"><figcaption>L'insert et ses renforts pleins</figcaption></figure>
  <figure><img src="{{ img | append: '/passe-cable-rj45.jpg' | relative_url }}" alt="Câbles RJ45 tressés qui sortent du switch et passent dans l'insert noir de la façade rouge" loading="lazy"><figcaption>Monté, câbles RJ45 en place</figcaption></figure>
</div>

## Grille pour les ventilateurs

J'avais en stock des ventilateurs Arctic F8 Silent de 80 mm. J'ai imprimé une plaque avec deux grilles pour en monter deux. Elle se fixera à l'arrière du rack et assurera la ventilation basse.

<div class="gallery">
  <figure><img src="{{ img | append: '/grille-ventilateurs.jpg' | relative_url }}" alt="Plaque noire imprimée avec deux grilles rondes à motif triangulé" loading="lazy"><figcaption>La plaque imprimée</figcaption></figure>
  <figure><img src="{{ img | append: '/ventilateur-arctic.jpg' | relative_url }}" alt="Ventilateur Arctic F8 Silent de 80 mm sur un tapis de découpe" loading="lazy"><figcaption>Un Arctic F8 Silent</figcaption></figure>
  <figure><img src="{{ img | append: '/ventilateurs-montes-arriere.jpg' | relative_url }}" alt="Deux ventilateurs vissés au dos de la plaque, câbles qui pendent" loading="lazy"><figcaption>Les deux ventilateurs vissés au dos</figcaption></figure>
  <figure><img src="{{ img | append: '/ventilateurs-montes-grille.jpg' | relative_url }}" alt="Face avant de la plaque, ventilateurs visibles derrière les grilles" loading="lazy"><figcaption>Côté grilles</figcaption></figure>
</div>

Deux ventilateurs ne suffiront pas. J'en ajouterai à d'autres endroits pour augmenter la ventilation.

## Immich, pour remplacer Google Photos

<p><a href="https://immich.app/"><img src="{{ img | append: '/immich/immich-logo.svg' | relative_url }}" alt="Logo Immich : une fleur à cinq pétales de couleur et le mot immich" style="width: 280px; max-width: 70%; border: 0;"></a></p>

[Immich](https://immich.app/) est une photothèque libre (licence AGPL-3.0) qu'on installe sur son propre serveur. Pour moi, c'est Google Photos, avec la même interface soignée et les mêmes réflexes, mais chez moi, sur ma machine.

![Montage de captures d'Immich : fil de photos, carte, visionneuse avec ses informations, et application mobile (personnes, lieux, albums, sauvegarde)]({{ img | append: '/immich/immich-interface.jpg' | relative_url }})
*L'application web et l'application mobile d'Immich. Capture : projet [Immich](https://github.com/immich-app/immich), AGPL-3.0.*

Ce qu'on y trouve :

- **une application web**, pour parcourir, rechercher et partager ses photos depuis n'importe quel navigateur ;
- **des applications Android et iOS**, qui sauvegardent automatiquement les photos du téléphone sur le serveur, comme le fait Google Photos ;
- **la reconnaissance des visages** : Immich regroupe les photos par personne, il suffit de donner un nom ;
- **la recherche intelligente** : on tape « plage », « chien » ou « gâteau d'anniversaire », et Immich trouve les photos, sans aucun mot-clé saisi à la main ;
- **la carte** de toutes les photos géolocalisées, **les albums partagés** avec la famille, et **les souvenirs** (« il y a un an ») pour redécouvrir de vieilles photos.

![Page d'une personne dans Immich : toutes ses photos regroupées par date]({{ img | append: '/immich/immich-visages.jpg' | relative_url }})
*La reconnaissance des visages : toutes les photos d'une personne, retrouvées automatiquement. Capture : [documentation Immich](https://docs.immich.app/).*

### Pourquoi c'est génial

- **Mes photos restent chez moi.** Tout le traitement, y compris l'apprentissage automatique pour les visages et la recherche, tourne sur ma machine. Rien ne part chez un GAFAM, rien ne sert à entraîner un modèle ni à cibler de la publicité.
- **Pas d'abonnement.** Plus besoin de payer chaque mois un espace de stockage qui grossit chaque année : la seule limite, c'est la taille de mes disques.
- **Pas d'enfermement.** Le code est public et le projet très actif. Si un jour il s'arrête, mes photos restent de simples fichiers sur mon disque.
- **Le confort d'une appli grand public.** C'est ce qui fait la différence avec beaucoup de logiciels auto-hébergés : toute la famille peut s'en servir sans rien connaître aux serveurs.

Pour essayer sans rien installer, il y a une **[démo en ligne](https://demo.immich.app/)**. Pour aller plus loin :

- le site : [immich.app](https://immich.app/) ;
- la documentation : [docs.immich.app](https://docs.immich.app/) ;
- le code source : [github.com/immich-app/immich](https://github.com/immich-app/immich).

## La sauvegarde en cours

En ce moment, je transfère toutes les données récupérées sur le disque de 8 To. Ensuite, je laisserai Immich tout intégrer : import, génération des miniatures, reconnaissance des visages, indexation pour la recherche. Vu la quantité de données, ça risque d'être long : je vais le laisser tourner plusieurs heures, voire plusieurs jours.

## Bilan

Je suis très content, ça avance. Les tiroirs sont en place, toutes les machines sont alimentées, et le passe-câble est enfin comme je le voulais. Surtout, les photos sont en train d'être mises à l'abri, et le disque me servira ensuite pour mes sauvegardes.

## Ce qui reste à faire

- [x] Reprendre le passe-câble : renforts pleins dans l'insert TPU, réimpression.
- [x] Ajouter la deuxième multiprise.
- [x] Installer les deux tiroirs de disque dur en haut (2U).
- [ ] Terminer le transfert des données et laisser Immich tout traiter.
- [ ] Ajouter un deuxième disque de 8 To en miroir.
- [ ] Fixer la plaque des ventilateurs à l'arrière du rack et la brancher.
- [ ] Ajouter d'autres ventilateurs pour compléter la ventilation.
- [ ] Remplacer les câbles secteur par les câbles de 50 cm.
- [ ] Choisir quoi mettre à côté des tiroirs : Raspberry Pi ou KVM.
- [ ] Choisir une solution pour les carters latéraux.
