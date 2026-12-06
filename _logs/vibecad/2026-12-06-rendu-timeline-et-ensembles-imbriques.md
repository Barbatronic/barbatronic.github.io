---
published: true
title: "Atelier Rendu, animation par images clés et ensembles imbriqués"
date: 2026-12-06
project: vibecad
description: "Un atelier Rendu pour les images et les vidéos, une timeline par images clés pour les scénarios de mouvement, des ensembles imbriqués avec pièce fixe au choix, des cannelures de servo imprimables, un menu Importer unique et des liens d'ouverture de projet. Plus des assemblages et une découpe laser nettement plus rapides."
image: "/assets/img/projets/vibecad/2026-12-06-rendu-timeline-et-ensembles-imbriques/nimbot-rendu.jpg"
session: ""
state: "en cours"
next_step: "Mettre à jour la documentation : Rendu, timeline, ensembles imbriqués, menu Importer, lien d'ouverture."
---

{% assign img = '/assets/img/projets/vibecad/2026-12-06-rendu-timeline-et-ensembles-imbriques' %}

## Objectif

Faire le tour de ce qui a changé dans [VibeCAD](https://barbatronic.fr/VibeCAD/) depuis l'article [VibeCAD, un mois plus tard]({% post_url 2026-11-22-vibecad-un-mois-plus-tard %}) : beaucoup de mise en scène (images, vidéos, animation), de l'assemblage, et un gros travail sur les performances. Les captures sont faites sur Nimbot, le petit robot compagnon qui me sert de banc d'essai, et sur mon mini-rack homelab.

## Atelier Rendu

- **Un nouveau style d'affichage « Rendu »** : éclairage de studio, ombres douces, occlusion ambiante, vrais reflets sur les métaux. Les arêtes sont masquées.
- **Un atelier Rendu** pour régler la scène :
  - lumière principale orientée sur un plan vu de dessus (azimut, hauteur), intensité, douceur des ombres ;
  - reflets, exposition, occlusion ambiante ;
  - sol : aucun, ombre seule ou sol coloré ;
  - fond : vue, couleur unie ou dégradé.
- **Export PNG** de 720p à 4K, en carré ou en vertical, cadré sur les pièces ou sur la vue. Ni grille ni axes dans l'image.
- Les réglages sont enregistrés dans le projet.

![L'atelier Rendu sur Nimbot : sujet, lumière orientée sur le disque, ambiance, sol et fond]({{ img | append: '/atelier-rendu.jpg' | relative_url }})
*L'atelier Rendu : on oriente la lumière sur le disque, l'ombre portée suit dans la vue.*

![Nimbot en rendu studio, avec son ombre portée sur un fond en dégradé]({{ img | append: '/nimbot-rendu.jpg' | relative_url }})
*L'image exportée en PNG depuis l'atelier Rendu.*

## Animation des scénarios de mouvement

- **Une timeline par images clés** sous la vue 3D : une piste par liaison pilotante, des clés (instant → valeur) avec transition douce ou linéaire, lecture en boucle, déplacement au curseur. Les relevés des capteurs s'affichent en courbes, et les plages bloquées sont marquées sur la règle.
- Une fois qu'une liaison a des clés, son curseur pose une clé à la position de lecture. Espace lance ou arrête la lecture.
- Les poses sont précalculées en arrière-plan : la lecture reste fluide même sur un mécanisme lourd.
![Timeline du scénario « Regard » : deux pistes de clés pour les liaisons de la tête de Nimbot]({{ img | append: '/timeline-scenario.jpg' | relative_url }})
*Le scénario « Regard » : une piste par liaison pilotante, la tête suit la position de lecture.*

- **Export vidéo MP4** : taille de 720p à 4K, 30 ou 60 images/s, nombre de passages, caméra fixe ou tour complet, éclairage studio ou de la vue. L'export se fait image par image, donc la vidéo est fluide quelle que soit la machine.

<video controls preload="metadata" playsinline width="100%">
  <source src="{{ img | append: '/nimbot-regard.mp4' | relative_url }}" type="video/mp4">
  Votre navigateur ne sait pas lire cette vidéo.
</video>
*La vidéo exportée telle quelle depuis la timeline : deux passages du scénario, en éclairage studio.*

## Assemblage

- **Ensembles imbriqués** : un ensemble peut être placé dans un autre, par le menu (« Mettre dans », « Sortir de l'ensemble ») ou par glisser-déposer. La liste des pièces s'indente par niveau, et la barre de niveau de l'assemblage affiche le chemin complet, chaque niveau étant cliquable.

![Mini-rack homelab dans VibeCAD : l'ensemble Cadre contient CadreFacade, qui contient EnsembleLargeur]({{ img | append: '/ensembles-imbriques.jpg' | relative_url }})
*Le cadre de mon mini-rack homelab : trois niveaux d'ensembles (Cadre › CadreFacade › EnsembleLargeur), chacun avec ses propres liaisons.*
- **Choix de la pièce fixe** : « Rendre fixe » ou « Ne plus fixer » dans le panneau d'une pièce. Jusqu'ici, c'était toujours la première insérée. La main, le manipulateur et la vue éclatée suivent.
- « Retourner la pièce mobile » remonte en tête du panneau de liaison.

## Modélisation

- **Décalage de départ** pour les extrusions et les poches : le volume part d'un plan parallèle à l'esquisse, décalé d'une distance positive ou négative. Le réglage se trouve dans « Réglages avancés », comme l'angle de départ de la révolution, qui y a été déplacé.
- **Cannelure servo** (secteur Générer) : creuse la cannelure femelle d'un axe de servo et son trou de vis, pour imprimer un palonnier ou un bras qui s'emboîte directement. On clique sur une arête ronde (bossage ou bord de trou), le sens se déduit seul. Préréglages MG90S (21 dents, cotes relevées sur un bras imprimé qui s'ajuste) et 25 dents pour la classe MG996R, toutes les cotes restant modifiables.
- **Bibliothèque** : une collection « Profilés 20 × 20 » avec un connecteur d'angle 3 voies imprimable.

## Imports et partage

- **Un menu Importer** à côté du « + » de la liste des pièces regroupe tous les imports : composant de bibliothèque, projet, fichier STEP ou STL, carte KiCad. Le menu Fichier n'en contient plus aucun.

![Menu Importer de la liste des pièces : composant, projet, STEP ou STL, carte KiCad]({{ img | append: '/menu-importer.jpg' | relative_url }})
*Le menu Importer, à côté du « + » de la liste des pièces.*
- **Importer un projet** n'exige plus d'assemblage : un projet d'une seule pièce arrive comme une pièce simple, un projet de plusieurs pièces devient un ensemble à son nom.
- **Lien d'ouverture** (menu Fichier) : on colle l'adresse d'un fichier `.vibecad` (dépôt GitHub public ou toute adresse https) et VibeCAD donne un lien qui ouvre directement le projet, ainsi qu'une ligne prête à coller dans un README. Le projet ouvert par lien n'écrase pas une copie déjà présente dans le navigateur.

## Fabrication

- **Les lignes de couche** suivent maintenant l'orientation de la pièce sur le plateau, et non plus son axe Z propre : une plaque posée sur la tranche montre ses couches dans le bon sens.
- **La pièce se pose sur la face cliquée**, et non plus parfois sur la face opposée (cas fréquent en tôlerie et sur les pièces symétrisées). Pour un ancien projet, il suffit de choisir la face à nouveau.

## Performances

Côté découpe laser, ces gains viennent de Moumoute (voir plus bas).

- **Assemblages** : les placements sont mis en cache. Sur un châssis à 3 niveaux et 32 liaisons planes, un clic dans l'assemblage passe de 1,9 s à 0,4 s.
- **Sélection** : surligner une pièce passe d'environ 400 ms à 19 ms sur un assemblage de 21 pièces.
- **Découpe laser** : « Optimiser » figeait l'onglet plusieurs minutes sur des pièces très ajourées. Sur une tour Eiffel en dentelle (112 trous), l'imbrication passe de 19,6 s à 1,3 s, avec exactement le même placement, et l'annulation d'une action laser ne refait plus le calcul.

## Corrections

- La molette ne modifie plus un champ numérique survolé en faisant défiler un panneau : seulement le champ en cours d'édition.
- Les flèches et la molette descendent jusqu'à zéro et aux valeurs négatives quand le champ le permet.
- Un caractère tapé juste après l'insertion d'un nom de paramètre n'est plus perdu.
- Un composant de bibliothèque inséré depuis l'assemblage n'apparaît plus en double.
- Après une mise en ligne, un écran qui ne se charge plus propose « Nouvelle version disponible — Mettre à jour » au lieu de rester vide.
- Un projet dont l'ouverture reste bloquée propose de recharger la page au bout de 30 s.

## Merci Moumoute

Pour la première fois, VibeCAD a reçu des contributions extérieures : un grand merci à **Moumoute** ([M0um0utte](https://github.com/M0um0utte) sur GitHub) pour ses pull requests, dont trois sont déjà fusionnées :

- [#2](https://github.com/Barbatronic/VibeCAD/pull/2) : l'imbrication laser par rangées, qui fait passer la tour Eiffel en dentelle de 19,6 s à 1,3 s ;
- [#4](https://github.com/Barbatronic/VibeCAD/pull/4) : la disposition laser gardée en mémoire, qui supprime le gel à l'annulation ;
- [#1](https://github.com/Barbatronic/VibeCAD/pull/1) : la vérification d'architecture qui plantait sous Windows.

Les suivantes sont en cours de relecture.
