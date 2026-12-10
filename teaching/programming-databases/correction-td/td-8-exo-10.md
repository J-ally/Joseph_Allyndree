---
layout: page
title: Correction de TD – TD 8 (exercice 10)
# Keeps "Teaching" highlighted in the menu on this page
parent: /teaching.html
---

[← Back to Correction de TD]({{ '/teaching/programming-databases/correction-td.html' | relative_url }})

*TD 8 : [exercice 8]({{ '/teaching/programming-databases/correction-td/td-8.html' | relative_url }}) · [exercice 9]({{ '/teaching/programming-databases/correction-td/td-8-exo-9.html' | relative_url }}) · exercice 10*

# TD de Bases de Données : correction de l'exercice 10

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

## Exercice 10 : requêtes sur la BD starBoat

Une société loue des bateaux. Chaque bateau est d'un modèle donné ; les bateaux sont loués (`location`) et révisés (`revision`).

```
modele ──MOD_NOM = BAT_MOD── bateau ──BAT_NOM = LOC_BATEAU── location
                               │
                               └──BAT_NOM = REV_BAT── revision
```

| Table | Clé primaire | Clé étrangère |
|-------|--------------|---------------|
| `modele` | MOD_NOM | aucune |
| `bateau` | BAT_NOM | BAT_MOD → `modele`.MOD_NOM |
| `location` | (LOC_BATEAU, LOC_DATE_DEB) | LOC_BATEAU → `bateau`.BAT_NOM |
| `revision` | (REV_BAT, REV_DATE) | REV_BAT → `bateau`.BAT_NOM |

### Q.10.1. Affichez la liste de tous les bateaux en cours de location.

Un bateau est en cours de location si **aujourd'hui** est compris entre la date de début et la date de fin d'une de ses locations. En SQLite, `date('now')` donne la date du jour au format 'AAAA-MM-JJ'.

```sql
SELECT LOC_BATEAU
FROM location
WHERE LOC_DATE_DEB <= date('now')
AND LOC_DATE_FIN >= date('now')
```

**Le résultat dépend du jour où on exécute la requête.** Par exemple, le 9 décembre 2026 :

| LOC_BATEAU |
|------------|
| CLEMENCEAU |

