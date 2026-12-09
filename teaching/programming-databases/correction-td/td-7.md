---
layout: page
title: Correction de TD – TD 7
# Keeps "Teaching" highlighted in the menu on this page
parent: /teaching.html
---
# TD de Bases de Données : corrections des exercices 6 et 7

Base utilisée : `client_commande`

*Auteurs des corrections : Liliana Ibanescu, Cristina Manfredotti (2010–2020) - remarques et détails rajoutés par Joseph Allyndrée*

Base utilisée : `client_commande`
Les tables de la base et les colonnes qui les relient :

```
client ──NCLI── commande ──NCOM── detail ──NPRO── produit
```

Les résultats indiqués partent du contenu d'origine de la base (fichier `client_commande.sqlite`).

> **Avant de commencer : ces exercices modifient la base.**
>
> - Jusqu'ici, les requêtes (`SELECT`) ne faisaient que lire la base. Les instructions des exercices 6 et 7 (`INSERT`, `UPDATE`, `DELETE`) la **modifient**, et il n'y a pas de bouton « annuler ». Travaillez sur une **copie** de `client_commande.sqlite`, et exécutez les instructions **une par une**.
> - Les modifications s'accumulent. Par exemple, après la requête 6.1, le stock de PH222 n'est plus 782 mais 772 : les résultats des questions suivantes changent si vous avez déjà exécuté les précédentes. Pour revenir à l'état d'origine, reprenez une nouvelle copie du fichier.
> - SQLite ne vérifie les clés étrangères que si on les active. Selon l'outil, elles sont activées ou non par défaut (le terminal `sqlite3` ne les active pas). Pour être sûr, exécutez d'abord :
>
>   ```sql
>   PRAGMA foreign_keys = ON;
>   ```

---

## Exercice 6 : requêtes de mise à jour

Il y a trois instructions pour modifier le contenu d'une table :

| Instruction | Ce qu'elle fait | Syntaxe |
|-------------|-----------------|---------|
| `INSERT` | ajoute une ligne | `INSERT INTO table (col1, col2, ...) VALUES (val1, val2, ...)` |
| `UPDATE` | modifie des valeurs dans les lignes existantes | `UPDATE table SET col = valeur WHERE condition` |
| `DELETE` | supprime des lignes | `DELETE FROM table WHERE condition` |

Chaque instruction porte sur **une seule table**. Le `WHERE` d'un `UPDATE` ou d'un `DELETE` fonctionne comme celui d'un `SELECT` : il désigne les lignes concernées.

> **Attention au `WHERE` :** sans `WHERE`, un `UPDATE` ou un `DELETE` porte sur **toutes les lignes** de la table. `UPDATE client SET COMPTE = 200` modifie les 16 clients, et `DELETE FROM detail` vide la table `detail`.
>
> **Le bon réflexe :** avant un `UPDATE` ou un `DELETE`, exécutez un `SELECT` avec le **même** `WHERE`. Vous voyez ainsi exactement les lignes qui vont être modifiées ou supprimées.

### Exercice 6a : exemples de requêtes

#### Requête 6.1

```sql
UPDATE produit
SET QSTOCK = QSTOCK - 10
WHERE NPRO = 'PH222'
```

**Ce que fait la requête :** elle diminue de 10 unités le stock du produit PH222. Le stock passe de 782 à 772 (1 ligne modifiée).

> `QSTOCK = QSTOCK - 10` se lit « la nouvelle valeur de QSTOCK est l'ancienne valeur moins 10 ». À droite du `=`, QSTOCK désigne la valeur **avant** la modification.
>
> Chaque exécution retire 10 unités de plus : si vous exécutez la requête deux fois, le stock passe à 762.

#### Requête 6.2

```sql
UPDATE client
SET CAT = 'A1'
WHERE CAT IS NULL
```

**Ce que fait la requête :** tous les clients qui n'ont pas de catégorie (CAT vaut NULL) reçoivent la catégorie 'A1'. Deux lignes sont modifiées : D063 (MERCIER) et K729 (NEUMAN).

> **`IS NULL` et non `= NULL` :** NULL n'est pas une valeur mais l'**absence** de valeur. Une comparaison avec NULL (`CAT = NULL`) n'est jamais vraie, même quand CAT est vide. `WHERE CAT = NULL` ne provoque pas d'erreur, mais il ne modifie **aucune** ligne. Pour tester l'absence de valeur, on écrit `IS NULL` (et `IS NOT NULL` pour l'inverse).
>
> **Pour remettre une valeur à NULL**, on écrit en revanche `= NULL` dans le `SET`, car ce `=` n'est pas une comparaison mais une affectation :
>
> ```sql
> UPDATE client
> SET CAT = NULL
> WHERE NCLI = 'K111'
> ```

