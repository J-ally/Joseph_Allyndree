---
layout: page
title: Correction de TD – QCM Python
# Keeps "Teaching" highlighted in the menu on this page
parent: /teaching.html
---

[← Back to Correction de TD]({{ '/teaching/programming-databases/correction-td.html' | relative_url }})

# QCM d'entraînement Python

Pour chaque question, une seule réponse est correcte. Répondez **sans utiliser l'ordinateur**.

---

### Q1. Quels sont le type et la valeur de l'expression suivante ?
```python
int('7') + float('2.5')
```
(a) str `'72.5'`  (b) float `9.5`  (c) integer `9`  (d) TypeError  (e) float `72.5`

### Q2. Quels sont le type et la valeur de l'expression suivante ?
```python
'3' * 2 + '1'
```
(a) integer `7`  (b) str `'331'`  (c) str `'61'`  (d) integer `61`  (e) TypeError

### Q3. Qu'affiche le script suivant ?
```python
print('5' + 5)
```
(a) `10`  (b) `'55'`  (c) `55`  (d) TypeError  (e) `5 5`

### Q4. Qu'affiche le script suivant ?
```python
x = 3
y = x * 2
x = y - 1
y = x + y
print(x, y)
```
(a) `3 6`  (b) `5 6`  (c) `5 11`  (d) `3 9`  (e) `5 9`

### Q5. Qu'affiche le script suivant ?
```python
a, b = 4, 9
a, b = b, a + b
print(a, b)
```
(a) `9 13`  (b) `9 18`  (c) `4 13`  (d) `13 9`  (e) `9 9`

### Q6. Qu'affiche le script suivant ?
```python
print(not True or True and False)
```
(a) SyntaxError  (b) `True`  (c) `False`  (d) `None`  (e) `0`

### Q7. Qu'affiche le script suivant ?
```python
y = 0
print(y != 0 and 10 / y > 1)
```
(a) ZeroDivisionError  (b) `True`  (c) `False`  (d) `0`  (e) `10`

### Q8. Qu'affiche le script suivant ?
```python
print(not (5 > 3) == False)
```
(a) SyntaxError  (b) `True`  (c) `False`  (d) `5`  (e) `3`

---
---

# Corrections

| Q | Réponse | Explication |
|---|---------|-------------|
| 1 | **(b) float 9.5** | `int('7')` → `7`, `float('2.5')` → `2.5`. int + float donne toujours un **float** : `9.5`. |
| 2 | **(b) str '331'** | `str * int` **répète** la chaîne : `'3' * 2` → `'33'`. Puis `+` entre deux str **concatène** : `'33' + '1'` → `'331'`. |
| 3 | **(d) TypeError** | On ne peut pas additionner un str et un int. Il faut convertir : `int('5') + 5` → `10` ou `'5' + str(5)` → `'55'`. |
| 4 | **(c) 5 11** | On exécute ligne par ligne : `x=3`, `y=6`, `x=6-1=5`, `y=5+6=11`. On utilise toujours la valeur **actuelle** des variables. |
| 5 | **(a) 9 13** | Dans `a, b = b, a + b`, **tout le côté droit est calculé d'abord** avec les anciennes valeurs : `(9, 4+9)` = `(9, 13)`, puis affecté. |
| 6 | **(c) False** | Priorités : `not` > `and` > `or`. Donc `(not True) or (True and False)` = `False or False` = `False`. |
| 7 | **(c) False** | **Évaluation paresseuse** : `y != 0` vaut `False`, donc `and` s'arrête là et ne calcule jamais `10 / y` → pas d'erreur. |
| 8 | **(b) True** | Piège : `not` est **moins prioritaire** que `==`. Python lit `not ((5 > 3) == False)` = `not (True == False)` = `not False` = `True`. |

> **À retenir**
>
> - `/` donne toujours un **float** (`10 / 2` → `5.0`) ; `//` est la division entière, `%` le reste.
> - `str + str` concatène ; `str * int` répète ; `str + int` → **TypeError**.
> - Priorité des opérateurs : arithmétique (`* / + -`) > comparaisons (`< == >`) > `not` > `and` > `or`.
> - `and` / `or` s'arrêtent dès que le résultat est connu (évaluation paresseuse).
> - Une affectation multiple `a, b = ...` calcule **tout** le côté droit avant d'affecter.
{: .important}
