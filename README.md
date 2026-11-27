# Une IA Sea, salt & paper

Le but de ce projet est de créer un modèle de machine learning et de faire de l'apprentissage par renforcement pour obtenir une IA qui joue avec une stratégie la plus optimale possible. 

## Le concept du jeu

Sea, salt & paper est un jeu de cartes pour 2 à 4 joueurs conçu par Bruno Cathala et Théo Rivière. Les joueurs récupèrent des cartes et peuvent obtenir des points en collectionnant des suites de cartes, ou en jouant des paires de cartes qui augmentent la valeur de leurs jeux. Le jeu prend fin quand un joueur atteint un nombre défini de points. Dans ce projet, je me suis focalisé sur les parties à 2 joueurs.

Note: pour respecter les droits d'auteurs, le code et le modèle d'IA ne seront pas mis à disposition.

## Le moteur de jeu

Pour ce faire, j'ai d'abord créé le moteur du jeu en python:
- chaque tour est découpé en petites décisions, chaque coup possible a un numéro, et à chaque décision le moteur donne la liste des coups légaux.
- le moteur tient un journal d'événements qui précise qui voit quoi : public, ou privé à certains joueurs. Tout ce que « sait » un joueur se reconstruit à partir de ce journal.

## Un bot de référence

Pour avoir une base de référence, j'ai créé un bot qui joue mécaniquement en respectant quelques critères définis manuellement:
- jouer toutes les cartes qui rapportent des points
- voler une carte à la personne qui en a le plus
- etc.

## L'architecture des modèles

Parlons maintenant des modèles développés avec PyTorch!

### Le modèle principal

Sur la gauche, toutes les données que l'ont donne en entrée au modèle et sur la droit ce qu'il prédit.

![Architecture du modèle](charts/08_architecture.png)

J'ai réutilisé de nombreuses idées déjà présentes dans la littératures, notamment:
- un tronc commun avec un seul réseau qui prédit à la fois le coup à jouer et l'issue de la partie (AlphaGo Zero et AlphaZero)
- ResNet (AlphaZero)
- une prédiction du score final en plus de la victoire pour avoir un signal plus riche (KataGo, 2019)
- des entrées calculées (KataGo, 2019)
- apprendre à jouer par la recherche, on calcule les probabilités des choix pour orienter le modèle et lui faire apprendre plus vite (AlphaZero)
- etc.

J'ai également adapté le learning rate en fonction de la progression réelle.

Ci-dessous, on peut voir le pourcentage de victoire du modèle en fonction du nombre de parties jouées. Il n'atteint que 60.5% de victoire (sachant que 50% est le hasard) après environ 186'000 parties. À chaque fois qu'un modèle dépassait le bot et le précédent modèle de plus de 3%, je l'ai promu comme nouvelle référence.

![Evolution des performances du modèle](charts/10_run7_entrainement.png)

## La table des chances de gagner

Ensuite, j'ai créé une table qui donne la probabilité de gagner la partie en fonction de mon total, du total adverse et de qui commence la partie. Elle a été mesurée sur 20 000 parties du meilleur modèle à ce moment-là, puis lissée par un petit réseau. C'est le même principe que les tables d'équité de match du backgammon, ou le « prédicteur de récompense globale » de l'IA de mahjong Suphx.

Elle sert à deux choses :
- **Récompense d'entraînement:** chaque manche rapporte la variation de chance de gagner qu'elle cause. La somme sur une partie vaut exactement le résultat final, donc l'objectif reste de gagner la partie.
- **Évaluation de la recherche:** voir ci-dessous.

![Table de chance de gagner](charts/06_table_chance_de_gagner.png)

Commencer la manche est un avantage (jusqu'à +16 points de chance en fin de partie), et un point vaut beaucoup plus à 20–20 qu'à 38–20.

### Le second modèle

Pour augmenter les performances du modèle principal, j'ai décidé d'ajouter un second modèle de "recherche" avec l'architecture suivante:

![Search architecture](charts/09_recherche.png)

À chaque décision du modèle principal où plusieurs coups sont plausibles :
1. **Garder les coups candidats,** au plus 4 à 6 parmi les plus probables selon le réseau.
2. **Imaginer K donnes** (32 à 128) compatibles avec ce que le joueur sait. Les cartes inconnues sont distribuées selon le suivi des cartes, et chacune va dans la main adverse avec sa vraie probabilité.
3. **Dans chaque donne, jouer chaque candidat,** puis laisser le réseau jouer tous les sièges jusqu'à un horizon :
   - la fin de la manche ; la position est alors évaluée par la **table de chance de gagner** (voir ci-dessus).
4. **Moyenner et choisir le meilleur coup.** Tous les candidats sont testés sur les mêmes donnes, ce qui rend la comparaison équitable.

Les mondes imaginés ont été vérifiés : sur environ 88 000 couples carte-position, la fréquence imaginée d'une carte inconnue dans la main adverse correspond à la fréquence réelle.

Et une fois que la recherche est en place, on peut voir que les performances augmentent drastiquement pour atteindre 73.7% de chances de gagner!

![Avec la recherche en plus](charts/11_run7_avec_et_sans_recherche.png)

## Applications

### Pour jouer seul contre le modèle

Maintenant, il est temps de jouer contre le modèle pour voir s'il arrive à me battre. Pour ce faire, j'ai développé une interface web basique:

![Interface de jeu](charts/web.png)

Et devinez qui gagne? C'est malheureusement presque toujours l'IA, preuve que le modèle tient la route (ou alors que j'ai besoin de plus d'entraînement moi aussi ^^)

### Pour jouer avec des amis

J'ai aussi fait une petite interface web que je peux utiliser sur mon smartphone comme assistant lors d'une vraie partie avec mes amis, mais je ne suis pas sûr qu'ils vont être ravis de perdre systématiquement...