(location du 2026-11-22 au 2026-12-21). La veille, le 8 décembre, CHARLES DE GAULLE était aussi en location (jusqu'au 2026-12-08).

> **Pour tester avec une date fixe**, on remplace `date('now')` par une date :
>
> ```sql
> SELECT LOC_BATEAU
> FROM location
> WHERE LOC_DATE_DEB <= '2013-12-10'
> AND LOC_DATE_FIN >= '2013-12-10'
> ```
>
> Résultat : CHARLES DE GAULLE et CLEMENCEAU.

> **Les deux conditions sont nécessaires.** `LOC_DATE_FIN >= date('now')` seule garderait aussi les locations qui n'ont pas encore commencé (réservées pour plus tard).

> **Pourquoi peut-on comparer des dates écrites comme du texte ?** Au format année-mois-jour, l'ordre alphabétique est le même que l'ordre chronologique : '2026-11-22' < '2026-12-09'. Avec le format jour/mois/année, ce serait faux ('22/11/2026' > '09/12/2026').
{:.important}

### Q.10.2. Affichez la liste des bateaux accompagnés des informations correspondant à leur modèle et classés par modèle.

```sql
SELECT MOD_NOM, BAT_NOM, MOD_CV, MOD_A_PRISE, MOD_NB_LIT
FROM bateau, modele
WHERE bateau.BAT_MOD = modele.MOD_NOM
ORDER BY MOD_NOM, BAT_NOM
```

| MOD_NOM | BAT_NOM | MOD_CV | MOD_A_PRISE | MOD_NB_LIT |
|---------|---------|-------:|------------:|-----------:|
| CLASSIQUE | PALOMA | 10 | 1 | 2 |
| FLYING BRIDGE | CLEMENCEAU | 20 | 1 | 5 |
| FLYING BRIDGE | FLIPPER | 20 | 1 | 5 |
| FLYING BRIDGE | FLOWER POWER | 20 | 1 | 5 |
| FLYING BRIDGE | POSEIDON | 20 | 1 | 5 |
| FLYING BRIDGE | TITANIC | 20 | 1 | 5 |
| TERRASSE | CHARLES DE GAULLE | 15 | 0 | 4 |
| TERRASSE | FOCH | 15 | 0 | 4 |
| TERRASSE | NEPTUNE | 15 | 0 | 4 |
| TERRASSE | QUEEN MARY | 15 | 0 | 4 |

> Les informations du modèle (puissance, prise, nombre de lits) sont dans `modele`, pas dans `bateau` : il faut une jointure. Le lien est la clé étrangère BAT_MOD.

> Le `BAT_NOM` après `MOD_NOM` dans le `ORDER BY` n'est pas demandé, mais il classe les bateaux d'un même modèle par ordre alphabétique.

### Q.10.3. Affichez la liste de tous les bateaux de type Flying Bridge.

```sql
SELECT BAT_NOM
FROM bateau
WHERE UPPER(BAT_MOD) = UPPER('Flying Bridge')
```

| BAT_NOM |
|---------|
| CLEMENCEAU |
| FLIPPER |
| FLOWER POWER |
| POSEIDON |
| TITANIC |

> **Les majuscules :** dans la base, le modèle s'écrit 'FLYING BRIDGE'. `WHERE BAT_MOD = 'Flying Bridge'` ne renvoie **rien** : `=` distingue les majuscules des minuscules. `UPPER` met les deux côtés en majuscules avant de comparer. On peut aussi écrire directement `WHERE BAT_MOD = 'FLYING BRIDGE'`, ou `WHERE BAT_MOD LIKE 'Flying Bridge'` (en SQLite, `LIKE` ignore les majuscules).

> **Pas besoin de jointure :** BAT_MOD contient déjà le nom du modèle (c'est la clé étrangère vers `modele`). La jointure avec `modele` est utile seulement si on veut afficher ou filtrer sur une autre information du modèle (par exemple `MOD_NB_LIT >= 4`). La version avec jointure donne le même résultat :
>
> ```sql
> SELECT BAT_NOM
> FROM bateau, modele
> WHERE bateau.BAT_MOD = modele.MOD_NOM
> AND UPPER(MOD_NOM) = UPPER('Flying Bridge')
> ```

### Q.10.4. Affichez le nom du dernier bateau révisé.

« Le dernier » → la date de révision la plus grande → sous-requête avec `max`.

```sql
SELECT REV_BAT
FROM revision
WHERE REV_DATE IN (SELECT max(REV_DATE) FROM revision)
```

Résultat : QUEEN MARY (révisé le 2012-12-21).

> `max` fonctionne sur les dates au format année-mois-jour, pour la même raison que les comparaisons de la Q.10.1.

> Si deux bateaux ont été révisés le même dernier jour, ils sont tous les deux affichés (c'est possible, voir Q.R.2 f).

### Q.10.5. Affichez la liste des bateaux qui ont subi un dommage en cours de location.

```sql
SELECT DISTINCT LOC_BATEAU
FROM location
WHERE LOC_MONTANT_DOMMAGE > 0
```

Résultat : **aucune ligne**. Dans la base, toutes les locations ont un montant de dommage égal à 0.

> **Un résultat vide n'est pas une erreur.** La requête est correcte : aucun bateau n'a subi de dommage. Pour s'en convaincre, `SELECT LOC_BATEAU, LOC_MONTANT_DOMMAGE FROM location` montre que la colonne ne contient que des 0.

### Q.10.6. Affichez la liste des bateaux disponibles à la location.

Un bateau est disponible s'il **n'est pas** en cours de location. « Pas » → `NOT IN` avec, comme sous-requête, la requête de la Q.10.1 :

```sql
SELECT BAT_NOM
FROM bateau
WHERE BAT_NOM NOT IN (SELECT LOC_BATEAU
                      FROM location
                      WHERE LOC_DATE_DEB <= date('now')
                      AND LOC_DATE_FIN >= date('now'))
ORDER BY BAT_NOM
```

Le 9 décembre 2026 (tous les bateaux sauf CLEMENCEAU) :

| BAT_NOM |
|---------|
| CHARLES DE GAULLE |
| FLIPPER |
| FLOWER POWER |
| FOCH |
| NEPTUNE |
| PALOMA |
| POSEIDON |
| QUEEN MARY |
| TITANIC |

> **On part de `bateau`, pas de `location`.** Beaucoup de bateaux n'ont jamais été loués (FOCH, NEPTUNE, PALOMA...) : ils n'ont aucune ligne dans `location`, mais ils sont bien disponibles.

> **Piège :** inverser les conditions de la Q.10.1 ne marche pas :
>
> ```sql
> SELECT DISTINCT LOC_BATEAU
> FROM location
> WHERE LOC_DATE_FIN < date('now') OR LOC_DATE_DEB > date('now')
> ```
>
> Cette requête cherche les **locations** qui ne sont pas en cours, pas les **bateaux** qui ne sont pas loués. Elle a deux défauts : elle oublie les bateaux jamais loués, et elle affiche CLEMENCEAU, qui est loué aujourd'hui, parce qu'il a aussi une ancienne location (en 2013). C'est la même idée que la Q.4.2 : « pas » porte sur **toutes** les lignes d'un bateau, pas sur une seule, il faut donc une sous-requête.

---

### Questions de révision

#### Q.R.1. Quelles opérations sont à faire si on veut intégrer dans la base que :

Il faut distinguer deux types d'opérations :

| Type d'opération | Instruction | Exemple |
|------------------|-------------|---------|
| Modifier les **données** (le contenu) | `INSERT`, `UPDATE`, `DELETE` | ajouter un bateau |
| Modifier la **structure** (les tables, les colonnes) | `CREATE TABLE`, `ALTER TABLE` | ajouter une colonne |

**a) la société achète 3 bateaux de modèle 'luxe' ;**

Le modèle 'luxe' n'existe pas dans la table `modele`. Or `bateau` fait référence à `modele` (`FOREIGN KEY (BAT_MOD) REFERENCES modele (MOD_NOM)`) : on ne peut pas ajouter un bateau dont le modèle n'existe pas.

1. Ajouter d'abord le modèle 'LUXE' dans `modele` (`INSERT INTO modele ...`) : d'abord le parent...
2. ... puis les 3 bateaux dans `bateau`, avec `BAT_MOD = 'LUXE'` (3 `INSERT INTO bateau ...`), chacun avec un nom différent (BAT_NOM est la clé primaire).

Ce sont des modifications de **données** : la structure des tables ne change pas.

**b) on veut pouvoir connaître le drapeau d'un bateau, le numéro de permis d'un client, le numéro de portable d'un technicien ;**

- **Drapeau d'un bateau :** ajouter une colonne `BAT_DRAPEAU` à la table `bateau` (`ALTER TABLE bateau ADD COLUMN ...`). C'est un changement de **structure**. Puis remplir la colonne pour chaque bateau (`UPDATE`).
- **Numéro de permis d'un client :** il n'y a **pas de table client** dans la base. Il faut la créer (`CREATE TABLE client`), avec une clé primaire (par exemple `CLI_ID`), le nom du client et son numéro de permis. Pour savoir quel client a fait quelle location, il faut aussi ajouter dans `location` une colonne `LOC_CLIENT`, clé étrangère vers `client` (`ALTER TABLE`).
- **Numéro de portable d'un technicien :** il n'y a pas non plus de table technicien. Il faut la créer (`CREATE TABLE technicien`), avec une clé primaire (par exemple `TEC_ID`), le nom du technicien et son numéro de portable.

**c) pour les interventions, on dispose d'un catalogue qui donne pour chaque intervention sa description, sa durée et son prix ;**

