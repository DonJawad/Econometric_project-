# Impact de l'Efficacité Interne sur la Valorisation et la Dette (2006-2007)

## 📌 Présentation du Projet
Ce projet d'économétrie analyse comment l'**efficacité interne** d'une entreprise (financière et organisationnelle) influence sa valeur de marché et sa gestion de la dette[cite: 4, 11]. [cite_start]L'étude porte sur un panel de **4 000 entreprises cotées** observées en 2006 et 2007[cite: 12, 36].

## 🔍 Problématique
**Quel est l'impact de l'efficacité interne sur la capitalisation boursière ($mktcap_{it}$) et la dette à court terme ($shortdebt_{it}$) ?** 

## 🛠️ Méthodologie Économétrique
**Modèle :** Données de panel avec **effets fixes** (firmes et années) pour absorber l'hétérogénéité non observée.
**Tests :** Le **test de Hausman** a été utilisé pour confirmer la validité des effets fixes par rapport aux effets aléatoires.
**Variables :** * *Efficacité financière :* Productivité ($produ_{it}$) et investissement par employé ($ln\_inv_{it}$).
    * *Efficacité organisationnelle :* Part des femmes au conseil d'administration ($w\_gov_{it}$) et part d'employés qualifiés ($h\_cap_{it}$).

## 📈 Résultats Clés
1.  [**Investissement :** Une hausse de **1 %** de l'investissement par employé augmente la capitalisation boursière d'environ **0,67 million d'euros**.
2.  **Productivité :** Une unité supplémentaire de productivité réduit la dette à court terme d'environ **160 millions d'euros**.
3.  **Taille de l'entreprise :** Les effets sont beaucoup plus marqués et significatifs pour les **très grandes entreprises** (plus de 25 000 employés).
4.  **Gouvernance :** Les indicateurs de gouvernance et de capital humain ont un impact faible ou non significatif sur cette période.

## 💻 Environnement Technique
Le projet a été réalisé avec **R** en utilisant les bibliothèques suivantes  :
* `plm` (modèles de panel)
* `ggplot2` (visualisation)
* `stargazer` (tableaux de résultats)
* `dplyr` (manipulation de données)
* `sandwich` (erreurs types robustes)

## 📂 Structure du Dépôt
**Applied_Econometrics_Valuation_and_Short_Term_Debt_.pdf :** Le rapport complet.
* **R_Script :** Le code source contenant le nettoyage, les tests et les régressions.
