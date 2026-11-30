# analyse-remises-marge-superstore
Projet personnel en SQL et Python sur le lien entre les remises et la marge, à partir de près de 10 000 lignes de vente du jeu de données public Superstore.
# Remises et marge dans le retail

Projet personnel réalisé pour approfondir ma pratique de SQL et Python
en explorant une question de pricing : comment le taux de marge varie-t-il
selon le niveau de remise ?

## Résultats

L’analyse porte sur 9 994 lignes de vente du jeu de données public
Sample Superstore, trouvé sur Kaggle.

- Sans remise, le taux de marge observé est de 29,5 %.
- Pour les remises supérieures à 0 % et jusqu’à 20 %, il est de 11,9 %.
- À 30 % de remise, il est de −10 %.
- La sous-catégorie des tables affiche une perte cumulée de 17 725 $.

## Méthode et limite

J’ai utilisé SQL (SQLite) pour agréger les données, puis Python
(pandas et Matplotlib) pour préparer les données et créer les graphiques.
Le taux de marge correspond au profit total divisé par le chiffre
d’affaires total du groupe étudié.

L’analyse compare les ventes observées. Elle ne permet pas de mesurer
combien de ventes supplémentaires les remises ont générées.

## Consulter le notebook

[Ouvrir dans Google Colab](https://colab.research.google.com/drive/1NjeiOmfPhzb_UCtIcarNYGs6iy7s9sT9?usp=sharing)

Pour relancer l’analyse, ajoute le fichier `Sample - Superstore.csv`
à la session Colab, puis exécute les cellules dans l’ordre.