#### Requête 6.3

```sql
INSERT INTO produit (NPRO, LIBELLE, PRIX, QSTOCK)
VALUES ('PH122', 'PL HETRE 100x20x2', '120', '500')
```

**Ce que fait la requête :** elle ajoute une ligne dans la table `produit` : le produit PH122, de libellé 'PL HETRE 100x20x2', de prix 120 et de stock 500.

> **Les colonnes et les valeurs se correspondent dans l'ordre :** la 1ʳᵉ valeur va dans la 1ʳᵉ colonne de la liste (NPRO), la 2ᵉ dans la 2ᵉ (LIBELLE), etc. Il faut autant de valeurs que de colonnes.

> **`'120'` ou `120` ?** Les guillemets indiquent du texte. Ici, SQLite convertit `'120'` et `'500'` en nombres, car les colonnes PRIX et QSTOCK sont déclarées numériques (REAL et INTEGER). Mais il vaut mieux écrire les nombres **sans guillemets** : `VALUES ('PH122', 'PL HETRE 100x20x2', 120, 500)`. Les guillemets sont obligatoires pour les valeurs textuelles (NPRO, LIBELLE).

> Si on exécute la requête une deuxième fois, on obtient l'erreur *UNIQUE constraint failed: produit.NPRO* : le produit PH122 existe déjà, et NPRO est la clé primaire de `produit` (voir l'exercice 7).

#### Requête 6.4

```sql
DELETE FROM detail
WHERE NCOM = '30188'
```

**Ce que fait la requête :** elle supprime de la table `detail` toutes les lignes de la commande 30188, c'est-à-dire les 4 produits de cette commande (CS464, PA45, PA60 et PH222).

#### Requête 6.5

```sql
DELETE FROM commande
WHERE NCOM = '30188'
```

**Ce que fait la requête :** elle supprime de la table `commande` la ligne de la commande 30188 (1 ligne).

> Les requêtes 6.4 et 6.5 suppriment à elles deux la commande 30188 : d'abord ses lignes de détail, ensuite la commande elle-même. L'ordre n'est pas un hasard : voir Q.R.1 ci-dessous et Q.7.5.

### Exercice 6b : requêtes sur la BD client_commande

#### Q.6.4. Mettez à jour le compte du client 'FRANCK' : sa commande est de 2300 et il a payé 2500.

On cherche d'abord le numéro du client et son compte actuel :

```sql
SELECT NCLI, NOM, COMPTE
FROM client
WHERE NOM = 'FRANCK'
```

| NCLI | NOM    | COMPTE |
|------|--------|-------:|
| L422 | FRANCK | 0.00 |

Puis on met à jour le compte :

```sql
UPDATE client
SET COMPTE = COMPTE - 2300 + 2500
WHERE NCLI = 'L422'
```

Résultat : 1 ligne modifiée, le compte de FRANCK passe de 0.00 à 200.00.

> **Le sens du compte :** le compte d'un client **diminue** quand il commande (il doit de l'argent) et **augmente** quand il paie. Un compte négatif signifie que le client doit de l'argent ; ici, FRANCK a payé 200 de plus que sa commande, son compte est donc de +200.

> **Pourquoi `COMPTE - 2300 + 2500` et pas `COMPTE = 2500 - 2300` ?** `SET COMPTE = 2500 - 2300` **remplace** le compte par 200 et efface tout ce qui y était avant. Ici, les deux écritures donnent 200, mais seulement parce que le compte de FRANCK valait 0. Pour GOFFIN, dont le compte est de -3200, la bonne réponse serait -3200 - 2300 + 2500 = -3000, et non 200. On part toujours de l'ancienne valeur, comme dans la requête 6.1.

> **Pourquoi `WHERE NCLI = 'L422'` et pas `WHERE NOM = 'FRANCK'` ?** Le nom n'est pas unique : la base contient deux clients MERCIER. Si plusieurs clients s'appelaient FRANCK, `WHERE NOM = 'FRANCK'` modifierait le compte de **tous** ces clients. Le numéro de client NCLI est la clé primaire : il désigne un client et un seul. Ici, il n'y a qu'un FRANCK et les deux écritures donnent le même résultat, mais il faut prendre l'habitude de désigner une ligne par sa clé primaire.

