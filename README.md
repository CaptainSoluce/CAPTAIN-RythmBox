# CAPTAIN-RythmBox

Compose des rythmes dans le navigateur : tempo, volumes séparés (général, rythme, piano), piano avec effets séparés pour la nappe et la mélodie et mode couplet / refrain, accents, muet et solo, avec import et export MIDI et CSV. Un outil gratuit de [Captain Soluce](https://www.captainsoluce.fr).

Sur le site : https://www.captainsoluce.fr/captain-rythmbox

## Pilote automatique

Le pilote bouge les boutons pendant la lecture. Deux cases, à cocher seules ou ensemble :

- **Faire évoluer la boucle** : il ajoute ou retire des voies, coupe des sons, varie les motifs et tourne les potentiomètres, puis revient vers la boucle de départ.
- **Enchaîner les boucles** : il passe progressivement d'une boucle prête à une autre, en adaptant le tempo, les voies et les réglages.

Avec les deux cases, chaque boucle évolue pendant le nombre de mesures choisi, puis l'évolution se met en pause le temps du passage et reprend sur la boucle suivante.

Un réglage touché à la main n'est plus piloté, et « Annuler » rend le rythme de départ. Ce sont des règles musicales avec une part de hasard, calculées dans le navigateur : aucun modèle d'IA, aucun envoi de données.

## Piano

- **Clavier d'une octave**, à la souris, au doigt ou au clavier de l'ordinateur, avec 8 instruments.
- **Accords magiques** : huit accords de la même gamme, sans triton, qui s'enchaînent dans n'importe quel ordre, dans 12 tonalités.
- **Piano automatique**, calé sur la boucle. « Voyage planant » évolue pendant 2 à 15 minutes, en six étapes, avec des accords longs et une mélodie inventée. Les autres jeux sont rythmés : ballade, arpège, house, disco, funk, techno, film.

Le piano n'est pas enregistré dans les fichiers CSV et MIDI.

## Boucles prêtes

161 boucles originales dans 16 styles, du dub à la musique de film.

## Transition entre les boucles

Case « Transition » cochée, une boucle choisie pendant la lecture s'installe progressivement, en 2 à 16 mesures : tempo, voies, potentiomètres et pas du séquenceur. Décochée, elle démarre directement.

## MIDI et CSV

- **CSV** : enregistre et relit le rythme avec tous ses réglages.
- **Export MIDI** : notes, tempo et force, batterie sur le canal 10 (General MIDI). Les effets ne sont pas transmis aux autres logiciels ; RythmBox retrouve tous ses réglages si le fichier n'a pas été modifié.
- **Import MIDI** : une ou deux mesures au choix, calées sur 16 pas, 20 voies au plus. Le fichier est lu dans le navigateur, sans envoi.

## Fichiers

- `index.html` : l’outil complet (style, structure et script).
- `integration-odoo.html` : le code à coller dans un bloc « Embed Code » d’Odoo.

## Mise à jour

À chaque chargement, la page du site lit `index.html` sur la branche `main` et l’affiche dans un cadre isolé. Une modification de ce fichier apparaît donc sur le site en quelques minutes, sans toucher à Odoo.

## Données

Les sons sont fabriqués par le navigateur, sans échantillon extérieur. Le code étant chargé depuis GitHub, GitHub reçoit l’adresse IP des visiteurs.

## Droits

Auteur : Vincent Pleux. © 2026 Vincent Pleux et CAPTAIN SOLUCE. Code sous licence [PolyForm Noncommercial 1.0.0](LICENSE) : vous pouvez l'utiliser, le modifier et le partager à des fins non commerciales, en conservant la mention « Required Notice » du fichier `LICENSE`. L'usage commercial demande un accord : voir [USAGE-COMMERCIAL.md](USAGE-COMMERCIAL.md).
