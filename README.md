# Puissance 4 sur EasyBuilder Pro (IHM Weintek)

Jeu de Puissance 4 développé sur **EasyBuilder Pro** (Weintek), à mes débuts d'alternance chez MOTA. Le jeu tourne entièrement sur l'IHM : aucune logique externe, tout est géré par les objets de la page et une macro périodique.

![Partie en cours](partie-en-cours.png)

## Principe

- Grille **7 colonnes × 6 lignes**, représentée par 42 voyants (LED) adressés dans les registres internes de l'IHM (`LW20` à `LW61`, adressage `6 × colonne + ligne + 20`).
- 7 boutons **C1 à C7** pour choisir la colonne : le jeton tombe sur la première case libre de la colonne (gravité).
- Deux joueurs en alternance (jetons jaunes et rouges), un voyant **Victoire** qui prend la couleur du gagnant, un bouton **Activation** pour lancer/relancer la partie et un bouton **reset**.

![Écran de départ](ecran-depart.png)

## Logique (macro `1puissance4`)

La macro s'exécute en **périodique toutes les 100 ms**, avec une condition d'exécution liée au bit `Activer` (désactivée quand le bit est OFF) :

1. Lecture des tags `joueur`, `tag_num_col` (colonne choisie) et `Reset_cpt`.
2. `fct_colonne(joueur, colonne, Reset)` place le jeton dans la colonne et retourne la ligne atteinte : elle lit les 6 registres de la colonne, cherche la première LED éteinte (la gravité), l'allume avec la couleur du joueur (1 = jaune, 2 = rouge), passe la main à l'autre joueur, puis réécrit la colonne. En mode Reset, elle éteint les 42 LED et rend la main au joueur 1. La fonction `etat(colonne, ligne)` relit la couleur d'une case.
3. `fct_victory(colonne, ligne, dx, dy)` vérifie l'alignement de 4 jetons de même couleur autour du jeton posé, dans les 4 directions : horizontale `(1, 0)`, verticale `(0, 1)` et les deux diagonales `(1, 1)` et `(-1, 1)`. La fonction compte les jetons identiques dans les deux sens de l'axe et retourne vrai dès que le total atteint 4.
4. En cas de victoire, le voyant `Victoire` affiche la couleur du gagnant, le bit `Activer` repasse à OFF (la partie se fige) et le joueur courant est remis à 0 : il faut recliquer sur **Activation** pour repartir.
5. `tag_num_col` est remis à 0 à chaque cycle : un seul jeton par clic.

Le code de la macro de gestion est dans [`Code_Gestion_Puissance4.txt`](Code_Gestion_Puissance4.txt).

## Environnement

- **EasyBuilder Pro 6.04** (Weintek), projet cMT (`Puissance4.cmtp`)
- Simulation testée sous **cMT Viewer**
- Tags internes IHM : `joueur`, `tag_num_col`, `Reset_cpt`, `Victoire`, `Activer`
