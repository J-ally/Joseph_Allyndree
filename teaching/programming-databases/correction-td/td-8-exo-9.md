---
layout: page
title: Correction de TD – TD 8 (exercice 9)
# Keeps "Teaching" highlighted in the menu on this page
parent: /teaching.html
---

[← Back to Correction de TD]({{ '/teaching/programming-databases/correction-td.html' | relative_url }})

*TD 8 : [exercice 8]({{ '/teaching/programming-databases/correction-td/td-8.html' | relative_url }}) · exercice 9 · [exercice 10]({{ '/teaching/programming-databases/correction-td/td-8-exo-10.html' | relative_url }})*

# TD de Bases de Données : correction de l'exercice 9

*Auteurs des corrections : Cristina Manfredotti, Liliana Ibanescu (2013–2020) - remarques et détails rajoutés par Joseph Allyndrée*

> **Rappel : la méthode pour écrire une requête.**
>
> 1. `FROM` : dans quelles tables sont les données ? (et les conditions de jointure dans le `WHERE`)
> 2. `WHERE` : quelles lignes je garde ?
> 3. `GROUP BY` : « pour chaque », « par » ?
> 4. `HAVING` : une condition sur un total ou un nombre ?
> 5. `SELECT` : qu'est-ce que j'affiche ?
> 6. `ORDER BY` : dans quel ordre ?
{: .important}

---

## Exercice 9 : requêtes sur la BD client_commande (version 2)

La base `client_commande_v2` a **la même structure** que la base des exercices 1 à 7, mais contient plus de données : 26 clients, 70 commandes (dont beaucoup en 2020) et 19 produits. La plupart des questions sont des reprises ou des adaptations des exercices précédents.

```
client ──NCLI── commande ──NCOM── detail ──NPRO── produit
```

### Q.9.1. Affichez en ordre alphabétique la liste des localités (sans doublon) où habitent les clients.

```sql
SELECT DISTINCT LOCALITE
FROM client
ORDER BY LOCALITE
```

| LOCALITE |
|----------|
| Bruxelles |
| Geneve |
| Lille |
| Namur |
| Paris |
| Poitiers |
| Toulouse |

### Q.9.2. Affichez les commandes passées pendant le mois de novembre 2020.

```sql
SELECT NCOM, DATECOM
FROM commande
WHERE DATECOM >= '2020-11-01'
AND DATECOM <= '2020-11-30'
```

| NCOM | DATECOM |
|------|---------|
| 30215 | 2020-11-07 |
| 30222 | 2020-11-08 |
| 30230 | 2020-11-03 |
| 30232 | 2020-11-07 |
| 30237 | 2020-11-03 |
| 30239 | 2020-11-07 |

