---
layout: page
title: Correction de TD – TD 6
# Keeps "Teaching" highlighted in the menu on this page
parent: /teaching.html
---

[← Back to Correction de TD]({{ '/teaching/programming-databases/correction-td.html' | relative_url }})

# TD de Bases de Données : corrections des exercices 3, 4 et 5

*Auteurs des corrections : Liliana Ibanescu, Cristina Manfredotti (2010–2023) - remarques et détails rajoutés par Joseph Allyndrée*

Base utilisée : `client_commande`
Les tables de la base et les colonnes qui les relient :

```
client ──NCLI── commande ──NCOM── detail ──NPRO── produit
```

Les résultats indiqués ont été obtenus sur le contenu de la base (fichier `client_commande.sqlite`).

Les jointures s'écrivent comme dans l'exercice 2 ([correction du TD 5]({{ '/teaching/programming-databases/correction-td/td-5.html' | relative_url }})) et ne sont pas réexpliquées ici.

---

## Exercice 3 : requêtes avec des fonctions d'agrégation

Une fonction d'agrégation résume plusieurs lignes en **une seule valeur** :

| Fonction              | Renvoie |
|-----------------------|---------|
| `COUNT(*)`            | le nombre de lignes |
| `COUNT(DISTINCT col)` | le nombre de valeurs différentes de `col` |
| `SUM(col)`, `AVG(col)` | la somme, la moyenne de `col` |
| `MIN(col)`, `MAX(col)` | la plus petite, la plus grande valeur de `col` |

Sans `GROUP BY` (exercice 5), la fonction porte sur toutes les lignes gardées par le `WHERE`, et le résultat tient en une ligne.

### Exercice 3a : exemples de requêtes

#### Requête 3.1

```sql
SELECT NOM, MAX(COMPTE)
FROM client
```

**Ce que fait la requête :** elle affiche le compte le plus élevé et le nom du client qui le possède.

| NOM      | MAX(COMPTE) |
|----------|------------:|
| HANSENNE | 1250.00 |

> **Cette requête ne fonctionne qu'en SQLite.** `MAX(COMPTE)` résume toute la table en une ligne, mais `NOM` n'est pas agrégé : de quel client faut-il afficher le nom ? SQLite prend celui de la ligne qui contient le maximum, et une seule ligne si plusieurs clients sont à égalité. PostgreSQL, par exemple, refuse la requête : *column "client.nom" must appear in the GROUP BY clause or be used in an aggregate function*.
>
> La méthode correcte pour trouver « le client qui a le plus grand compte » est une sous-requête (voir Q.4.3).

#### Requête 3.2

```sql
SELECT COUNT(DISTINCT commande.NCOM)
FROM commande, detail, produit
WHERE commande.NCOM = detail.NCOM
AND detail.NPRO = produit.NPRO
AND LIBELLE LIKE '%ACIER%'
```

**Ce que fait la requête :** elle compte les commandes qui contiennent au moins un produit en acier.

Résultat : 6.

> **Pourquoi `DISTINCT` ?** Après la jointure, une commande apparaît une fois par produit en acier qu'elle contient. La commande 30188 contient PA45 et PA60, elle apparaît donc deux fois : sans `DISTINCT`, on obtient 7 au lieu de 6.

#### Requête 3.3

```sql
SELECT SUM(QCOM*PRIX) AS MONTANT
FROM detail, produit
WHERE detail.NPRO = produit.NPRO
AND LIBELLE LIKE '%ACIER%'
```

**Ce que fait la requête :** elle calcule `QCOM*PRIX` sur chaque ligne de commande d'un produit en acier, puis additionne ces montants. `AS MONTANT` donne un nom à la colonne du résultat.

Résultat : MONTANT = 17550.00.

#### Requête 3.4

```sql
SELECT LIBELLE, PRIX AS PrixUnitaire, QCOM, QCOM*PRIX AS SousTotal
FROM detail, produit
WHERE detail.NPRO = produit.NPRO
AND NCOM = '30179'
```

**Ce que fait la requête :** pour chaque produit de la commande 30179, elle affiche son libellé, son prix unitaire, la quantité commandée et le sous-total.

| LIBELLE              | PrixUnitaire | QCOM | SousTotal |
|----------------------|-------------:|-----:|----------:|
| CHEV. SAPIN 200x6x2  | 75.00 | 60 | 4500.00 |
| POINTE ACIER 60 (1K) | 95.00 | 20 | 1900.00 |

