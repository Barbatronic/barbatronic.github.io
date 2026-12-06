---
published: true
title: "Mon homelab (enfin) dans un mini-rack 10 pouces"
date: 2026-12-06 19:00:00 +0100
description: "Je récupère six mini-PC qui partaient à la benne, mon NAS lâche au moment où je commence à les installer, et je monte un rack 10 pouces en profilé 2020 pour ranger tout ça."
tags: [homelab, impression-3d, auto-hebergement]
project: mini-rack-homelab
image: "/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg"
image_caption: "Le cadre en profilé 2020 et ses poignées imprimées"
---

J'avais envie de monter un homelab depuis cet été. J'avais fait quelques essais sur mon PC fixe et j'avais déjà une idée de la façon de répartir les choses sur deux PC.

J'ai ensuite récupéré six mini-PC HP ProDesk G4 qui partaient à la benne. J'ai commencé à les installer, et c'est à ce moment-là, fin novembre, que mon NAS Synology a lâché. C'était un DS214 de 2014 avec un seul disque de 3 To, sans redondance. J'ai d'abord eu une alerte sur la partition système, puis le volume est tombé en panne avec des secteurs défectueux. Sur ce disque, j'avais les photos de famille, les photos de mes années de lycée et d'école d'ingé, celles de mes projets à la Machinerie et de ma chaîne YouTube Barbatronic, et les rushes de la Coupe de robotique.

J'ai pu copier presque toutes les photos avant d'éteindre le NAS. Il me manque sept fichiers. Sept sur l'ensemble, c'est peu, mais ça m'a poussé à faire le tour de mes disques pour voir ce que je perdrais si un autre lâchait.

## Ce qui tournait chez moi

En faisant le tour, j'ai compté environ 5,6 To entre le NAS en panne, un vieux disque USB LaCie de 4 To formaté pour Mac, Google Photos, Google Drive et mon PC fixe.

Les serveurs Minecraft et Valheim de la famille tournaient sur mon PC fixe, tout comme [CollectIO](/projets/collect-io/), qui me sert à cataloguer mes films et mes BD. Il fallait donc que je laisse mon PC allumé pour que tout le monde puisse jouer ou consulter la collection. Et la sauvegarde de CollectIO était sur le même disque que sa base. Home Assistant tournait encore sur une autre machine. À force d'avoir des bouts un peu partout, ça devenait difficile de s'y retrouver.

Je voulais que les services tournent sur des machines dédiées que je puisse laisser allumées indépendamment de mon PC. Pour les données, je voulais regrouper le stockage sur des disques NAS avec la possibilité de les mettre en miroir, et avoir une copie des photos chez moi tout en gardant Google Photos comme copie hors site.

Je voulais aussi noter comment j'avais installé chaque service et les pièges que j'avais rencontrés, histoire de pouvoir refaire une installation ou réparer quelque chose sans devoir tout redécouvrir. Et tant qu'à faire, autant ranger les machines et les câbles dans un ensemble que je puisse poser dans un coin.

## Une machine par rôle

Les six machines que j'ai récupérées sont des HP ProDesk 405 G4 Desktop Mini de 177 × 175 × 34 mm. Je pensais partir sur deux PC, mais comme j'en avais six sous la main, j'en ai mis quatre en service. J'en ai un pour les applications, un pour les jeux, un pour les photos et le stockage, et un pour Home Assistant. Si une machine tombe en panne, les autres continuent de tourner. Et si je casse quelque chose en bidouillant les applications, la famille peut continuer à jouer.

<div class="duo"><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/serveurs-empiles.jpg' | relative_url }}" alt="Quatre mini-PC HP empilés sous un switch Netgear, chacun étiqueté avec son nom" loading="lazy"><figcaption>Les quatre ProDesk et le switch</figcaption></figure><figure><div class="schema"><svg viewBox="0 0 360 316" role="img" aria-label="Une machine par rôle, reliées au switch"><rect class="b-ink" x="10" y="8" width="340" height="36"/><text class="t-b t-i" x="180" y="31" text-anchor="middle">SWITCH NETGEAR GS308E</text><line class="w" x1="26" y1="44" x2="26" y2="272"/><line class="w" x1="26" y1="86" x2="50" y2="86"/><rect class="b" x="50" y="62" width="300" height="48"/><text class="t-b" x="64" y="83" text-anchor="start">SRV-JEUX</text><text class="t-s t-m" x="64" y="100" text-anchor="start">Minecraft, Valheim</text><line class="w" x1="26" y1="148" x2="50" y2="148"/><rect class="b" x="50" y="124" width="300" height="48"/><text class="t-b" x="64" y="145" text-anchor="start">HOME ASSISTANT</text><text class="t-s t-m" x="64" y="162" text-anchor="start">domotique</text><line class="w" x1="26" y1="210" x2="50" y2="210"/><rect class="b" x="50" y="186" width="300" height="48"/><text class="t-b" x="64" y="207" text-anchor="start">SRV-PHOTOS</text><text class="t-s t-m" x="64" y="224" text-anchor="start">Immich, stockage ZFS</text><line class="w" x1="26" y1="272" x2="50" y2="272"/><rect class="b" x="50" y="248" width="300" height="48"/><text class="t-b" x="64" y="269" text-anchor="start">SRV-APPS</text><text class="t-s t-m" x="64" y="286" text-anchor="start">Coolify, Homarr, supervision</text></svg></div><figcaption>Un rôle par machine</figcaption></figure></div>