Créer une table `intervention` (`CREATE TABLE`) avec une clé primaire (par exemple `INT_CODE`), la description, la durée et le prix. Aujourd'hui, la colonne `REV_INTERV` de la table `revision` est un simple texte : elle doit maintenant faire référence au catalogue, c'est-à-dire devenir une clé étrangère :

```sql
FOREIGN KEY (REV_INTERV) REFERENCES intervention (INT_CODE)
```

> On ne recopie pas la durée et le prix dans chaque révision : on les retrouve dans le catalogue grâce à la clé étrangère. Si le prix d'une intervention change, on ne le modifie qu'à un seul endroit.

**d) la société travaille avec 3 autres techniciens et veut savoir, pour chaque intervention, quel est le nom du technicien qui a effectué la réparation.**

1. Ajouter les 3 techniciens dans la table `technicien` créée au point b) (3 `INSERT`).
2. Ajouter dans la table `revision` une colonne `REV_TECH`, clé étrangère vers `technicien` (`ALTER TABLE`) :

```sql
FOREIGN KEY (REV_TECH) REFERENCES technicien (TEC_ID)
```

> On ne met pas le **nom** du technicien dans `revision`, mais son **numéro** : le nom se retrouve dans `technicien` par une jointure. C'est le même principe que NCLI dans `commande`, ou Par_Prop dans `parcelle` (exercice 8).

