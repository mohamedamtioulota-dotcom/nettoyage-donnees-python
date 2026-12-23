# Nettoyage de données avec Python

Nettoyage d'un fichier Excel de données fictives avec pandas.

## Étapes
1. Suppression des doublons.
2. Imputation : médiane pour `Age` et `Salaire`, « Inconnue » pour `Ville`.
3. Âges hors de 18–65 ans remplacés par la médiane.
4. Outliers ramenés aux limites IQR.

## Résultat
| | Avant | Après |
|---|---|---|
| Lignes | 212 | 200 |
| Doublons | 12 | 0 |
| Valeurs manquantes (hors doublons) | 30 | 0 |

## Aperçu
![Avant](avant.png)
![Après](apres.png)

## Lancer
```bash
pip install pandas openpyxl
python nettoyage.py
```