> **Piège : un `UPDATE` qui ne trouve aucune ligne ne provoque pas d'erreur.** L'ancienne correction de cette question écrivait `WHERE NCLI = 'W100'`. Or il n'y a pas de client W100 dans cette base : la requête s'exécute « sans problème », mais elle modifie **0 ligne**. Vérifiez toujours le nombre de lignes modifiées (ou faites le `SELECT` avant), c'est pourquoi on a cherché le NCLI de FRANCK avant d'écrire l'`UPDATE`.

#### Q.6.5. Ajoutez un nouveau produit, 'PL CHENE 200x20x2', dont le stock initial est de 500 unités et le prix à l'unité est 120.

```sql
INSERT INTO produit (NPRO, LIBELLE, PRIX, QSTOCK)
VALUES ('PC222', 'PL CHENE 200x20x2', 120, 500)
```

Résultat : 1 ligne ajoutée dans `produit`.

> **D'où vient 'PC222' ?** L'énoncé ne donne pas de numéro de produit, mais NPRO est la clé primaire de `produit` : on est **obligé** d'en donner un, et il doit être libre. Sans NPRO, on obtient l'erreur *NOT NULL constraint failed: produit.NPRO*.
>
> On choisit un numéro en suivant la logique des numéros existants : P pour planche, la première lettre du bois (S pour sapin, H pour hêtre, donc C pour chêne), puis les dimensions (200x20x2 → 222). PS222 est la planche de sapin 200x20x2, PH222 celle de hêtre : la planche de chêne devient PC222. N'importe quel numéro libre serait accepté par la base, mais un numéro cohérent est plus facile à lire.
>
> Pour vérifier que le numéro est libre, `SELECT * FROM produit WHERE NPRO = 'PC222'` doit renvoyer 0 ligne.

#### Q.6.6. Corrigez la quantité commandée du produit 'PA60' dans la commande '30185' : elle est de 10 unités.

```sql
UPDATE detail
SET QCOM = 10
WHERE NCOM = '30185'
AND NPRO = 'PA60'
```

Résultat : 1 ligne modifiée, la quantité passe de 15 à 10.

> **Les deux conditions sont indispensables.** Une ligne de `detail` est identifiée par le **couple** (NCOM, NPRO), sa clé primaire.

> **« Corriger », c'est un `UPDATE`.** La ligne existe déjà, on change une de ses valeurs. Un `INSERT` du couple (30185, PA60) échouerait, car ce couple existe déjà (*UNIQUE constraint failed*, voir Q.7.3).

#### Q.6.7. Le client 'FERARD' ajoute à sa commande du 2/01/2009 cinq unités du produit 'PL. HETRE 200x20x2'.

L'énoncé donne le nom du client, la date et le libellé du produit, mais pour modifier la base il faut des **clés** : le numéro de la commande et le numéro du produit. On procède en plusieurs étapes.

**1. Retrouver le numéro du client, son compte et le numéro de la commande :**

```sql
SELECT client.NCLI, NOM, COMPTE, NCOM
FROM client, commande
WHERE client.NCLI = commande.NCLI
AND NOM = 'FERARD'
AND DATECOM = '2009-01-02'
```

| NCLI | NOM    | COMPTE | NCOM  |
|------|--------|-------:|-------|
| C400 | FERARD | 350.00 | 30186 |

**2. Retrouver le numéro du produit, son prix et son stock :**

```sql
SELECT NPRO, PRIX, QSTOCK
FROM produit
WHERE LIBELLE = 'PL. HETRE 200x20x2'
```

| NPRO  | PRIX   | QSTOCK |
|-------|-------:|-------:|
| PH222 | 230.00 | 782 |

**3. Ajouter le produit à la commande** (une nouvelle ligne dans `detail`) :

```sql
INSERT INTO detail (NCOM, NPRO, QCOM)
VALUES ('30186', 'PH222', 5)
```

**4. Mettre à jour le stock du produit** (stock = stock − 5) :

```sql
UPDATE produit
SET QSTOCK = QSTOCK - 5
WHERE NPRO = 'PH222'
```

**5. Mettre à jour le compte du client** (compte = compte − 5 × prix) :

```sql
UPDATE client
SET COMPTE = COMPTE - 5*230
WHERE NCLI = 'C400'
```

Résultat sur la base d'origine :

| Table     | Ligne          | Avant  | Après |
|-----------|----------------|-------:|------:|
| `detail`  | (30186, PH222) | n'existait pas | QCOM = 5 |
| `produit` | PH222          | QSTOCK = 782 | QSTOCK = 777 |
| `client`  | C400           | COMPTE = 350.00 | COMPTE = -800.00 |