#### Q.R.2. Est-ce qu'on peut ajouter dans la base de données :

On applique la méthode de l'exercice 7 : `INSERT` → « est-ce que je peux exister ? » (clé primaire libre, parents existants).

**a) un bateau ayant le même nom qu'un bateau déjà présent dans la base ?**

**Non.** BAT_NOM est la clé primaire de `bateau` : deux bateaux ne peuvent pas avoir le même nom (*UNIQUE constraint failed: bateau.BAT_NOM*).

**b) un modèle ayant le même nom qu'un modèle déjà présent dans la base ?**

**Non.** MOD_NOM est la clé primaire de `modele`.

**c) une location sur un bateau déjà loué ?**

**Oui, si la date de début est différente.** La clé primaire de `location` est le couple (LOC_BATEAU, LOC_DATE_DEB) : seul le couple doit être unique. Un même bateau peut donc avoir plusieurs locations (CHARLES DE GAULLE en a 4).

> **Attention :** comme pour les interventions de la Q.8.15, la base ne vérifie pas que les périodes ne se chevauchent pas. On peut ajouter une location de CLEMENCEAU du 1er au 5 décembre 2026, alors qu'il est déjà loué du 22 novembre au 21 décembre 2026 : la base l'accepte, alors que c'est impossible dans la réalité. Seules deux locations du même bateau **avec la même date de début** sont refusées.

**d) une révision sur un bateau loué ?**

**Oui.** Aucune contrainte ne relie `revision` à `location` : la base ne sait pas qu'un bateau loué n'est pas au port. La seule condition est que le bateau existe dans `bateau` (clé étrangère REV_BAT).

**e) une révision sur un bateau déjà réparé (déjà révisé) ?**

**Oui, si la date est différente.** La clé primaire de `revision` est le couple (REV_BAT, REV_DATE) : un bateau peut avoir plusieurs révisions, mais pas deux le même jour.

**f) deux révisions à la même date, sur deux bateaux différents ?**

**Oui.** Seul le couple (REV_BAT, REV_DATE) doit être unique ; les bateaux sont différents, donc les deux couples sont différents.

> **À retenir :** avec une clé primaire composée, c'est la **combinaison** des colonnes qui doit être unique, jamais chaque colonne séparément. On peut répéter un bateau (avec des dates différentes) ou une date (avec des bateaux différents), mais pas les deux à la fois.
{:.important}
---

[← Exercice 9]({{ '/teaching/programming-databases/correction-td/td-8-exo-9.html' | relative_url }})
