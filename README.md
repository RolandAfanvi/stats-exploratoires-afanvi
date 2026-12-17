# Taille et combustibles des centrales électriques du monde

**Équipe :** Kodjo Roland AFANVI · Statistiques exploratoires · décembre 2026

**Jeu de données :** centrales : Centrales électriques du monde ([fiche](catalogue/centrales/FICHE.md))

## Question

Nous avons voulu savoir ce qui distingue les centrales électriques du monde, selon leur source d'énergie, leur région et leur ancienneté. Nos trois questions de départ :

1. La puissance installée des centrales diffère-t-elle selon le combustible ?
2. La répartition des combustibles est-elle la même dans toutes les régions du monde ?
3. Les centrales mises en service récemment sont-elles plus petites que les anciennes ?

## Jeu de données

Les données viennent de la *Global Power Plant Database* du World Resources Institute (WRI), publiée en 2021 sous licence CC BY 4.0. Chaque ligne correspond à une centrale électrique, avec son pays, sa région, son combustible, sa puissance installée (MW) et son année de mise en service. Après la préparation, nous avons gardé **34 934 centrales sur 34 936** : seules les 2 centrales de l'Antarctique ont été retirées. L'année de mise en service n'est connue que pour 17 446 centrales, soit la moitié du fichier.

## Reproduire l'analyse

```bash
git clone https://github.com/RolandAfanvi/stats-exploratoires-afanvi.git
cd stats-exploratoires-afanvi
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **La puissance dépend fortement du combustible.** La puissance médiane est de **1 888 MW** pour le nucléaire, 600 MW pour le charbon et seulement **5,8 MW** pour le solaire. Une ANOVA sur le logarithme de la puissance donne **η² = 0,38** (p < 0,001) : le combustible explique à lui seul 38 % de la variabilité.
2. **La répartition des combustibles dépend de la région, avec un lien moyen** (khi-deux, p < 0,001, **V de Cramér = 0,20**). Chaque région a sa spécificité : le charbon représente **17,9 %** des centrales en Asie contre 6,7 % en moyenne, et le gaz **24,8 %** en Océanie contre 11,4 % en moyenne.
3. **Les centrales récentes paraissent plus petites, mais c'est surtout un effet du combustible.** La puissance médiane passe de **36 à 43 MW** avant 2010 à **7 MW** depuis 2010 (Spearman ρ = −0,26). Le solaire représente **47 %** des centrales mises en service depuis 2010. À combustible égal, le lien disparaît : ρ = 0,02 pour le solaire et 0,03 pour le gaz. Il devient même positif pour le charbon (0,15) et l'éolien (0,26).

![Puissance installée selon le combustible (échelle log)](figures/puissance_par_combustible.png)

*Lecture :* chaque boîte montre la répartition de la puissance pour un combustible, en échelle logarithmique. Les centrales nucléaires (médiane de 1 888 MW) sont environ 325 fois plus puissantes que les centrales solaires (5,8 MW). La boîte du nucléaire ne chevauche celle d'aucun combustible renouvelable.

### Autres figures

![Distribution de la puissance installée (échelle log)](figures/distribution_puissance.png)

*Lecture :* en échelle logarithmique, la puissance a un seul pic, autour de 10 à 20 MW. La médiane est de 16,8 MW, alors que la moyenne atteint 163 MW à cause de quelques centrales géantes, jusqu'à 22 500 MW pour le barrage des Trois-Gorges. Les 5 % de centrales les plus puissantes concentrent 56 % de la puissance totale.

![Répartition des centrales selon le combustible](figures/repartition_combustible.png)

*Lecture :* le solaire est le combustible le plus fréquent (30,5 % des centrales), devant l'hydraulique (20,5 %) et l'éolien (15,3 %). Ces trois sources renouvelables réunissent 66 % des centrales, et 7 combustibles sur 15 pèsent chacun moins de 1 %.

![Répartition des combustibles selon la région](figures/combustible_par_region.png)

*Lecture :* chaque barre montre la part de chaque combustible dans une région. L'hydraulique est stable partout (19 à 26 %), mais chaque région a sa spécificité : charbon en Asie (17,9 %), éolien en Europe (21,6 %), pétrole en Afrique (16,2 %) et gaz en Océanie (24,8 %).

## Limites

- **La base n'est pas un échantillon aléatoire des centrales du monde.** Elle est bien plus complète dans les pays riches : les Amériques représentent 41,9 % des lignes et l'Europe 30,8 %, contre 1,8 % pour l'Afrique. Elle s'arrête en 2021. Les fréquences et le khi-deux décrivent ce fichier, pas forcément la réalité mondiale.
- **L'année de mise en service manque pour 50 % des centrales, et pas au hasard.** Elle manque pour 18 % des centrales des Amériques, mais pour 70 à 93 % ailleurs. La réponse à la question 3 repose surtout sur des centrales américaines (69 % des centrales datées).
- **On compte des centrales, pas des mégawatts.** Le solaire représente 30,5 % des centrales mais seulement 3,3 % de la puissance totale. Pondérer par la puissance changerait les profils régionaux.
- **Liens, pas causes.** Les tests montrent des associations. Avec près de 35 000 lignes, tout écart devient significatif : c'est la taille de l'effet qui dit s'il compte.

## Répartition du travail

Projet réalisé seul : Kodjo Roland AFANVI a fait la préparation des données, les analyses (parties 0 à 6), la rédaction du notebook et ce README.

## Usage de l'IA

<!-- À VÉRIFIER ET ADAPTER : décrivez honnêtement ce que vous avez demandé, gardé et modifié. -->
J'ai utilisé **Claude (Anthropic)**, via Claude Code dans VS Code, comme assistant tout au long du projet, de la partie 1 à la partie 6. Je lui ai demandé :
- des propositions de décisions de préparation : valeurs manquantes, doublons, valeurs impossibles (partie 1) ;
- du code pour les graphiques en échelle logarithmique, le regroupement des modalités rares, le découpage en périodes et les corrélations par combustible (parties 2 à 4) ;
- le choix et le code des tests : ANOVA sur le logarithme, Kruskal-Wallis, khi-deux avec regroupement (partie 5) ;
- des propositions de textes d'interprétation et de conclusion (partie 6).

J'ai exécuté tout le code dans le notebook, vérifié les chiffres sur mes propres sorties, et relu et adapté les textes. J'ai corrigé une partie du code proposé, par exemple le paramètre `log_scale` de `boxplot`, absent de ma version de seaborn.

## Sources

- Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : aucun. Le code vient du modèle de notebook du cours et des propositions de Claude décrites ci-dessus.
