# Cube3D

Ce projet est une exploration de la technologie du ray-casting pour créer un environnement 3D "réaliste" à partir d'une carte 2D, inspiré par le jeu Wolfenstein 3D. Le but est de naviguer dans un labyrinthe.

## Concepts Clés

*   **Ray-Casting:** Algorithme pour rendre une scène 3D en projetant des rayons depuis la caméra pour chaque colonne de pixels de l'écran.
*   **Parsing de Scène:** Lecture et validation d'un fichier de description de scène (`.cub`) qui définit la carte, les textures des murs (Nord, Sud, Est, Ouest), et les couleurs du sol et du plafond.
*   **Gestion des Textures:** Chargement et application de textures sur les murs.
*   **Contrôles du Joueur:** Déplacement et rotation de la caméra dans le labyrinthe.
*   **Utilisation de la MiniLibX:** Bibliothèque graphique fournie par 42 pour afficher des fenêtres, des images et gérer les événements.

## Utilisation

1.  **Compiler le projet :**
    ```bash
    make
    ```
2.  **Lancer le jeu :**
    ```bash
    ./cub3D maps/good_map.cub
    ```