(Si vous avez exécuté la requête 6.1 avant, le stock de PH222 passe de 772 à 767.)

> **Pourquoi plusieurs instructions ?** Une instruction `INSERT`, `UPDATE` ou `DELETE` ne modifie qu'**une seule table**. Ici, trois tables changent (`detail`, `produit`, `client`) : il faut donc au moins trois instructions. Les `SELECT` des étapes 1 et 2 ne modifient rien, ils servent à trouver les valeurs à utiliser.

> **Pourquoi un `INSERT` et pas un `UPDATE` à l'étape 3 ?** « Ajouter à sa commande » un produit qui n'y était pas, c'est ajouter une ligne dans `detail`. On a vérifié que la commande 30186 ne contenait pas encore PH222 (elle ne contient que PA45). Si le produit y avait déjà été, l'`INSERT` aurait échoué (*UNIQUE constraint failed: detail.NCOM, detail.NPRO*) et il aurait fallu augmenter la quantité existante : `UPDATE detail SET QCOM = QCOM + 5 WHERE NCOM = '30186' AND NPRO = 'PH222'`.

> **Le libellé doit être écrit exactement.** Avec `=`, la comparaison est exacte : `LIBELLE = 'PL HETRE 200x20x2'` (sans le point après PL) renvoie 0 ligne.

> **Sans recopier les valeurs à la main :** on peut aussi mettre les `SELECT` des étapes 1 et 2 directement dans les instructions, comme sous-requêtes (exercice 4). Par exemple, pour l'étape 3 :
>
> ```sql
> INSERT INTO detail (NCOM, NPRO, QCOM)
> VALUES ((SELECT NCOM FROM client, commande
>          WHERE client.NCLI = commande.NCLI
>          AND NOM = 'FERARD' AND DATECOM = '2009-01-02'),
>         (SELECT NPRO FROM produit WHERE LIBELLE = 'PL. HETRE 200x20x2'),
>         5)
> ```
>
> Le résultat est le même. Il faut toujours trois instructions, une par table modifiée.

### Questions de révision

#### Q.R.1. Est-ce que la requête 6.5 peut être exécutée avant la requête 6.4 ?

```sql
DELETE FROM commande  -- requête 6.5
WHERE NCOM = '30188';
DELETE FROM detail    -- requête 6.4
WHERE NCOM = '30188'
```

**Non.** Le premier `DELETE` échoue avec l'erreur *FOREIGN KEY constraint failed*.

