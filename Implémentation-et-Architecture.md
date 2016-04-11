# Implémentation et Architecture

## Diagramme de classe de base
[(Ctrl+Click) Modele de base de l'architecture logicielle d'un jeu video](http://khayyam.developpez.com/articles/cpp/jeux/architecture/images/diagramme.png)

[Article dont est tiré l'image ci dessus, a lire](http://khayyam.developpez.com/articles/cpp/jeux/architecture/?page=page_1)

### Donc 3 entités distinctes :

- Un moteur graphique

[On "jerky" motion, probleme de la version pre-developpement](http://higherorderfun.com/blog/2012/05/20/the-guide-to-implementing-2d-platformers/)

[www.sdltutorials.com](http://www.sdltutorials.com/sdl-maps)


- Un moteur "de jeu"
- Un moteur son
- Un moteur physique (le gros du calcul mathématique/algorithmie pure et dur : mouvement, gravité, lumière (si dynamique).