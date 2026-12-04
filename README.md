# **Racing\_game**



**Membre :** IKHLEF Anis \_ HERAZ Walid \_ GUERDA Walid







## Installation



1\. Cloner le dépôt :

&#x20;  git clone https://github.com/sina-sina28/Racing\_game

&#x20;  cd Racing\_game

2\. Installer les dépendances :

&#x20;  pip install -r requirements.txt





## Lancement



&#x20;  python main.py

## 



## Organisation du code (MVC)



[Voir le diagramme de classes UML du projet](docs/diagramme_classes.png)



\- model/ : données et règles du jeu (voiture, circuit, cases)

\- view/ : affichage avec pygame

\- controller/ : clavier et boucle de jeu

\- constants.py : constantes partagées

\- main.py : point d'entrée du jeu







## Commandes

\- Joueur 1 : Z avancer, S reculer, Q gauche, D droite, Espace objet

\- Joueur 2 : flèches, Entrée objet

## 

## 

## Répartition du travail

### Walid HERAZ (Circuit)

- Conception de la structure et de l'organisation interne du système de circuits.
- Définition de la représentation des circuits et de leurs paramètres.
- Conception de trois cartes avec différents niveaux de difficulté.
- Réalisation des plans des circuits sur draw.io.
  Lien vers draw.io design EASY: https://drive.google.com/file/d/1Wmul2ludRlPE_l1mOld9Px1g22LobfxU/view?usp=sharing
  Lien vers draw.io design Intermediate : https://drive.google.com/file/d/1kE7ujo_EGLxIpIBWpC2gsPHbYI5KgrBU/view?usp=sharing
  Lien vers draw.io design Hard : https://drive.google.com/file/d/1EmeLsSUKkGmbVL787ZQwAiSQwaRm236B/view?usp=sharing
- Intégration des circuits dans le jeu.
- Débogage et correction des problèmes liés à leur implémentation.



#### Ikhlef Anis : voiture



Je me suis occupé des commandes et de la physique de la voiture : le freinage, le frottement, la limite de vitesse, le braquage, l’adhérence, le dérapage et le boost.



La logique de déplacement se trouve dans la classe Car (model/car.py). Pour gérer le dérapage, j’ai distingué l’orientation de la voiture de son vecteur vitesse, représenté par vx et vy. La voiture peut ainsi pointer dans une direction tout en glissant dans une autre. Les réglages de la physique sont regroupés dans constants.py.



InputHandler lit les touches et GameController transmet les actions du joueur à la voiture, par exemple pour freiner ou tourner. J’ai aussi ajouté le schéma docs/automate\_voiture.png pour représenter les transitions entre l’adhérence et le dérapage.

#### Guerda Walid — Interface

Je me suis occupé des écrans du jeu, du menu d’accueil jusqu’à l’annonce du gagnant. Avant la course, les joueurs choisissent le circuit et chacun choisit la couleur de sa voiture. Pendant la course, chaque joueur peut suivre ses tours et ses checkpoints à l’écran. Pour tester la victoire, j’ai utilisé des checkpoints provisoires et vérifié que l’écran de fin annonçait le bon joueur.

## 

## Planning



#### Ikhlef Anis : voiture



* Mettre en place le freinage, le frottement et la limite de vitesse.



* Travailler sur le braquage.



* Régler l’adhérence et le dérapage.



* Ajouter le boost.



&#x20; Cet ordre me permettait de tester chaque comportement avant de passer au suivant.



#### Walid HERAZ | Circuit: 

- Prise en main du projet et analyse du sujet.
- Exploration du code existant et compréhension de son architecture MVC.
- Réflexion sur l'organisation et la structure interne des circuits.
- Identification des paramètres et des fonctions nécessaires.
- Conception des trois cartes : facile, intermédiaire et difficile.
- Réalisation des plans des circuits à l'aide de draw.io.
- Implémentation de la structure des circuits dans le jeu.
- Intégration des différents terrains et blocs.
- Tests du fonctionnement des circuits.
- Débogage et correction des erreurs rencontrées.
- Finalisation et documentation du travail réalisé.

#### Guerda Walid — Interface

* Créer le menu d’accueil et l’écran de choix du circuit.
* Les images de fond des menus et le cadre animé pour choisir parmi les trois circuits de difficultés différentes.
* Ajouter la pause, la reprise de la course et le retour au menu.
* Relier les touches de chaque joueur à sa voiture et afficher les repères J1 et J2.
* Tester la fin de course avec des checkpoints provisoires, en faisant gagner J1 puis J2.
* Afficher les tours et les checkpoints de chaque joueur, puis le nom du gagnant en fin de course.
* Ajouter une musique pour les menus et une musique différente pour chacun des trois circuits.
* Ajouter le choix de la couleur de chaque voiture avant le départ et réaliser le graphe d’état de l’interface.



## 

## Utilisation des outils d'IA



#### Ikhlef Anis : voiture



J’ai utilisé l'IA au début pour comprendre le code fourni et organiser les étapes de développement. Il m’a surtout aidé pendant le débogage : je lui décrivais l’action effectuée dans le jeu, le résultat attendu et ce qui se passait réellement. Ses explications m’aidaient à comprendre les messages d’erreur et à savoir quelle partie du code vérifier.



Par exemple, le jeu plantait quand j’appuyais sur la touche de freinage. En suivant la commande jusqu’à brake(), j’ai repéré que cette méthode appelait get\_speed(), qui n’existait pas encore dans la classe Car. J’ai ajouté cette méthode pour que le freinage puisse utiliser la vitesse de la voiture.



J’en ai retenu une méthode de débogage : partir d’une action précise du joueur, vérifier comment la touche est lue, puis suivre la commande jusqu’au calcul effectué dans Car.



### Walid HERAZ - Partie B (Circuit): 

ChatGPT m’a aidé à construire l’architecture globale du circuit et à identifier les paramètres et les fonctions que je devais ajouter. Il m’a aussi aidé à corriger quelques bugs à certains endroits. Et bien sûr, il y a eu le fameux : « Explique-moi ça comme si j’avais 5 ans » pour me simplifier les choses.


### Guerda Walid — Partie C (interface)

J’ai utilisé ChatGPT pour mieux comprendre le sujet du projet. Il m’a expliqué en détail le code fourni et m’a aidé à découper ma partie en petites étapes pour que je puisse les réaliser et les tester une par une.

Pendant le développement, ChatGPT m’a aidé à écrire certaines lignes de code. Quand mon code ne fonctionnait pas comme prévu, il m’a aussi aidé à repérer l’erreur, à comprendre sa cause et à la corriger. Par exemple, j’ai utilisé son aide pour corriger le comportement de la touche Échap pendant la pause.

J’ai aussi eu envie de rendre le jeu plus personnel en ajoutant des idées qui allaient au-delà du sujet. Par exemple, j’ai eu l’idée de mettre une musique pour les menus et une musique différente pour chaque circuit. J’ai choisi moi-même les quatre morceaux, puis ChatGPT m’a aidé à les intégrer dans le jeu. J’ai ensuite testé les changements de musique, notamment au retour au menu après une pause.

Enfin, j’ai utilisé ChatGPT pour générer les images de fond de l’écran d’accueil et de l’écran de choix du circuit.

