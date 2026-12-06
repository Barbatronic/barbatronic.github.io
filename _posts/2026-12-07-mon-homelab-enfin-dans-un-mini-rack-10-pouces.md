---
published: true
title: "Mon homelab (enfin) dans un mini-rack 10 pouces"
date: 2026-12-07 08:00:00 +0100
description: "Une idée qui trottait depuis l'été, six mini-PC sauvés de la benne et un NAS qui lâche au même moment : mon homelab prend forme, dans un rack 10 pouces en profilé 2020."
tags: [homelab, impression-3d, auto-hebergement]
project: mini-rack-homelab
image: "/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg"
image_caption: "Le cadre en profilé 2020 et ses poignées imprimées"
---

Le homelab me trotte dans la tête depuis cet été. J'avais commencé à faire des essais sur mon PC fixe, et j'avais déjà une architecture en tête, qui devait tourner sur deux PC.

Puis j'ai pu récupérer six mini-PC HP ProDesk G4 qui partaient à la benne. Avec ces machines sous la main, je pouvais enfin passer des essais à quelque chose de concret. J'ai commencé à les installer.

Et au même moment, pas de bol : fin novembre, mon NAS Synology a lâché. Un DS214 de 2014, un seul disque de 3 To, sans redondance : d'abord une alerte sur la partition système, puis le volume en panne et des secteurs défectueux. Dessus, les photos de famille et des téraoctets de rushes vidéo du makerspace et de la Coupe de robotique.

J'ai pu copier presque toutes les photos avant d'éteindre la machine. Il manque sept fichiers. Ce n'est pas grand-chose, mais ça suffit pour se poser la question : où sont mes données, et qu'est-ce qui se passe si ce disque-là meurt aussi ?

## Un état des lieux pas brillant

En faisant l'inventaire, j'ai trouvé environ 5,6 To répartis sur :

- le NAS en panne ;
- un vieux disque USB LaCie de 4 To, formaté pour Mac ;
- Google Photos et Google Drive ;
- le PC fixe.

Et côté services, ce n'était pas mieux. Les serveurs de jeux de la famille (Minecraft, Valheim) tournaient sur mon PC fixe. [CollectIO](/projets/collect-io/), le catalogue de ma collection de films et de BD, aussi. Il fallait que le PC soit allumé pour que tout le monde puisse jouer ou consulter la collection, et la sauvegarde de CollectIO restait sur le même disque que sa base. Home Assistant vivait sur une autre machine encore.

Rien de dramatique pris un par un. Mais tout ensemble, c'est fragile, et c'est difficile à suivre.

## Ce que je voulais

- **Des machines dédiées**, toujours allumées, qui ne dépendent pas de mon poste de travail.
- **Une copie des photos chez moi**, en plus de Google Photos, que je garde en parallèle comme copie hors site.
- **Un stockage central** avec de vrais disques NAS, qui pourra passer en miroir.
- **Tout documenté** : chaque installation, chaque piège rencontré, pour pouvoir refaire ou réparer sans tout redécouvrir.
- **Un ensemble rangé** : quelque chose qu'on peut poser dans un coin, qui ne ressemble pas à un tas de boîtiers et de câbles.

## Une machine par rôle

Les six machines récupérées sont des HP ProDesk 405 G4 Desktop Mini : 177 × 175 × 34 mm. Au lieu de tout faire tourner sur deux PC, comme prévu au départ, j'en ai mis quatre en service, une par rôle. Un pour les applications, un pour les jeux, un pour les photos et le stockage, un pour Home Assistant. Si l'un tombe, les autres continuent. Si je casse quelque chose en bidouillant les applications, les serveurs de jeux ne sont pas touchés.

<div class="duo"><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/serveurs-empiles.jpg' | relative_url }}" alt="Quatre mini-PC HP empilés sous un switch Netgear, chacun étiqueté avec son nom" loading="lazy"><figcaption>Les quatre ProDesk et le switch</figcaption></figure><figure><div class="schema"><svg viewBox="0 0 360 316" role="img" aria-label="Une machine par rôle, reliées au switch"><rect class="b-ink" x="10" y="8" width="340" height="36"/><text class="t-b t-i" x="180" y="31" text-anchor="middle">SWITCH NETGEAR GS308E</text><line class="w" x1="26" y1="44" x2="26" y2="272"/><line class="w" x1="26" y1="86" x2="50" y2="86"/><rect class="b" x="50" y="62" width="300" height="48"/><text class="t-b" x="64" y="83" text-anchor="start">SRV-JEUX</text><text class="t-s t-m" x="64" y="100" text-anchor="start">Minecraft, Valheim</text><line class="w" x1="26" y1="148" x2="50" y2="148"/><rect class="b" x="50" y="124" width="300" height="48"/><text class="t-b" x="64" y="145" text-anchor="start">HOME ASSISTANT</text><text class="t-s t-m" x="64" y="162" text-anchor="start">domotique</text><line class="w" x1="26" y1="210" x2="50" y2="210"/><rect class="b" x="50" y="186" width="300" height="48"/><text class="t-b" x="64" y="207" text-anchor="start">SRV-PHOTOS</text><text class="t-s t-m" x="64" y="224" text-anchor="start">Immich, stockage ZFS</text><line class="w" x1="26" y1="272" x2="50" y2="272"/><rect class="b" x="50" y="248" width="300" height="48"/><text class="t-b" x="64" y="269" text-anchor="start">SRV-APPS</text><text class="t-s t-m" x="64" y="286" text-anchor="start">Coolify, Homarr, supervision</text></svg></div><figcaption>Un rôle par machine</figcaption></figure></div>

