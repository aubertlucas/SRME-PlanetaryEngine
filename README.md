# SRME Planetary Engine

![Des tours de pierre au lever du jour, la brume entre elles](images/tours.jpg)

Une planète entière, à l'échelle 1, que l'on rejoint depuis l'orbite sans écran de chargement : on descend dans l'atmosphère, on pose le vaisseau, on en sort et on marche.

Le moteur est écrit de zéro en Rust, avec wgpu, sans Unity, Unreal ni Godot. **Odyssée** est le jeu qui le met à l'épreuve : un space opera à la première personne, seul ou avec des amis. C'est un prototype, et il avance presque chaque jour.

## Images

<table>
<tr>
<td width="50%"><img src="images/ruisseau.jpg" alt="Une cascade dans la jungle"><br>Un ruisseau dans la jungle</td>
<td width="50%"><img src="images/sous_bois.jpg" alt="Rayons de soleil dans le sous-bois"><br>Le sous-bois, au soleil bas</td>
</tr>
<tr>
<td width="50%"><img src="images/chute.jpg" alt="Une grande chute vue du ciel"><br>Une grande chute, à hauteur d'hélicoptère</td>
<td width="50%"><img src="images/baie.jpg" alt="Des pitons calcaires sur une baie"><br>Une baie et ses pitons</td>
</tr>
<tr>
<td width="50%"><img src="images/feuillus.jpg" alt="Une forêt de feuillus et ses fougères"><br>Une forêt de feuillus</td>
<td width="50%"><img src="images/savane.jpg" alt="La savane au coucher du soleil"><br>La savane au couchant</td>
</tr>
<tr>
<td width="50%"><img src="images/taiga.jpg" alt="Un versant de taïga"><br>Un versant de taïga</td>
<td width="50%"><img src="images/grotte.jpg" alt="L'entrée d'une grotte vue du dedans"><br>Le jour à l'entrée d'une grotte</td>
</tr>
<tr>
<td width="50%"><img src="images/grotte_glace.jpg" alt="Une grotte de glace"><br>Une grotte de glace</td>
<td width="50%"><img src="images/cyclone.jpg" alt="Un cyclone vu de l'orbite"><br>Un cyclone, vu de l'orbite</td>
</tr>
<tr>
<td width="50%"><img src="images/orage.jpg" alt="Un orage au-dessus d'une mer de nuages, le soir"><br>Un orage du soir, au-dessus de la mer de nuages</td>
<td width="50%"><img src="images/gorges.jpg" alt="Des gorges dans un désert, vues du ciel"><br>Des gorges dans le désert</td>
</tr>
</table>

![Une paroi de grès dans un canyon de désert](images/canyon.jpg)

![Un vaisseau blanc au-dessus de la planète](images/explorateur.jpg)

Toutes ces images sortent du jeu, sans retouche. La plupart viennent de son mode Cinéma, qui suit la lumière rayon par rayon et prend son temps pour chaque image. En jouant, le rendu est moins fin.

## Ce qui marche aujourd'hui

- **De l'orbite au sol, d'une traite.** Le relief, les fleuves, les côtes et les forêts vus de l'espace sont ceux où l'on se pose.
- **À pied tout de suite, si l'on préfère.** On choisit un lieu, on y apparaît, et un vaisseau vient se poser devant soi quand il y a la place.
- **Des milieux différents** : jungle, savane, forêts, taïga, toundra, déserts, montagnes, glaciers, canyons, grottes, falaises de bord de mer, deltas.
- **Une météo commune.** Nuages en volume, orages, cyclones, pluie, neige. Tous les joueurs voient le même ciel, et l'hôte peut le commander.
- **Des vaisseaux à plusieurs sièges**, avec une vraie mécanique de vol, qui se cassent selon le choc. Lancés dans une forêt, ils brisent les arbres au passage. Tous les joueurs voient la même épave, au même endroit.
- **Du feu** qui gagne l'herbe sèche, que le vent pousse et qu'une rivière arrête.
- **Le jeu à plusieurs**, sur le même réseau ou par Internet.

## Ce qui ne va pas encore

- De près, certaines plantes et certains sols trahissent encore l'image de synthèse.
- Des feuillages remuent encore un peu quand on marche, surtout dans la taïga et la savane.
- Les orages et les feux tout proches coûtent cher en fluidité.
- Pas encore de combat, de missions ni de personnages à rencontrer.

## Jouer

Le téléchargement est dans les [versions publiées](../../releases) : prenez seulement `Odyssee.exe`. Ce lanceur installe le jeu, puis le tient à jour.

Le jeu est en essai privé. Le lanceur demande un code d'accès, donné par l'auteur.

Il faut Windows 10 ou 11 en 64 bits, un processeur avec AVX2 et une carte graphique compatible DirectX 12 ou Vulkan. Le jeu est mis au point sur une GeForce RTX 3060 Ti, en 1920 x 1080.

## Code et droits

Ce dépôt présente le projet et sert à le distribuer. Le code source n'est pas publié. Tous droits réservés sur le jeu, le moteur et les images.

Les bibliothèques libres utilisées et leurs licences sont dans [LICENCES_BIBLIOTHEQUES.txt](LICENCES_BIBLIOTHEQUES.txt).

---

**In English.** A home-made planetary engine written in Rust: one full-scale planet, from orbit to walking on the ground, with no loading screen. *Odyssée* is the first-person space game built on it. Early prototype, in private testing. All pictures come from the game, most of them from its offline Cinema mode.