Pour le stockage, je suis parti sur un boîtier USB deux baies branché au serveur photos, avec un WD Red Plus de 8 To et ZFS. Je commence avec un seul disque et j'ajouterai le deuxième plus tard pour passer en miroir sans avoir à tout recréer.

## Pourquoi un rack 10 pouces ?

Mettez quatre mini-PC sur une étagère avec un switch, les alimentations et les câbles, et ça fait vite un paquet de fils. Un rack 10 pouces fait 254 mm de large, ce qui suffit pour mettre un mini-PC ou un petit switch par unité, tout en restant assez compact pour tenir sur un meuble.

<div class="duo"><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cables-avant.jpg' | relative_url }}" alt="Blocs d'alimentation, câbles réseau et multiprises emmêlés sur l'établi" loading="lazy"><figcaption>Chez moi, avant le rack</figcaption></figure><figure><img src="{{ '/assets/img/projets/mini-rack-homelab/rack-alban-petit.jpg' | relative_url }}" alt="Rack 10 pouces d'Alban Petit, terminé, vu de côté avec ses panneaux transparents" loading="lazy"><figcaption>Le rack d'Alban, rangé. Photo : <a href="https://albanpetit.com/fr/post/rack-10inch/">Alban Petit</a></figcaption></figure></div>

C'est mon ami et collègue Alban Petit qui m'a donné l'idée. Il a fait son rack en profilé 2020, l'a [documenté sur son site](https://albanpetit.com/fr/post/rack-10inch/) et a mis ses fichiers sur [GitHub](https://github.com/albanpetit/homelab). J'ai repris les dimensions de son cadre pour qu'on puisse s'échanger des pièces, ainsi que ses fichiers pour les supports de la multiprise. Pour le reste, j'ai fait avec le matériel que j'avais sous la main.

J'aurais pu acheter un rack 10 pouces, mais j'utilise déjà du profilé 2020 un peu partout dans mes machines et mes robots. La profondeur n'étant pas normalisée, j'ai gardé les 310 mm du rack d'Alban. En le fabriquant moi-même, je peux aussi imprimer les façades et les supports à la forme de chaque appareil. Et ça me donne de quoi mettre [VibeCAD](/projets/vibecad/) à l'épreuve, puisque j'y ai dessiné tout le rack.

Sur un montant de rack classique, les trous sont déjà percés. Sur le profilé, je fixe les équipements avec des écrous M5 que je glisse dans la rainure avant. Pour que les écrous tombent pile aux hauteurs normalisées, j'empile des cales imprimées entre eux. J'ai aussi écarté un peu les vis, avec un entraxe de 242 mm au lieu des 236,5 mm de la norme, pour garder les mêmes 222 mm de passage intérieur que sur le rack d'Alban. Du coup, je fais mes propres façades avec un petit outil qui place les trous au bon endroit.

![Le mini-rack 10U dans VibeCAD]({{ '/assets/img/projets/mini-rack-homelab/cover.png' | relative_url }})
*Le rack dans VibeCAD. [Ouvrir le modèle dans VibeCAD](https://barbatronic.fr/VibeCAD/?open=https://github.com/Barbatronic/mini-rack-homelab/blob/main/mcad/mini-rack-homelab.vibecad), directement dans le navigateur.*

## Où j'en suis

Les quatre serveurs tournent et je peux les surveiller depuis le même tableau de bord. J'ai coupé les profilés et assemblé le cadre avec ses pieds et ses poignées imprimés. La première façade, celle du switch, est prête à imprimer. Pour les panneaux latéraux, je n'ai pas encore choisi, mais le système aimanté d'Alban me tente bien.

Il me reste à mettre le stockage en service, à récupérer ce qui reste sur le disque du NAS et à importer toutes les photos.

<div class="gallery">
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/coupe-profiles.jpg' | relative_url }}" alt="Profilé 2020 sur une scie à onglet" loading="lazy"><figcaption>Coupe des profilés</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-pieds.jpg' | relative_url }}" alt="Cadre en profilé retourné, pieds imprimés aux coins" loading="lazy"><figcaption>Le cadre retourné, pieds vers le haut</figcaption></figure>
  <figure><img src="{{ '/assets/img/projets/mini-rack-homelab/cadre-poignees.jpg' | relative_url }}" alt="Poignée rouge imprimée sur le haut du cadre" loading="lazy"><figcaption>Les poignées</figcaption></figure>
</div>

Je note au fur et à mesure comment je fabrique le rack et comment j'installe l'infrastructure et ses outils sur la [page du projet](/projets/mini-rack-homelab/). Les fichiers de CAO sont sur [GitHub](https://github.com/Barbatronic/mini-rack-homelab).