Pour le stockage, pas de nouveau NAS du commerce : un boîtier USB deux baies branché sur le serveur photos, un disque WD Red Plus de 8 To pour commencer, et ZFS. Le second disque viendra plus tard, pour passer en miroir sans rien recréer.

## Pourquoi un rack 10 pouces

Quatre mini-PC, un switch, des alimentations et des câbles, posés sur une étagère, ça devient vite un nid de fils.

<div class="duo"><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cables-avant.jpg' | relative_url }}" alt="Blocs d'alimentation, câbles réseau et multiprises emmêlés sur l'établi" loading="lazy"><figcaption>Chez moi, avant le rack</figcaption></figure><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/rack-alban-petit.jpg' | relative_url }}" alt="Rack 10 pouces d'Alban Petit, terminé, vu de côté avec ses panneaux transparents" loading="lazy"><figcaption>Le rack d'Alban, rangé. Photo : <a href="https://albanpetit.com/fr/post/rack-10inch/">Alban Petit</a></figcaption></figure></div>
 Le rack 10 pouces est le bon format pour ce genre de matériel : 254 mm de large, assez pour un mini-PC ou un petit switch par unité, assez petit pour tenir sur un meuble.

L'idée vient de mon collègue et ami Alban Petit, qui a fabriqué le sien en profilé 2020 et l'a [documenté sur son site](https://albanpetit.com/fr/post/rack-10inch/), avec ses fichiers sur [GitHub](https://github.com/albanpetit/homelab). Je m'en suis largement inspiré. J'ai repris les mêmes dimensions de cadre, pour qu'on puisse s'échanger nos pièces, et ses fichiers pour les supports de la multiprise. Pour le reste, je me suis adapté au matériel que j'avais sous la main.

Il y a des racks 10 pouces dans le commerce, mais j'ai voulu le fabriquer :

- **le profilé 2020**, je le connais bien, il est partout dans mes machines et mes robots ;
- **la profondeur n'est pas normalisée** : j'ai pris la même que sur le rack d'Alban (310 mm), comme le reste du cadre ;
- **les façades et les supports**, je les imprime, à la forme exacte de chaque appareil ;
- et c'est un bon terrain d'essai pour [VibeCAD](/projets/vibecad/), qui me sert à dessiner les pièces.

La difficulté, c'est que le profilé 2020 n'est pas un montant de rack percé. Les équipements se fixent dans la rainure avant, avec des écrous à glisser M5, et ces écrous doivent tomber pile aux hauteurs normalisées. La solution retenue : des cales imprimées qui s'empilent entre les écrous. Il a aussi fallu choisir un entraxe de vis un peu plus large que la norme (242 mm au lieu de 236,5) pour garder un passage intérieur de 222 mm, le même que sur le rack d'Alban. Mes façades sont donc faites maison, générées par un petit outil qui place les trous au bon endroit.

Tout le rack est dessiné dans [VibeCAD](/projets/vibecad/).

![Le mini-rack 10U dans VibeCAD]({{ '/assets/img/projets/mini-rack-homelab/cover.png' | relative_url }})
*Le rack dans VibeCAD. [Ouvrir le modèle dans VibeCAD](https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad), directement dans le navigateur.*

## Et maintenant

Les quatre serveurs tournent, supervisés et réunis dans un tableau de bord. Le cadre est coupé et assemblé, avec ses pieds et ses poignées imprimés, et la première façade (celle du switch) est prête à imprimer. Je n'ai pas encore choisi les panneaux latéraux ; le système aimanté d'Alban me tente bien. Il reste aussi à mettre le stockage en service, à récupérer ce qui reste sur le disque du NAS, et à importer toutes les photos.

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/coupe-profiles.jpg' | relative_url }}" alt="Profilé 2020 sur une scie à onglet" loading="lazy"><figcaption>Coupe des profilés</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-pieds.jpg' | relative_url }}" alt="Cadre en profilé retourné, pieds imprimés aux coins" loading="lazy"><figcaption>Le cadre sur ses pieds</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg' | relative_url }}" alt="Poignée rouge imprimée sur le haut du cadre" loading="lazy"><figcaption>Les poignées</figcaption></figure>
</div>

Je documente tout dans la [page du projet](/projets/mini-rack-homelab/) : le rack et sa fabrication d'un côté, l'infrastructure et ses outils de l'autre. Les fichiers de CAO sont sur [GitHub](https://github.com/Barbatronic/mini-rack-homelab).