> **`>=` et `<=`, pas `>` et `<`.** Avec `DATECOM > '2020-11-01' AND DATECOM < '2020-11-30'`, on exclut les commandes du 1er et du 30 novembre. Sur cette base, le résultat est le même (il n'y a pas de commande ces jours-là), mais la requête est fausse : elle donnerait un mauvais résultat le jour où quelqu'un commande le 30 novembre. `BETWEEN '2020-11-01' AND '2020-11-30'` inclut les deux bornes et convient aussi.

> **Autre écriture :** `WHERE DATECOM LIKE '2020-11-%'` (« commence par 2020-11- »). Elle marche parce que les dates sont stockées sous forme de texte au format année-mois-jour.

### Q.9.3. Affichez les noms des produits qui ont été commandés pendant le mois de novembre 2020.

```sql
SELECT DISTINCT LIBELLE
FROM commande, detail, produit
WHERE commande.NCOM = detail.NCOM
AND detail.NPRO = produit.NPRO
AND DATECOM >= '2020-11-01'
AND DATECOM <= '2020-11-30'
```

| LIBELLE |
|---------|
| CHEV. SAPIN 200x6x4 |
| CHEV. SAPIN 200x4x4 |
| CHEV. SAPIN 200x3x4 |
| CHEV. SAPIN 200x5x4 |
| POINTE ACIER 47 (1K) |
| POINTE ACIER 48 (1K) |
| POINTE ACIER 49 (1K) |
| POINTE ACIER 46 (1K) |
| PL. HETRE 200x25x2 |
| PL. SAPIN 200x30x2 |

> **Le `DISTINCT` est indispensable :** sans lui, un produit commandé dans plusieurs commandes de novembre apparaît plusieurs fois (19 lignes au lieu de 10). « Les noms des produits qui... » → chaque produit une seule fois.

### Q.9.4. Affichez le détail de la commande 30195, c.-à-d. une ligne pour chaque produit commandé, son libellé, son prix à l'unité, la valeur HT et TTC.

```sql
SELECT LIBELLE, PRIX, QCOM, PRIX * QCOM AS HT, PRIX * QCOM * 1.2 AS TTC
FROM detail, produit
WHERE detail.NPRO = produit.NPRO
AND detail.NCOM = '30195'
```

| LIBELLE | PRIX | QCOM | HT | TTC |
|---------|-----:|-----:|---:|----:|
| POINTE ACIER 47 (1K) | 125.0 | 10 | 1250.0 | 1500.0 |
| POINTE ACIER 48 (1K) | 135.0 | 10 | 1350.0 | 1620.0 |
| POINTE ACIER 49 (1K) | 145.0 | 10 | 1450.0 | 1740.0 |

> **HT** = prix unitaire × quantité. **TTC** = HT + TVA à 20 %, soit HT × 1,2. En SQL, la virgule décimale s'écrit avec un **point** : `1.2`.

> **« Une ligne pour chaque produit commandé » → pas de `GROUP BY` ni de `sum`.** On veut le détail ligne par ligne.

### Q.9.5. Affichez la valeur totale, HT et TTC, de la commande 30195.

On reprend la Q.9.4, et on additionne avec `sum` :

```sql
SELECT sum(PRIX * QCOM) AS HT, sum(PRIX * QCOM * 1.2) AS TTC
FROM detail, produit
WHERE detail.NPRO = produit.NPRO
AND detail.NCOM = '30195'
```

| HT | TTC |
|---:|----:|
| 4050.0 | 4860.0 |

> **`sum(PRIX) * sum(QCOM)` est faux :** (125 + 135 + 145) × (10 + 10 + 10) = 12150. Il faut d'abord multiplier **sur chaque ligne**, puis additionner les résultats : `sum(PRIX * QCOM)`.

### Q.9.6. Affichez les produits dont le prix est inférieur à 100 et le stock est supérieur à 30.

```sql
SELECT LIBELLE, PRIX, QSTOCK
FROM produit
WHERE PRIX < 100
AND QSTOCK > 30
```

| LIBELLE | PRIX | QSTOCK |
|---------|-----:|-------:|
| CHEV. SAPIN 200x6x2 | 75.0 | 45 |
| POINTE ACIER 60 (1K) | 95.0 | 134 |
| CHEV. SAPIN 200x6x4 | 46.0 | 50 |
| CHEV. SAPIN 200x5x4 | 48.0 | 60 |

> CHEV. SAPIN 200x4x4 (prix 47, stock 30) n'apparaît pas : son stock n'est pas **strictement** supérieur à 30.

### Q.9.7. Affichez tous les produits (nom, prix, quantité) commandés par le client 'FERARD', par ordre croissant de n° de commande puis par ordre alphabétique sur le nom de produit.

Il faut les 4 tables : le nom du client (`client`) → ses commandes (`commande`) → les lignes de ces commandes (`detail`) → le nom et le prix des produits (`produit`).

```sql
SELECT client.NCLI, NOM, commande.NCOM, DATECOM, LIBELLE, PRIX, QCOM
FROM client, commande, detail, produit
WHERE client.NCLI = commande.NCLI
AND commande.NCOM = detail.NCOM
AND detail.NPRO = produit.NPRO
AND NOM = 'FERARD'
ORDER BY commande.NCOM, LIBELLE
```

Résultat : 25 lignes. Début du résultat :

| NCLI | NOM | NCOM | DATECOM | LIBELLE | PRIX | QCOM |
|------|-----|------|---------|---------|-----:|-----:|
| C400 | FERARD | 30179 | 2008-12-22 | CHEV. SAPIN 200x6x2 | 75.0 | 60 |
| C400 | FERARD | 30179 | 2008-12-22 | POINTE ACIER 60 (1K) | 95.0 | 20 |
| C400 | FERARD | 30184 | 2008-12-23 | CHEV. SAPIN 400x6x4 | 220.0 | 120 |
| C400 | FERARD | 30184 | 2008-12-23 | POINTE ACIER 45 (1K) | 105.0 | 20 |
| C400 | FERARD | 30186 | 2009-01-02 | POINTE ACIER 45 (1K) | 105.0 | 3 |
| A114 | FERARD | 30205 | 2020-04-03 | CHEV. SAPIN 200x4x4 | 47.0 | 200 |
| A114 | FERARD | 30205 | 2020-04-03 | CHEV. SAPIN 200x6x4 | 46.0 | 200 |
| A114 | FERARD | 30205 | 2020-04-03 | PL. HETRE 200x30x2 | 196.0 | 10000 |
| ... | | | | | | |

> **Il y a deux clients FERARD dans cette base** : C400 (Poitiers) et A114 (Namur). La requête affiche les produits commandés par **les deux**. C'est pour cela qu'on affiche aussi client.NCLI : sans lui, on ne saurait pas quelle ligne appartient à quel client. Pour un seul des deux, on filtre sur la clé primaire : `AND client.NCLI = 'C400'`.

> **`ORDER BY commande.NCOM, LIBELLE`** : on trie d'abord par numéro de commande ; le nom de produit ne sert qu'à départager les lignes d'une même commande.

### Q.9.8. Donnez pour chaque produit la liste des localités dans lesquelles ce produit est commandé en plus de 50 unités (= au total pour la localité).

```sql
SELECT NPRO, LOCALITE, sum(QCOM)
FROM client, commande, detail
WHERE client.NCLI = commande.NCLI
AND commande.NCOM = detail.NCOM
GROUP BY NPRO, LOCALITE
HAVING sum(QCOM) > 50
ORDER BY NPRO, LOCALITE
```

Résultat : 58 lignes. Début du résultat :

| NPRO | LOCALITE | sum(QCOM) |
|------|----------|----------:|
| CS262 | Poitiers | 60 |
| CS263 | Geneve | 1500 |
| CS263 | Namur | 2100 |
| CS263 | Paris | 3030 |
| CS263 | Poitiers | 1300 |
| CS263 | Toulouse | 280 |
| ... | | |

> **Un groupe = un couple (produit, localité)** : `GROUP BY NPRO, LOCALITE`. On additionne les quantités de toutes les commandes de ce produit passées par des clients de cette localité.

> **`HAVING` et pas `WHERE`** : la condition porte sur un total (« au total pour la localité »). Le total n'existe qu'après le regroupement : il ne peut pas être dans le `WHERE`. Avec `WHERE QCOM > 50`, on garderait les **lignes** de plus de 50 unités, ce qui est une autre question.

### Q.9.9. Quels sont les numéros des produits qui ont été commandés à la fois le 7/11/2020 et le 8/12/2020 ?

```sql
SELECT DISTINCT NPRO
FROM commande, detail
WHERE commande.NCOM = detail.NCOM
AND DATECOM = '2020-11-07'
AND NPRO IN (SELECT NPRO
             FROM commande, detail
             WHERE commande.NCOM = detail.NCOM
             AND DATECOM = '2020-12-08')
```

| NPRO |
|------|
| CS263 |
| CS265 |
| CS266 |
| CS267 |
| PH250 |
| PS300 |

> 1. La sous-requête donne la liste des produits commandés le 8/12/2020.
> 2. La requête principale prend les produits commandés le 7/11/2020 et garde ceux qui sont **aussi** dans cette liste.
>
> PA47, PA48 et PA49 ont été commandés le 7/11 mais pas le 8/12 : ils sont éliminés.

> **Piège :** `WHERE DATECOM = '2020-11-07' AND DATECOM = '2020-12-08'` ne renvoie **rien**. Le `WHERE` regarde une ligne à la fois, et une commande n'a qu'une date. « À la fois » porte sur deux lignes différentes du même produit : il faut une sous-requête.

> **`DISTINCT`** : si un produit avait été commandé dans deux commandes différentes le 7/11, il apparaîtrait deux fois. Ce n'est pas le cas ici, mais le `DISTINCT` protège la requête.

> **Autre écriture, avec `INTERSECT`** (l'intersection de deux listes) :
>
> ```sql
> SELECT NPRO FROM commande, detail
> WHERE commande.NCOM = detail.NCOM AND DATECOM = '2020-11-07'
> INTERSECT
> SELECT NPRO FROM commande, detail
> WHERE commande.NCOM = detail.NCOM AND DATECOM = '2020-12-08'
> ```
{:.further}


### Q.9.10. Quels sont les libellés des produits qui ont été commandés à la fois le 7/11/2020 et le 8/12/2020 ?

On reprend la Q.9.9 en ajoutant la table `produit` dans la requête principale :

```sql
SELECT DISTINCT produit.NPRO, LIBELLE
FROM commande, detail, produit
WHERE commande.NCOM = detail.NCOM
AND detail.NPRO = produit.NPRO
AND DATECOM = '2020-11-07'
AND produit.NPRO IN (SELECT NPRO
                     FROM commande, detail
                     WHERE commande.NCOM = detail.NCOM
                     AND DATECOM = '2020-12-08')
```

| NPRO | LIBELLE |
|------|---------|
| CS263 | CHEV. SAPIN 200x6x4 |
| CS265 | CHEV. SAPIN 200x4x4 |
| CS266 | CHEV. SAPIN 200x3x4 |
| CS267 | CHEV. SAPIN 200x5x4 |
| PH250 | PL. HETRE 200x25x2 |
| PS300 | PL. SAPIN 200x30x2 |

> **`produit.NPRO` et pas `NPRO`** dans la requête principale : la colonne NPRO existe dans `detail` et dans `produit`. Sans préciser la table, SQLite renvoie l'erreur *ambiguous column name: NPRO*. Dans la sous-requête, il n'y a que `commande` et `detail` : NPRO n'existe que dans `detail`, il n'y a pas d'ambiguïté.

> **La sous-requête ne change pas** : elle renvoie une liste de numéros, c'est tout ce dont on a besoin pour le `IN`. Il ne faut pas y ajouter `produit`.

### Q.9.11. Quel est le produit dont la quantité en stock est la plus faible ?

```sql
SELECT LIBELLE, QSTOCK
FROM produit
WHERE QSTOCK IN (SELECT min(QSTOCK) FROM produit)
```

| LIBELLE | QSTOCK |
|---------|-------:|
| CHEV. SAPIN 200x3x4 | 20 |
| POINTE ACIER 49 (1K) | 20 |
| PL. HETRE 200x30x2 | 20 |
| PL. SAPIN 200x30x2 | 20 |

> **4 produits sont à égalité** avec un stock de 20. La question dit « le produit », mais la bonne réponse est de les afficher tous.

> **Piège :** la requête
> ```sql
> SELECT LIBELLE, min(QSTOCK)
> FROM produit
> ```
>
> n'affiche qu'**un seul** produit (CHEV. SAPIN 200x3x4), alors qu'il y en a 4 : SQLite choisit une ligne parmi les ex aequo. Et elle ne marche qu'en SQLite (voir la requête 3.1). La sous-requête est la seule méthode correcte.

### Q.9.12. Donnez pour chaque produit du magasin la quantité totale commandée.

« Pour chaque produit » → `GROUP BY` sur le produit ; « quantité totale » → `sum(QCOM)`.

```sql
SELECT produit.NPRO, LIBELLE, sum(QCOM)
FROM produit, detail
WHERE produit.NPRO = detail.NPRO
GROUP BY produit.NPRO, LIBELLE
```

Résultat : 18 lignes.

| NPRO | LIBELLE | sum(QCOM) |
|------|---------|----------:|
| CS262 | CHEV. SAPIN 200x6x2 | 70 |
| CS263 | CHEV. SAPIN 200x6x4 | 8210 |
| CS265 | CHEV. SAPIN 200x4x4 | 4230 |
| CS266 | CHEV. SAPIN 200x3x4 | 2800 |
| CS267 | CHEV. SAPIN 200x5x4 | 740 |
| CS464 | CHEV. SAPIN 400x6x4 | 585 |
| PA45 | POINTE ACIER 45 (1K) | 45 |
| PA46 | POINTE ACIER 46 (1K) | 420 |
| PA47 | POINTE ACIER 47 (1K) | 420 |
| PA48 | POINTE ACIER 48 (1K) | 420 |
| PA49 | POINTE ACIER 49 (1K) | 1310 |
| PA60 | POINTE ACIER 60 (1K) | 135 |
| PH222 | PL. HETRE 200x20x2 | 92 |
| PH250 | PL. HETRE 200x25x2 | 45010 |
| PH300 | PL. HETRE 200x30x2 | 64010 |
| PS222 | PL. SAPIN 200x20x2 | 600 |
| PS250 | PL. SAPIN 200x25x2 | 31010 |
| PS300 | PL. SAPIN 200x30x2 | 46010 |

> **`produit.NPRO`** : la colonne existe dans les deux tables, il faut préciser laquelle (voir Q.9.10).

> **Le magasin a 19 produits, mais le résultat n'a que 18 lignes.** Le produit CS264 n'a jamais été commandé : il n'a aucune ligne dans `detail`, donc la jointure l'élimine. Or la question dit « pour **chaque** produit du magasin ».

> CS263 et CS264 ont le **même libellé** (CHEV. SAPIN 200x6x4) mais des prix différents. C'est pour cela qu'on préférera regrouper par numéro de produit, plutôt que par libellé.

---

[← Exercice 8]({{ '/teaching/programming-databases/correction-td/td-8.html' | relative_url }}) · [Exercice 10 →]({{ '/teaching/programming-databases/correction-td/td-8-exo-10.html' | relative_url }})