> Le calcul `QCOM*PRIX` est le même que dans la requête 3.3. Sans `SUM`, on obtient une valeur **par ligne** ; avec `SUM`, une seule valeur pour toutes les lignes.

### Exercice 3b : requêtes sur la BD client_commande

#### Q.3.4. Calculez le montant commandé des produits de type sapin.

C'est la requête 3.3 avec `'%SAPIN%'` à la place de `'%ACIER%'` :

```sql
SELECT SUM(QCOM*PRIX) AS MONTANT
FROM detail, produit
WHERE detail.NPRO = produit.NPRO
AND LIBELLE LIKE '%SAPIN%'
```

Résultat : MONTANT = 244200.00.

#### Q.3.5. Calculez le nombre de produits (références) commandés de type sapin.

```sql
SELECT COUNT(DISTINCT detail.NPRO)
FROM detail, produit
WHERE detail.NPRO = produit.NPRO
AND LIBELLE LIKE '%SAPIN%'
```

Résultat : 3 (les produits trouvés en Q.2.9 ; le quatrième produit sapin, CS264, n'a jamais été commandé).

> Sans `DISTINCT`, on compte les lignes de commande (6) et non les produits.

#### Q.3.6. Calculez le nombre d'unités de produits commandés de type sapin.

```sql
SELECT SUM(QCOM)
FROM detail, produit
WHERE detail.NPRO = produit.NPRO
AND LIBELLE LIKE '%SAPIN%'
```

Résultat : 1245.

#### Q.3.7. Affichez la valeur totale des stocks (sans tenir compte des commandes actuelles).

```sql
SELECT SUM(QSTOCK*PRIX) AS VALEUR_STOCK
FROM produit
```

Résultat : 902490.00.

> Le stock et le prix sont tous les deux dans la table `produit` : aucune jointure n'est nécessaire.

#### Q.3.8. Combien y a-t-il de commandes portant sur un (ou plusieurs) produit(s) en acier ?

C'est la question de la requête 3.2. La table `commande` y est inutile, car NCOM se trouve déjà dans `detail` :

```sql
SELECT COUNT(DISTINCT NCOM)
FROM detail, produit
WHERE detail.NPRO = produit.NPRO
AND LIBELLE LIKE '%ACIER%'
```

Résultat : 6.

### Questions de révision

#### Q.R.1. Quelle requête parmi celles données ci-dessous calcule le montant total TTC des produits en stock ?

| Requête | Ce qu'elle calcule | Résultat |
|---------|--------------------|---------:|
| `SELECT SUM(QSTOCK*PRIX) FROM produit`         | la valeur du stock **hors taxes** | 902490.00 |
| `SELECT COUNT(QSTOCK) FROM produit`            | le nombre de produits | 7 |
| `SELECT COUNT(PRIX) FROM produit`              | le nombre de produits | 7 |
| `SELECT SUM(PRIX*1.196) FROM produit`          | la somme des prix unitaires TTC, sans tenir compte des quantités | 1231.88 |
| `SELECT MAX(QSTOCK*PRIX*1.196) FROM produit`   | la valeur TTC du stock d'**un seul** produit, celui dont le stock vaut le plus (CS264) | 386068.80 |

**Aucune des cinq ne convient.** Il faut multiplier chaque ligne par le taux de TVA, **puis** faire la somme :

```sql
SELECT SUM(QSTOCK*PRIX*1.196) FROM produit
```

Résultat : 1079378.04.

> Dans le poly (p. 51), la dernière requête de la liste est justement celle-ci : c'est alors la bonne réponse.
>
> Le coefficient 1.196 correspond à une TVA de 19,6 %. La TVA est aujourd'hui de 20 % : avec `1.2`, on obtient 1082988.00.

---

## Exercice 4 : sous-requêtes

Le `WHERE` regarde **une ligne à la fois** : il garde ou élimine une ligne en ne regardant que cette ligne. Aucune des trois questions ne peut se décider ainsi :

| Question | Pourquoi une seule ligne ne suffit pas |
|----------|----------------------------------------|
| Q.4.1 « à la fois le 23/12 et le 2/01 » | une commande n'a qu'une date ; « les deux jours » concerne deux lignes du même produit |
| Q.4.2 « le 2/01 mais pas le 23/12 » | « pas le 23/12 » porte sur toutes les lignes du produit, pas seulement sur la ligne courante |
| Q.4.3 « le plus faible » | il faut comparer le produit à tous les autres |

On répond donc d'abord à une autre question dans une requête à part, écrite entre parenthèses : la **sous-requête**. La requête principale utilise ensuite son résultat. Cela fonctionne parce que le résultat d'une requête est toujours une table, qui peut être une liste de valeurs ou une valeur unique :

| La sous-requête renvoie | Exemple | On l'utilise avec |
|-------------------------|---------|-------------------|
| une liste de valeurs | `SELECT NPRO ... WHERE DATECOM = '2009-01-02'` | `IN`, `NOT IN` |
| une seule valeur     | `SELECT MIN(QSTOCK) FROM produit`            | `=`, `<`, `>`, … (`IN` fonctionne aussi) |

Pour vérifier Q.4.1 et Q.4.2, voici les produits commandés aux deux dates :

| DATECOM    | NCOM  | NPRO  |
|------------|-------|-------|
| 2008-12-23 | 30184 | CS464 |
| 2008-12-23 | 30184 | PA45  |
| 2008-12-23 | 30182 | PA60  |
| 2009-01-02 | 30185 | CS464 |
| 2009-01-02 | 30186 | PA45  |
| 2009-01-02 | 30185 | PA60  |
| 2009-01-02 | 30185 | PS222 |

#### Q.4.1. Quels sont les numéros des produits qui ont été commandés à la fois le 23/12/2008 et le 2/01/2009 ?

```sql
SELECT NPRO
FROM commande, detail
WHERE commande.NCOM = detail.NCOM
AND DATECOM = '2008-12-23'
AND NPRO IN
    -- sous-requête : les produits commandés le 2/01
    (SELECT NPRO
     FROM commande, detail
     WHERE commande.NCOM = detail.NCOM
     AND DATECOM = '2009-01-02')
```

Résultat : CS464, PA45, PA60.

La requête principale prend les produits commandés le 23/12 et ne garde que ceux qui sont dans la liste renvoyée par la sous-requête.

> **Pourquoi pas `AND DATECOM = '2008-12-23' AND DATECOM = '2009-01-02'` ?** Une ligne n'a qu'une seule date, elle ne peut pas être égale aux deux à la fois. La condition est toujours fausse et la requête renvoie 0 ligne.

> **`IN` et non `=` :** la sous-requête renvoie ici 4 valeurs. En SQLite, `NPRO = (SELECT ...)` ne provoque pas d'erreur mais n'utilise que la première valeur : on obtient CS464 seul. PostgreSQL refuserait la requête. Si la sous-requête peut renvoyer plusieurs lignes, utilisez `IN`.

#### Q.4.2. Quels sont les numéros des produits qui ont été commandés le 2/01/2009, mais pas le 23/12/2008 ?

Même construction qu'en Q.4.1, avec les dates échangées et `NOT IN` à la place de `IN` :

```sql
SELECT NPRO
FROM commande, detail
WHERE commande.NCOM = detail.NCOM
AND DATECOM = '2009-01-02'
AND NPRO NOT IN
    -- sous-requête : les produits commandés le 23/12
    (SELECT NPRO
     FROM commande, detail
     WHERE commande.NCOM = detail.NCOM
     AND DATECOM = '2008-12-23')
```

Résultat : PS222.

#### Q.4.3. Quel est le produit dont la quantité en stock est la plus faible ?

```sql
SELECT LIBELLE
FROM produit
WHERE QSTOCK = (SELECT MIN(QSTOCK)
                FROM produit)
```

Résultat : CHEV. SAPIN 200x6x2 (stock de 20).

La sous-requête renvoie une seule valeur (20). La requête principale affiche **tous** les produits qui ont ce stock : si plusieurs produits étaient à égalité, ils apparaîtraient tous.

> **Pourquoi pas `WHERE QSTOCK = MIN(QSTOCK)` ?** SQLite répond *misuse of aggregate function MIN()*. Le `WHERE` est exécuté avant le calcul des fonctions d'agrégation (voir l'ordre d'exécution, exercice 5) : à ce moment-là, le minimum n'existe pas encore.
>
> **Et `SELECT LIBELLE, MIN(QSTOCK) FROM produit` ?** C'est le problème de la requête 3.1 : cela ne fonctionne qu'en SQLite et ne renvoie qu'un seul produit en cas d'égalité.

---

## Exercice 5 : regroupements (GROUP BY)

`GROUP BY` répartit les lignes en groupes : les lignes qui ont la même valeur dans les colonnes du `GROUP BY` forment un groupe. Les fonctions d'agrégation sont alors calculées **pour chaque groupe**, et le résultat contient une ligne par groupe. Dans l'exercice 3, il n'y avait qu'un seul groupe : toute la table.

Dans un énoncé, « par … » ou « pour chaque … » indique un `GROUP BY`.

Une requête s'écrit dans un ordre, mais elle est exécutée dans un autre :

| Clause     | Rôle                          | Exécutée en |
|------------|-------------------------------|:-----------:|
| `SELECT`   | ce qu'on affiche              | 5ᵉ |
| `FROM`     | les tables (et les jointures) | 1ʳᵉ |
| `WHERE`    | les **lignes** qu'on garde    | 2ᵉ |
| `GROUP BY` | les groupes qu'on forme       | 3ᵉ |
| `HAVING`   | les **groupes** qu'on garde   | 4ᵉ |
| `ORDER BY` | l'ordre d'affichage           | 6ᵉ |

Deux règles en découlent :

- une condition sur un résultat de fonction d'agrégation (`SUM(...) > 500`) se met dans le `HAVING` et non dans le `WHERE`, car les groupes n'existent pas encore au moment du `WHERE` ;
- toute colonne du `SELECT` qui n'est pas dans une fonction d'agrégation doit apparaître dans le `GROUP BY` (SQLite tolère le contraire, voir la requête 3.1, mais pas les autres SGBD).

#### Q.5.1. Affichez le total et la moyenne des comptes des clients, ainsi que le nombre de clients, selon chacune des classifications suivantes : (1) par catégorie, (2) par localité, (3) par catégorie dans chaque localité.

Les trois requêtes ne diffèrent que par les colonnes de regroupement, qu'on écrit à la fois dans le `SELECT` et dans le `GROUP BY`. Dans les tableaux, les moyennes sont arrondies à 2 décimales (`ROUND(AVG(COMPTE), 2)`).

**(1) Par catégorie**

```sql
SELECT CAT, SUM(COMPTE) AS TOTAL, AVG(COMPTE) AS MOYENNE, COUNT(*) AS NB_CLIENTS
FROM client
GROUP BY CAT
```

| CAT | TOTAL    | MOYENNE  | NB_CLIENTS |
|-----|---------:|---------:|-----------:|
|     | -2250.00 | -1125.00 | 2 |
| B1  | -9680.00 | -2420.00 | 4 |
| B2  | -2850.00 | -712.50  | 4 |
| C1  | -5630.00 | -1126.00 | 5 |
| C2  | 0.00     | 0.00     | 1 |

> La première ligne regroupe les 2 clients sans catégorie (CAT vaut NULL : MERCIER de Toulouse et NEUMAN). `GROUP BY` met toutes les valeurs NULL dans un même groupe.
>
> Pour ce groupe, `COUNT(CAT)` vaudrait 0 et non 2 : `COUNT(colonne)` ne compte pas les valeurs NULL, alors que `COUNT(*)` compte les lignes.

**(2) Par localité** : même requête, avec `LOCALITE` à la place de `CAT`.

| LOCALITE  | TOTAL     | MOYENNE  | NB_CLIENTS |
|-----------|----------:|---------:|-----------:|
| Bruxelles | 0.00      | 0.00     | 1 |
| Geneve    | 0.00      | 0.00     | 1 |
| Lille     | 720.00    | 720.00   | 1 |
| Namur     | -10080.00 | -2520.00 | 4 |
| Paris     | 0.00      | 0.00     | 1 |
| Poitiers  | 1600.00   | 533.33   | 3 |
| Toulouse  | -12650.00 | -2530.00 | 5 |

**(3) Par catégorie dans chaque localité** : on regroupe sur les deux colonnes.

```sql
SELECT LOCALITE, CAT, SUM(COMPTE) AS TOTAL, AVG(COMPTE) AS MOYENNE, COUNT(*) AS NB_CLIENTS
FROM client
GROUP BY LOCALITE, CAT
```

| LOCALITE  | CAT | TOTAL     | MOYENNE  | NB_CLIENTS |
|-----------|-----|----------:|---------:|-----------:|
| Bruxelles | C2  | 0.00      | 0.00     | 1 |
| Geneve    | B2  | 0.00      | 0.00     | 1 |
| Lille     | B1  | 720.00    | 720.00   | 1 |
| Namur     | B2  | -3200.00  | -3200.00 | 1 |
| Namur     | C1  | -6880.00  | -2293.33 | 3 |
| Paris     | B1  | 0.00      | 0.00     | 1 |
| Poitiers  | B2  | 350.00    | 350.00   | 1 |
| Poitiers  | C1  | 1250.00   | 625.00   | 2 |
| Toulouse  |     | -2250.00  | -1125.00 | 2 |
| Toulouse  | B1  | -10400.00 | -5200.00 | 2 |
| Toulouse  | B2  | 0.00      | 0.00     | 1 |

> - Il y a un groupe pour chaque couple (localité, catégorie) **présent dans la table** : pas de ligne « Lille, C1 », car aucun client ne correspond.
> - La requête (3) découpe les groupes de la requête (2). Pour Namur : -3200 + (-6880) = -10080, le total de Namur en (2).
> - L'ordre des colonnes dans le `GROUP BY` ne change pas les groupes. Pour choisir l'ordre d'affichage, ajoutez `ORDER BY LOCALITE, CAT`.

#### Q.5.2. Donnez pour chaque produit la liste des localités dans lesquelles ce produit est commandé en plus de 500 unités (au total pour la localité).

- « pour chaque produit … les localités » : un groupe par couple (NPRO, LOCALITE) ;
- « plus de 500 unités au total » : une condition sur `SUM(QCOM)`, donc dans le `HAVING` ;
- LOCALITE est dans `client`, NPRO et QCOM dans `detail` : on joint `client`, `commande` et `detail` (la table `produit` est inutile, comme en Q.2.8).

```sql
SELECT NPRO, LOCALITE, SUM(QCOM) AS TOTAL_QCOM
FROM client, commande, detail
WHERE client.NCLI = commande.NCLI
AND commande.NCOM = detail.NCOM
GROUP BY NPRO, LOCALITE
HAVING SUM(QCOM) > 500
```

| NPRO  | LOCALITE | TOTAL_QCOM |
|-------|----------|-----------:|
| PS222 | Toulouse | 600 |

**Construire la requête par étapes**, en exécutant chaque étape :

1. **Sans `GROUP BY` ni `HAVING`** : `SELECT NPRO, LOCALITE, QCOM`, avec les mêmes `FROM` et `WHERE`, et `ORDER BY NPRO, LOCALITE`. On obtient une ligne par ligne de commande (14 lignes), et on voit celles qui seront regroupées : par exemple, deux lignes CS464 / Toulouse (260 et 180).
2. **Ajouter `GROUP BY NPRO, LOCALITE`** et remplacer `QCOM` par `SUM(QCOM)`. On obtient une ligne par couple :

   | NPRO  | LOCALITE | SUM(QCOM) |
   |-------|----------|----------:|
   | CS262 | Poitiers | 60  |
   | CS464 | Lille    | 25  |
   | CS464 | Poitiers | 120 |
   | CS464 | Toulouse | 440 |
   | PA45  | Poitiers | 23  |
   | PA45  | Toulouse | 22  |
   | PA60  | Namur    | 30  |
   | PA60  | Poitiers | 20  |
   | PA60  | Toulouse | 85  |
   | PH222 | Toulouse | 92  |
   | PS222 | Toulouse | 600 |

3. **Ajouter `HAVING SUM(QCOM) > 500`** : seul le groupe PS222 / Toulouse est gardé.

> **`WHERE` ou `HAVING` ?** `WHERE QCOM > 500` garde les **lignes de commande** de plus de 500 unités ; `HAVING SUM(QCOM) > 500` garde les **groupes** dont le total dépasse 500.
>
> Ici, les deux donnent PS222 par hasard, car le total de 600 vient d'une seule commande. Avec un seuil de 400, `HAVING` garde aussi CS464 / Toulouse (260 + 180 = 440), alors que `WHERE QCOM > 400` ne le garde pas : aucune de ses lignes ne dépasse 400.
>
> Quant à `WHERE SUM(QCOM) > 500`, il provoque l'erreur *misuse of aggregate function SUM()*, pour la même raison qu'en Q.4.3.
