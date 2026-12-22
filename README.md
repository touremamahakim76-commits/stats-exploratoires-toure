# Analyse exploratoire des super-héros Marvel et DC

Projet de statistiques exploratoires — Hakim Touré (travail individuel)

Jeu de données : `super_heros` (catalogue du cours), 23 272 personnages de comics Marvel et DC, issus du dépôt *comic-characters* de FiveThirtyEight.

## Question

Qu'est-ce qui distingue les personnages Marvel et DC, et ceux des différents camps et sexes ? Trois questions de départ :

1. Le nombre d'apparitions des personnages est-il différent chez Marvel et chez DC ?
2. Le camp d'un personnage (bon, neutre, mauvais) dépend-il de son sexe ?
3. Le nombre d'apparitions dépend-il de l'année de création du personnage ?

## Résultats clés

1. **Marvel et DC.** Les personnages DC apparaissent plus souvent : moyenne de log10(apparitions) de 0,831 contre 0,583 chez Marvel (écart de −0,248, IC à 95 % de −0,265 à −0,231 ; test de Welch p < 0,001 ; d de Cohen = −0,42). Le personnage Marvel typique a environ 0,56 fois les apparitions du personnage DC typique (médianes de 3 contre 6). Le test de permutation (10 000 mélanges) confirme ce résultat, et l'écart reste visible à décennie égale (8 décennies sur 9).
2. **Sexe et camp.** 50,8 % des personnages féminins sont bons contre 33,9 % des personnages masculins ; 32,1 % des femmes sont mauvaises contre 53,4 % des hommes (khi-deux = 664,7 ; p < 0,001 ; V de Cramér = 0,19, effet faible à moyen). Le lien existe dans chaque univers.
3. **Année et apparitions.** Le lien linéaire est très faible (r = −0,071 ; ρ de Spearman = −0,073). Par décennie, les personnages des années 1960 sont les plus présents (médiane de 8 apparitions) et ceux des années 1940 les moins présents (médiane de 1).

![Écarts obtenus en mélangeant les étiquettes Marvel et DC](figures/test1_permutation_marvel_dc.png)

*Lecture : les écarts produits par le seul hasard restent entre −0,04 et +0,03 ; l'écart observé (−0,248) est très loin de cette zone.*

## Limites

- Les données viennent de deux wikis de fans (2014) : les personnages célèbres y sont mieux décrits que les personnages mineurs, et les personnages récents n'ont pas eu le temps d'accumuler des apparitions.
- Il manque 14,7 % des camps, 6,2 % des nombres d'apparitions et 4,2 % des sexes, plutôt pour des personnages secondaires.
- Tous les résultats sont des associations, pas des causes. Des variables importantes sont absentes (popularité, type de série, durée de publication).

## Reproduire l'analyse

```bash
pip install -r requirements.txt
jupyter lab        # ouvrir notebooks/analyse.ipynb, puis "Redémarrer le noyau et tout exécuter"
```

Le notebook lit les fichiers `catalogue/super_heros/marvel-wikia-data.csv` et `catalogue/super_heros/dc-wikia-data.csv` du modèle.

## Structure du dépôt

```
README.md
requirements.txt
.gitignore
catalogue/        jeux de données du cours (non modifiés)
notebooks/analyse.ipynb   notebook exécuté, avec toutes ses sorties
figures/          graphiques clés
```

## Répartition du travail

Projet réalisé seul : Hakim Touré a fait l'ensemble du travail.

## Usage de l'IA

J'ai utilisé l'assistant Claude (Anthropic) pour : comprendre les notions du cours (tests, p-valeur, khi-deux, taille d'effet), écrire le code du notebook, le corriger et le vérifier, et préparer un premier brouillon des commentaires d'interprétation et de ce README. J'ai ensuite relu l'ensemble pour pouvoir expliquer chaque résultat.

## Sources

- FiveThirtyEight, *comic-characters*, https://github.com/fivethirtyeight/data/tree/master/comic-characters, licence CC BY 4.0.
- Bibliothèques : pandas, NumPy, SciPy, statsmodels, seaborn, matplotlib.
