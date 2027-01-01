# Le Cri des Profondeurs

Un jeu d'action en 3D à la première personne, dans le navigateur. Tu descends dans un donjon, tu bats les monstres salle après salle, et tu deviens plus fort à chaque partie.

**Jouer : https://lecridesprofondeurs.web.app**

Il n'y a rien à installer. Le jeu est prévu pour Chrome, sur ordinateur ou sur téléphone. Le premier chargement peut être un peu long, car le jeu pèse environ 14 Mo.

## Le but

- Un étage compte 100 salles, reliées par un seul chemin.
- Les grilles d'une salle s'ouvrent quand tous ses monstres sont morts.
- Avec les pièces gagnées, tu achètes des améliorations chez les vendeurs.
- Si tu meurs, tu perds ta partie, tes pièces et tes achats, mais tu gardes tes **âmes**.
- Au campement, les âmes servent à acheter des bonus permanents pour ta classe.

En chemin, tu trouveras des salles sombres, une zone de glace, des coffres (parfois piégés) et un passage secret.

## Les deux modes

- **Mode Humain** : tu explores le donjon et tu affrontes ses boss.
- **Mode Monstre** : tu construis ton propre donjon, tu y places tes monstres, et le boss final, c'est toi. Tes amis peuvent le visiter.

## Les classes

| Classe | Comment l'avoir |
| --- | --- |
| Guerrier | Dès le début |
| Archer | Dès le début |
| Barbare | Dès le début |
| Alchimiste | Dès le début |
| Faucheur | Battre 3 fois le même boss |
| Invocateur des eaux | Battre le Poulpe des Abysses |
| Assassin de cristal | Battre le Hurleur |
| Horloger du temps | Prendre les 7 récompenses du jour |
| Bâtisseur | Construire un donjon d'au moins 3 salles, puis l'explorer jusqu'au boss |
| Cloneur | Ajouter un ami |

Chaque classe a son arme à améliorer, ses pouvoirs, son talent et ses arbres d'améliorations.

Dans un arbre, chaque branche commence par une case, puis se sépare en plusieurs chemins : à toi de choisir. Les armes gardent une seule ligne.

## Les récompenses du jour

Au campement, tu peux prendre un cadeau par jour pendant 7 jours : 10, 20, 30, 40, 50 puis 60 âmes, et la classe Horloger du temps le septième jour. Si tu rates un jour, tu ne perds rien.

## Les quêtes

- Trois petites quêtes changent chaque jour et rapportent quelques âmes.
- Trois quêtes restent jusqu'à ce que tu les réussisses. Elles débloquent le Faucheur, le Bâtisseur et le Cloneur.

## Les amis

Dans la page Amis du campement, copie ton lien et envoie-le. Ton ami t'ajoute en l'ouvrant, et peut explorer ton donjon. Si tu changes ton donjon, renvoie le lien. Tu peux aussi offrir des âmes à un ami avec un lien cadeau.

## Les boss

- Le Roi des Rats
- Le Loup des Os
- Le Slime Royal
- La Reine Sangsue
- Le Colosse de Givre
- Le Poulpe des Abysses
- Le Hurleur, un boss secret

## Les commandes

### Sur ordinateur

| Action | Touche |
| --- | --- |
| Bouger | ZQSD ou les flèches |
| Regarder et viser | Souris |
| Frapper | Clic ou J |
| Pouvoir de l'arme | Clic droit ou F |
| Talent de la classe | R |
| Sauter (coûte du souffle) | Espace |
| Esquiver | Maj |
| Sprinter | Rester sur Maj, ou deux fois Z |
| Ouvrir la carte | M ou clic sur la carte |
| Parler au vendeur | E |

### Sur téléphone

| Action | Geste |
| --- | --- |
| Bouger | Glisser à gauche de l'écran |
| Sprinter | Glisser plus loin à gauche |
| Regarder autour | Glisser à droite de l'écran |
| Frapper, esquiver, sauter, pouvoir, talent | Boutons ronds |

## Les sauvegardes

La progression est gardée dans ton navigateur. Elle ne passe pas d'un appareil à l'autre, et elle disparaît si tu effaces les données du site.

## Les fichiers

- `jeu.html` : le jeu complet, dans un seul fichier. Pour jouer sans le site, télécharge-le et ouvre-le dans Chrome.
- `jeu-test.html` : une copie pour faire des essais, avec ses propres sauvegardes.
- `modeles/` : les modèles 3D.
- `textures/` : les textures.

Le jeu est écrit en JavaScript, avec WebGL2 pour la 3D, sans moteur de jeu.

## Crédits

Modèles 3D trouvés sur [OpenGameArt.org](https://opengameart.org) et modifiés pour le jeu :

- Araignée : GuieA_7 (CC BY-SA 4.0)
- Zombie : dogchicken (CC BY 3.0)
- Ver : Anthony Myers (CC BY-SA 3.0)
- Mimic : Arrangemonk (CC BY 4.0)
- Squelette : ScoutingNinja et sandsound (CC0)
- Rat et golem : CDmir (CC0)

Textures : [Poly Haven](https://polyhaven.com) (CC0).

Polices : Grenze et Grenze Gotisch (Google Fonts).