Les 4 lignes de `detail` de la commande 30188 font référence à cette commande (la colonne `detail.NCOM` est une clé étrangère vers `commande.NCOM`, voir l'exercice 7). Tant qu'elles existent, la commande ne peut pas être supprimée : sinon, ces lignes désigneraient une commande qui n'existe plus. Il faut donc d'abord supprimer les lignes de `detail` (requête 6.4), **puis** la commande (requête 6.5).

> **Pour tester :** si vous avez déjà exécuté les requêtes 6.4 et 6.5, la commande 30188 n'existe plus. Remettez-la d'abord dans la base :
>
> ```sql
> INSERT INTO commande (NCOM, NCLI, DATECOM) VALUES
> ('30188', 'B512', '2009-01-03');
> INSERT INTO detail (NCOM, NPRO, QCOM) VALUES
> ('30188', 'CS464', 180),
> ('30188', 'PA45', 22),
> ('30188', 'PA60', 70),
> ('30188', 'PH222', 92);
> ```
>
> Ici aussi, l'ordre compte, mais dans l'autre sens : pour **ajouter**, on commence par la commande, puis ses lignes de détail. Insérer d'abord les lignes de `detail` provoque *FOREIGN KEY constraint failed*, car la commande 30188 n'existe pas encore. Le `VALUES` à plusieurs parenthèses ajoute plusieurs lignes en une seule instruction.

> **Piège :** si les clés étrangères ne sont pas activées (`PRAGMA foreign_keys = ON`), SQLite ne vérifie rien : la requête 6.5 s'exécute avant la 6.4 sans erreur. On obtient alors 4 lignes de `detail` qui désignent une commande qui n'existe plus. La base accepte, mais elle est incohérente.

---

## Exercice 7 : contraintes d'intégrité

Une **contrainte d'intégrité** est une règle que la base vérifie à chaque modification et qui l'empêche de devenir incohérente. Dans cet exercice, on en utilise deux :

- **la clé primaire** : la colonne (ou le groupe de colonnes) qui identifie chaque ligne de la table. Sa valeur est **unique** (pas de doublon) et **jamais NULL**. Exemple : `client.NCLI`.
- **la clé étrangère** : une colonne dont chaque valeur doit exister dans la clé primaire d'une autre table, la table **parent**. Elle n'identifie pas la ligne, elle fait le **lien** avec une autre table, et elle n'est pas unique : C400 apparaît 3 fois dans `commande.NCLI`. Exemple : `commande.NCLI`, qui fait référence à `client.NCLI`.

(Les colonnes déclarées `NOT NULL`, comme PRIX ou QCOM, sont une troisième contrainte : on ne peut pas les laisser vides.)

### La méthode : une question pour chaque opération

> On ne veut ni créer de doublons, ni créer de lignes qui pointent dans le vide.
{: .important}

**INSERT : « est-ce que je peux exister ? »** Une ligne peut être ajoutée si :

1. sa **clé primaire est libre** : la valeur n'est pas déjà prise ;
2. chaque **clé étrangère pointe vers quelque chose qui existe** : le parent est déjà là.

**DELETE : « est-ce que quelqu'un dépend de moi ? »** Une ligne peut être supprimée si **aucune autre ligne ne pointe vers elle** par une clé étrangère. C'est tout : la clé primaire ne compte pas pour un `DELETE`.

**Qui dépend de qui ?** La flèche part de l'enfant (la table qui contient la clé étrangère) et va vers le parent (la table référencée) :

```
client  <──NCLI──  commande  <──NCOM──  detail  ──NPRO──>  produit
```

- `commande` dépend de `client` (`commande.NCLI` → `client.NCLI`) ;
- `detail` dépend de `commande` (`detail.NCOM` → `commande.NCOM`) ;
- `detail` dépend de `produit` (`detail.NPRO` → `produit.NPRO`) ;
- personne ne dépend de `detail`.

| Opération | On regarde | La question |
|-----------|------------|-------------|
| `INSERT` | la clé primaire, et les flèches qui **partent** de la table | ma clé est-elle libre ? mes parents existent-ils ? |
| `DELETE` | les flèches qui **arrivent** sur la table | ai-je des enfants ? |

### Exercice 7a : retrouvez la clé primaire de chaque table

| Table      | Clé primaire   | Type |
|------------|----------------|------|
| `client`   | NCLI           | TEXT |
| `commande` | NCOM           | TEXT |
| `detail`   | (NCOM, NPRO)   | TEXT, TEXT |
| `produit`  | NPRO           | TEXT |

> **La clé de `detail` est un couple.** Ce n'est pas chaque colonne qui est unique, mais la **combinaison** des deux : la commande 30188 apparaît 4 fois dans `detail`, le produit PH222 apparaît 1 fois, mais le couple (30188, PH222) ne peut apparaître qu'une seule fois. Autrement dit, un même produit ne peut figurer qu'une fois dans une même commande.

### Exercice 7b : questions

> **INSERT avec la méthode :**
>
> - pour un `INSERT`, la clé primaire est à vérifier dans toutes les tables (pour `detail`, c'est le couple (NCOM, NPRO) qui doit être libre, Q.7.3) ; seules les tables qui ont une clé étrangère (`commande`, `detail`) ont en plus des parents à vérifier ; `client` et `produit` n'en ont pas, seule leur clé primaire compte (Q.7.1, Q.7.4).
{: .important}

#### Q.7.1. Est-il possible d'ajouter un client ayant le même nom qu'un client déjà présent dans la base de données ?

**Oui.**

`INSERT` dans `client` → « est-ce que je peux exister ? »

1. Clé primaire libre ? La clé primaire est NCLI, **pas** NOM. Il suffit de choisir un NCLI qui n'existe pas encore : le nom, lui, peut être déjà pris.
2. Clé étrangère ? `client` n'en a pas : rien à vérifier.

La base contient d'ailleurs déjà deux clients MERCIER :

```sql
SELECT NCLI, NOM, LOCALITE
FROM client
WHERE NOM = 'MERCIER'
```

| NCLI | NOM     | LOCALITE |
|------|---------|----------|
| C123 | MERCIER | Namur    |
| D063 | MERCIER | Toulouse |

Exemple (Z999 est un NCLI libre) :

```sql
INSERT INTO client (NCLI, NOM, ADRESSE, LOCALITE, CAT, COMPTE)
VALUES ('Z999', 'MERCIER', '1, r. Exemple', 'Paris', NULL, 0)
```

> C'est justement pour cela que le nom ne peut pas servir de clé : deux personnes peuvent avoir le même nom. En revanche, un nouveau client avec `NCLI = 'C123'` serait refusé (*UNIQUE constraint failed: client.NCLI*), quel que soit son nom.

#### Q.7.2. Est-il possible d'ajouter une commande ayant pour numéro '30179' (une commande existante), pour client 'C400' (un client existant) et pour date le 04/01/2012 (une nouvelle date) ?

**Non.**

`INSERT` dans `commande` → « est-ce que je peux exister ? »

1. Clé primaire libre ? NCOM = '30179' est **déjà pris**. → **non**
2. Clé étrangère : NCLI = 'C400' existe dans `client`. → ok

Le parent existe, mais la clé primaire est déjà prise. Les **deux** conditions doivent être vraies.

```sql
INSERT INTO commande (NCOM, NCLI, DATECOM)
VALUES ('30179', 'C400', '2012-01-04')
```

Erreur : *UNIQUE constraint failed: commande.NCOM*.

> La nouvelle date ne change rien : DATECOM n'est pas une clé. Ce qui compte, c'est uniquement la valeur de la clé primaire NCOM. Pour enregistrer cette commande, il faut lui donner un numéro libre.

#### Q.7.3. Est-il possible d'ajouter à la commande '30188' le produit 'PS222' ? Et le produit 'PH222' ?

`INSERT` dans `detail` → « est-ce que je peux exister ? » La clé primaire de `detail` est le couple (NCOM, NPRO). Voici les lignes actuelles de la commande 30188 :

```sql
SELECT * FROM detail WHERE NCOM = '30188'
```

| NCOM  | NPRO  | QCOM |
|-------|-------|-----:|
| 30188 | CS464 | 180 |
| 30188 | PA45  | 22  |
| 30188 | PA60  | 70  |
| 30188 | PH222 | 92  |

**PS222 : oui.**

1. Clé primaire libre ? Le couple (30188, PS222) n'est pas dans `detail`. → ok
2. Clés étrangères : la commande 30188 existe dans `commande`, le produit PS222 existe dans `produit`. → ok

```sql
INSERT INTO detail (NCOM, NPRO, QCOM)
VALUES ('30188', 'PS222', 10)
```

**PH222 : non.**

1. Clé primaire libre ? Le couple (30188, PH222) est **déjà** dans `detail`. → **non**

```sql
INSERT INTO detail (NCOM, NPRO, QCOM)
VALUES ('30188', 'PH222', 10)
```

Erreur : *UNIQUE constraint failed: detail.NCOM, detail.NPRO*.

> **Et pour commander plus de PH222 ?** On ne crée pas de doublon : on modifie la quantité de la ligne qui existe (comme en Q.6.6).
>
> ```sql
> UPDATE detail
> SET QCOM = QCOM + 10
> WHERE NCOM = '30188' AND NPRO = 'PH222'
> ```

#### Q.7.4. Est-il possible d'ajouter un produit dont le numéro est 'PH222' et le libellé 'Planche' ?

**Non.**

`INSERT` dans `produit` → « est-ce que je peux exister ? »

1. Clé primaire libre ? NPRO = 'PH222' est **déjà pris** (c'est la planche de hêtre 200x20x2). → **non**
2. Clé étrangère ? `produit` n'en a pas : rien à vérifier.

```sql
INSERT INTO produit (NPRO, LIBELLE, PRIX, QSTOCK)
VALUES ('PH222', 'Planche', 100, 10)
```

Erreur : *UNIQUE constraint failed: produit.NPRO*.


### Exercice 7c : retrouvez les clés étrangères de chaque table

| Table      | Clé étrangère | Table parent | Colonne référencée |
|------------|---------------|--------------|--------------------|
| `client`   | aucune        |              |                    |
| `commande` | NCLI          | `client`     | NCLI               |
| `detail`   | NCOM          | `commande`   | NCOM               |
| `detail`   | NPRO          | `produit`    | NPRO               |
| `produit`  | aucune        |              |                    |

> **Les colonnes NCOM et NPRO de `detail` sont à la fois clé primaire et clés étrangères.** Ensemble, elles forment la clé primaire de `detail` (le couple est unique) ; séparément, chacune est une clé étrangère vers sa table parent (chaque valeur doit exister dans le parent). Les deux rôles sont indépendants.

> **DELETE avec la méthode :**
>
> - pour un `DELETE`, une table référencée par une clé étrangère (`client`, `commande`, `produit`) peut avoir des enfants à vérifier ; `detail` n'est référencée par personne, on peut toujours en supprimer des lignes (Q.7.6).
{: .important}

#### Q.7.5. Quelle est la liste des mises à jour à faire pour supprimer la commande '30179' ?

`DELETE` dans `commande` → « est-ce que quelqu'un dépend de moi ? » Qui pointe vers `commande` ? La table `detail`, par sa colonne NCOM :

```sql
SELECT * FROM detail WHERE NCOM = '30179'
```

| NCOM  | NPRO  | QCOM |
|-------|-------|-----:|
| 30179 | CS262 | 60 |
| 30179 | PA60  | 20 |

Deux lignes de `detail` dépendent de la commande : on ne peut pas la supprimer tout de suite. Et ces deux lignes, quelqu'un dépend-il d'elles ? Non : personne ne pointe vers `detail`. On peut donc les supprimer.

**Réponse : d'abord les enfants, ensuite le parent.**

```sql
-- 1. supprimer les lignes de la commande dans detail (2 lignes)
DELETE FROM detail   WHERE NCOM = '30179';
-- 2. supprimer la commande (1 ligne)
DELETE FROM commande WHERE NCOM = '30179';
```

> **L'ordre est important.** Si on supprime d'abord la commande, le `DELETE` échoue (*FOREIGN KEY constraint failed*), car les deux lignes de `detail` en dépendent encore. C'est exactement la situation des requêtes 6.4 et 6.5 (Q.R.1 de l'exercice 6).

> **Et le client C400 ?** La commande pointe vers lui, mais c'est la commande qui dépend du client, pas l'inverse : on n'y touche pas, FERARD reste dans la base (avec ses deux autres commandes).
>
> **Et les produits CS262 et PA60 ?** Même raisonnement : `detail` dépend de `produit`, pas l'inverse. Les produits restent dans la base, même ceux qui ne sont plus commandés.

#### Q.7.6. Est-il possible de supprimer n'importe quel enregistrement de la table detail ?

**Oui, n'importe quelle ligne.**

`DELETE` dans `detail` → « est-ce que quelqu'un dépend de moi ? » Aucune table ne pointe vers `detail` : aucune ligne ne peut en dépendre.

> **« Mais `detail` a des clés étrangères ! »** Oui, ce sont **ses** flèches vers ses parents (`commande` et `produit`). Elles comptent quand on **ajoute** une ligne dans `detail` (ses parents doivent exister), pas quand on en supprime une : supprimer un enfant ne gêne pas ses parents.

> Si on supprime toutes les lignes d'une commande, la commande reste dans la table `commande`, sans produit. Les contraintes de cette base l'acceptent.

#### Q.7.7. Est-il possible de supprimer n'importe quel enregistrement de la table commande ?

**Non.**

`DELETE` dans `commande` → « est-ce que quelqu'un dépend de moi ? » La table `detail` pointe vers `commande` (`detail.NCOM` → `commande.NCOM`). On ne peut supprimer que les commandes dont **aucune ligne de `detail` ne dépend**, c'est-à-dire les commandes sans produit.

Les commandes que l'on peut supprimer directement :

```sql
SELECT NCOM
FROM commande
WHERE NCOM NOT IN (SELECT NCOM FROM detail)
```

Résultat : **aucune ligne**. Sur la base d'origine, chaque commande contient au moins un produit : aucune commande ne peut être supprimée directement. Pour en supprimer une, il faut d'abord supprimer ses lignes de `detail` (voir Q.7.5).

#### Q.7.8. Est-il possible de supprimer n'importe quel enregistrement de la table produit ?

**Non.**

`DELETE` dans `produit` → « est-ce que quelqu'un dépend de moi ? » La table `detail` pointe vers `produit` (`detail.NPRO` → `produit.NPRO`). On ne peut supprimer que les produits dont **aucune ligne de `detail` ne dépend**, c'est-à-dire les produits qui n'ont jamais été commandés.

```sql
SELECT NPRO, LIBELLE
FROM produit
WHERE NPRO NOT IN (SELECT NPRO FROM detail)
```

| NPRO  | LIBELLE             |
|-------|---------------------|
| CS264 | CHEV. SAPIN 200x6x4 |

Sur la base d'origine, seul CS264 peut être supprimé. `DELETE FROM produit WHERE NPRO = 'PA45'`, par exemple, échoue avec *FOREIGN KEY constraint failed*.

> **Si vous avez exécuté d'autres questions avant**, la liste change :
>
> - après Q.7.5, CS262 apparaît aussi : la commande 30179 était la seule à le contenir, plus personne ne dépend de lui ;
> - après la requête 6.3 et Q.6.5, PH122 et PC222 apparaissent aussi : ce sont des produits nouveaux, jamais commandés.

#### Q.7.9. Est-il possible de supprimer n'importe quel enregistrement de la table client ?

**Non.**

`DELETE` dans `client` → « est-ce que quelqu'un dépend de moi ? » La table `commande` pointe vers `client` (`commande.NCLI` → `client.NCLI`). On ne peut supprimer que les clients dont **aucune commande ne dépend**, c'est-à-dire les clients qui n'ont rien commandé.

```sql
SELECT NCLI, NOM
FROM client
WHERE NCLI NOT IN (SELECT NCLI FROM commande)
```

Résultat : 11 clients sur 16 (B062 GOFFIN, B112 HANSENNE, B332 MONTI, C003 AVRON, C123 MERCIER, D063 MERCIER, F010 TOUSSAINT, F400 JACOB, K729 NEUMAN, L422 FRANCK, S712 GUILLAUME). Les 5 autres (B512, C400, F011, K111, S127) ont passé des commandes et ne peuvent pas être supprimés.

> Si vous avez exécuté Q.7.1, le client Z999 apparaît aussi : il n'a rien commandé.

> **Pour supprimer un client qui a des commandes**, il faut tout « remonter » : d'abord les lignes de `detail` de ses commandes, puis ses commandes, puis le client. Toujours des enfants vers le parent.


#### Q.7.10. Quelles opérations sont à faire si on veut ajouter le numéro de téléphone de chaque client ?

Ni `INSERT`, ni `UPDATE` : on n'ajoute pas une **ligne** (un nouveau client), on ajoute une **colonne** (une nouvelle information pour tous les clients). C'est un changement de la **structure** de la table, qui se fait avec `ALTER TABLE` :

```sql
ALTER TABLE client ADD COLUMN TEL TEXT
```

Les clients existants ont alors TEL = NULL. On remplit ensuite la colonne avec un `UPDATE` par client, par exemple :

```sql
UPDATE client
SET TEL = '05 49 12 34 56'
WHERE NCLI = 'C400'
```

> `INSERT`, `UPDATE` et `DELETE` modifient le **contenu** des tables ; `CREATE TABLE` et `ALTER TABLE` modifient leur **structure**.
{: .important}

#### Q.7.11. Quelles opérations sont à faire si on veut ajouter une date de livraison à chaque commande ?

Même raisonnement : une nouvelle **colonne** dans la table `commande`, puis un `UPDATE` par commande pour la remplir.

```sql
ALTER TABLE commande ADD COLUMN DATELIV TEXT
```

> Comme DATECOM, on stocke la date sous forme de texte au format `AAAA-MM-JJ` (par exemple `'2009-01-10'`), pour que les comparaisons de dates fonctionnent (voir l'exercice 1).

### Questions de révision

#### Q.R.1. L'instruction suivante sur la BD client_commande ajoute-t-elle une ligne dans la table commande ?

```sql
INSERT INTO commande (NCOM, NCLI, DATECOM)
VALUES ('600', '600', '2012-01-12')
```

1. oui, s'il n'y a pas encore de commande dont le n° est 600 et s'il existe un client n° 600 ;
2. oui, s'il n'y a pas encore de commande pour le client n° 600 ;
3. oui, s'il n'y a pas encore de commande dont le n° est 600 ;
4. oui, s'il n'y a pas encore de commande passée le 12 janvier 2012 ;
5. non.

**Réponse 1.**

`INSERT` dans `commande` → « est-ce que je peux exister ? »

1. Clé primaire libre ? Il ne doit pas exister de commande NCOM = '600'.
2. Clé étrangère : il doit exister un client NCLI = '600'.

Les **deux** conditions sont nécessaires :

| Réponse | Pourquoi elle est fausse |
|---------|--------------------------|
| 2 | NCLI n'est pas la clé primaire de `commande` : un client peut passer plusieurs commandes (C400 en a 3). |
| 3 | elle vérifie la clé primaire mais **oublie la clé étrangère** : le client 600 doit exister. |
| 4 | DATECOM n'est pas une clé : plusieurs commandes peuvent avoir la même date (30182 et 30184 le 23/12/2008). |
| 5 | l'instruction peut ajouter une ligne, si les deux conditions de la réponse 1 sont vraies. |

> **Sur la base d'origine**, il n'y a pas de client '600' : l'`INSERT` échoue avec *FOREIGN KEY constraint failed*. L'instruction n'ajoute donc rien ici, mais c'est parce que la condition de la réponse 1 n'est pas remplie, pas parce que l'ajout serait impossible en général (réponse 5).
