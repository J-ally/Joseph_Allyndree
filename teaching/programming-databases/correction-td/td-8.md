---
layout: page
title: Correction de TD – TD 8
# Keeps "Teaching" highlighted in the menu on this page
parent: /teaching.html
---

[← Back to Correction de TD]({{ '/teaching/programming-databases/correction-td.html' | relative_url }})

*TD 8 : exercice 8 · [exercice 9]({{ '/teaching/programming-databases/correction-td/td-8-exo-9.html' | relative_url }}) · [exercice 10]({{ '/teaching/programming-databases/correction-td/td-8-exo-10.html' | relative_url }})*

# TD de Bases de Données : corrections des exercices 8, 9 et 10

Ces trois exercices sont des exercices de **révision** : ils reprennent sur de nouvelles bases tout ce qui a été vu dans les exercices 1 à 7 (requêtes simples, jointures, fonctions d'agrégation, sous-requêtes, `GROUP BY`, mises à jour, contraintes d'intégrité).

Chaque exercice a sa propre page (liens en haut et en bas de chaque page) :

| Exercice | Base utilisée | Fichier |
|----------|---------------|---------|
| 8 | `gie_agricole` | `gie_agricole.sqlite` |
| 9 | `client_commande` (version 2) | `client_commande_v2.sqlite` |
| 10 | `starBoat` | `starBoat.sqlite` |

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

## Exercice 8 : requêtes sur la BD gie_agricole

Un GIE (groupement d'intérêt économique) agricole met des employés à disposition des agriculteurs pour intervenir sur leurs parcelles. Chaque employé a un tarif journalier.

```
agriculteur ──Agr_Id = Par_Prop── parcelle ──Par_Idf = Int_Par_Id── intervention ──Int_Emp_Nss = Emp_Nss── employe ──Emp_Tarif = Tar_Description── tarif
```

> **Avant de commencer :**
>
> - Les questions Q.8.11 à Q.8.15 **modifient** la base : travaillez sur une **copie** de `gie_agricole.sqlite`.
> - **Le fichier fourni contient déjà les mises à jour des Q.8.12, Q.8.13 et Q.8.15** : M Barnier a déjà le tarif super-special, et ses deux interventions du 3 février 2011 sont déjà dans la table `intervention`. Si vous exécutez les `INSERT` des Q.8.13 et Q.8.15, vous obtiendrez l'erreur *UNIQUE constraint failed* (voir Q.8.13). Les résultats des questions Q.8.5, Q.8.6, Q.8.16 et Q.8.17 ci-dessous incluent ces deux interventions.

### Q.8.1. Affichez en ordre alphabétique la liste des noms des agriculteurs.

```sql
SELECT DISTINCT Agr_Nom
FROM agriculteur
ORDER BY Agr_Nom ASC
```

| Agr_Nom |
|---------|
| Carrez |
| Dulhac |
| Ferrer |
| Martoz |
| Mernaz |

> **Il y a 6 agriculteurs, mais seulement 5 noms.** La base contient deux Christian Martoz différents : l'agriculteur n° 2 (Montargy) et l'agriculteur n° 6 (Lescheraines). Le `DISTINCT` supprime les doublons **dans le résultat** : ici, il fusionne les deux Martoz en une seule ligne. Sans `DISTINCT`, Martoz apparaît deux fois.

### Q.8.2. Affichez la liste des noms des parcelles dont la superficie est supérieure à 500.

```sql
SELECT Par_Nom
FROM parcelle
WHERE Par_Superficie > 500
```

| Par_Nom |
|---------|
| Les Pres Rus |
| Lafosse |

### Q.8.3. Affichez toutes les informations concernant les parcelles situées à Arith dont la superficie est supérieure à 200 et inférieure à 500.

```sql
SELECT *
FROM parcelle
WHERE Par_Lieu = 'Arith'
AND Par_Superficie > 200
AND Par_Superficie < 500
```

| Par_Idf | Par_Nom | Par_Lieu | Par_Superficie | Par_Prop |
|--------:|---------|----------|---------------:|---------:|
| 1 | Le Pre au Vent | Arith | 350 | 1 |
| 2 | Le grand Verger | Arith | 300 | 2 |

> « Toutes les informations » → `SELECT *`.

> **`LIKE 'Arith'` ou `= 'Arith'` ?** Sans `%`, `LIKE 'Arith'` cherche exactement 'Arith' (en ignorant les majuscules dans SQLite) : il donne ici le même résultat que `=`. `LIKE` n'est utile qu'avec `%` (« contient », « commence par », voir Q.R.1). Pour une valeur exacte, on écrit `=`.

> On peut aussi écrire `Par_Superficie BETWEEN 200 AND 500`, mais attention : `BETWEEN` **inclut** les bornes (200 et 500). Ici, ça ne change rien, car aucune parcelle d'Arith n'a une superficie ni de 200 ni de 500 exactement.

### Q.8.4. Affichez la liste de toutes les parcelles avec le nom de leurs propriétaires.

Le nom de la parcelle est dans `parcelle`, le nom du propriétaire dans `agriculteur` : il faut une jointure. Le lien est la clé étrangère `Par_Prop`, qui contient l'Agr_Id du propriétaire.

```sql
SELECT Par_Nom, Agr_Nom
FROM agriculteur, parcelle
WHERE agriculteur.Agr_Id = parcelle.Par_Prop
```

| Par_Nom | Agr_Nom |
|---------|---------|
| Le Pre au Vent | Dulhac |
| Le grand Verger | Martoz |
| Plan des Bauges | Dulhac |
| Les Pres Rus | Ferrer |
| Lafosse | Dulhac |

### Q.8.5. Affichez pour chaque intervention le nom de la parcelle concernée.

```sql
SELECT Int_Par_Id, Int_Debut, Int_Nb_Jours, Par_Nom
FROM parcelle, intervention
WHERE parcelle.Par_Idf = intervention.Int_Par_Id
```

| Int_Par_Id | Int_Debut | Int_Nb_Jours | Par_Nom |
|-----------:|-----------|-------------:|---------|
| 1 | 2011-12-14 | 5 | Le Pre au Vent |
| 2 | 2012-01-10 | 3 | Le grand Verger |
| 5 | 2012-01-20 | 6 | Lafosse |
| 1 | 2011-12-11 | 3 | Le Pre au Vent |
| 2 | 2012-01-10 | 3 | Le grand Verger |
| 4 | 2011-02-03 | 10 | Les Pres Rus |
| 1 | 2011-02-03 | 1 | Le Pre au Vent |

> « Pour chaque intervention » ne veut pas dire `GROUP BY` ici : on veut **une ligne par intervention**, pas un total par intervention. `GROUP BY` sert quand on calcule quelque chose (`COUNT`, `SUM`...) pour chaque groupe.

### Q.8.6. Affichez pour chaque intervention le nom de la parcelle concernée et le nom de l'employé.

On ajoute la table `employe` à la requête précédente, avec une deuxième condition de jointure.

```sql
SELECT Int_Par_Id, Int_Debut, Int_Nb_Jours, Par_Nom, Emp_Nom
FROM parcelle, intervention, employe
WHERE parcelle.Par_Idf = intervention.Int_Par_Id
AND employe.Emp_Nss = intervention.Int_Emp_Nss
```

| Int_Par_Id | Int_Debut | Int_Nb_Jours | Par_Nom | Emp_Nom |
|-----------:|-----------|-------------:|---------|---------|
| 1 | 2011-12-14 | 5 | Le Pre au Vent | Pernet |
| 2 | 2012-01-10 | 3 | Le grand Verger | Pernet |
| 5 | 2012-01-20 | 6 | Lafosse | Pernet |
| 1 | 2011-12-11 | 3 | Le Pre au Vent | Grandet |
| 2 | 2012-01-10 | 3 | Le grand Verger | Grandet |
| 4 | 2011-02-03 | 10 | Les Pres Rus | Barnier |
| 1 | 2011-02-03 | 1 | Le Pre au Vent | Barnier |

> **3 tables → 2 conditions de jointure.** La table `intervention` est au milieu : elle fait le lien avec `parcelle` (Int_Par_Id) et avec `employe` (Int_Emp_Nss). Si on oublie une condition, chaque intervention est associée à **tous** les employés (ou à toutes les parcelles) et on obtient des lignes fausses : 7 × 3 = 21 lignes au lieu de 7.

### Q.8.7. Calculez le nombre de propriétaires de parcelles.

```sql
SELECT count(DISTINCT Par_Prop)
FROM parcelle
```

Résultat : **3** (les agriculteurs n° 1, 2 et 4).

> **`count(Par_Prop)` donne 5**, c'est-à-dire le nombre de parcelles : Dulhac possède 3 parcelles, il serait compté 3 fois. `count(DISTINCT Par_Prop)` compte les valeurs **différentes** de Par_Prop, donc les propriétaires.

> On compte dans `parcelle` et pas dans `agriculteur` : la table `agriculteur` contient 6 agriculteurs, mais certains ne possèdent aucune parcelle (Carrez, Mernaz, et le Martoz n° 6).

### Q.8.8. Calculez la superficie totale des parcelles.

```sql
SELECT sum(Par_Superficie)
FROM parcelle
```

Résultat : **2220**.

### Q.8.9. Affichez le nom et la taille de la plus grande parcelle.

« La plus grande » → sous-requête avec `max` (comme Q.4.3).

```sql
SELECT Par_Nom, Par_Superficie
FROM parcelle
WHERE Par_Superficie IN (SELECT max(Par_Superficie) FROM parcelle)
```

| Par_Nom | Par_Superficie |
|---------|---------------:|
| Les Pres Rus | 750 |

> 1. La sous-requête calcule la plus grande superficie : 750.
> 2. La requête principale affiche les parcelles dont la superficie est égale à 750.

> **Piège :** `SELECT Par_Nom, max(Par_Superficie) FROM parcelle` donne ici le bon résultat, mais **seulement en SQLite** et seulement s'il n'y a pas d'égalité (voir la requête 3.1). On ne peut pas non plus écrire `WHERE Par_Superficie = max(Par_Superficie)` : un `max` ne peut pas être dans le `WHERE` (erreur *misuse of aggregate function*).

### Q.8.10. Affichez le nom de la plus grande parcelle.

C'est la même requête que Q.8.9, sans la superficie dans le `SELECT` :

```sql
SELECT Par_Nom
FROM parcelle
WHERE Par_Superficie IN (SELECT max(Par_Superficie) FROM parcelle)
```

Résultat : Les Pres Rus.

> On n'affiche pas la superficie, mais on l'utilise quand même dans le `WHERE` : une colonne n'a pas besoin d'être dans le `SELECT` pour servir dans une condition.
{: .important}

### Q.8.11. Mettez à jour le propriétaire de la parcelle Lafosse : M Dulhac vend la parcelle Lafosse à M Carrez.

Il faut modifier la colonne `Par_Prop` de la parcelle Lafosse. L'énoncé donne des **noms**, mais `Par_Prop` contient un **numéro** d'agriculteur : on cherche d'abord les clés.

**1. Le numéro de M Carrez :**

```sql
SELECT Agr_Id
FROM agriculteur
WHERE Agr_Nom = 'Carrez'
```

Résultat : 3.

**2. Le numéro de la parcelle Lafosse (et son propriétaire actuel) :**

```sql
SELECT Par_Idf, Par_Prop
FROM parcelle
WHERE Par_Nom = 'Lafosse'
```

| Par_Idf | Par_Prop |
|--------:|---------:|
| 5 | 1 |

Le propriétaire actuel est bien l'agriculteur n° 1, Dulhac.

**3. La mise à jour :**

```sql
UPDATE parcelle
SET Par_Prop = 3
WHERE Par_Idf = 5
```

Résultat : 1 ligne modifiée.

> **On désigne la ligne par sa clé primaire** (`Par_Idf = 5`), comme dans l'exercice 6 : un nom de parcelle n'est pas forcément unique.

> **Pour aller plus loin :** on peut faire les trois étapes en une seule instruction, avec une sous-requête dans le `SET` :
>
> ```sql
> UPDATE parcelle
> SET Par_Prop = (SELECT Agr_Id FROM agriculteur WHERE Agr_Nom = 'Carrez')
> WHERE Par_Nom = 'Lafosse'
> ```
>
> Attention : cela ne marche que si la sous-requête renvoie **un seul** agriculteur. Avec `Agr_Nom = 'Martoz'`, elle en renverrait deux et SQLite prendrait le premier sans prévenir.
{: .further}

### Q.8.12. Mettez à jour le tarif de M Barnier : il a suivi une formation qui lui permet de demander un tarif super-spécial.

**1. Le numéro de sécurité sociale de M Barnier** (clé primaire de `employe`) :

```sql
SELECT Emp_Nss
FROM employe
WHERE Emp_Nom = 'Barnier'
```

Résultat : 280050512345678.

**2. La mise à jour :**

```sql
UPDATE employe
SET Emp_Tarif = 'super-special'
WHERE Emp_Nss = '280050512345678'
```

Résultat : 1 ligne modifiée.

> **Emp_Tarif est une clé étrangère vers `tarif.Tar_Description`.** La valeur doit donc exister **exactement** dans la table `tarif` : 'normal', 'special', 'super-special' ou 'mi-temp'. Avec une faute de frappe ('super-spécial', 'super special'), la modification est refusée si les clés étrangères sont activées... et acceptée sinon, ce qui donne un employé sans tarif (voir Q.8.14).

> **Emp_Nss est un texte**, on l'écrit entre guillemets. Un numéro de sécurité sociale ne sert pas à faire des calculs, et il peut commencer par un 0 : on le stocke comme du texte.

> **Pour aller plus loin :** on peut faire les deux étapes en une seule instruction. La condition porte sur la table qu'on modifie (`employe`), il n'y a donc même pas besoin de sous-requête :
>
> ```sql
> UPDATE employe
> SET Emp_Tarif = 'super-special'
> WHERE Emp_Nom = 'Barnier'
> ```
>
> Attention : cela ne marche que s'il n'y a **qu'un seul** employé qui s'appelle Barnier. S'il y en avait deux, les deux changeraient de tarif sans prévenir. C'est pour cela qu'on cherche d'abord le Nss : le `SELECT` de l'étape 1 montre combien de lignes sont concernées.
{: .further}

### Q.8.13. Mettez à jour la table intervention : la parcelle Les Prés Rus nécessite une intervention qui commence le 3 février 2011, dure 10 jours et est faite par M Barnier.

Une ligne de `intervention` contient le Nss de l'employé et le numéro de la parcelle : on les cherche d'abord.

```sql
SELECT Emp_Nss
FROM employe
WHERE Emp_Nom = 'Barnier'
```

Résultat : 280050512345678.

```sql
SELECT Par_Idf
FROM parcelle
WHERE Par_Nom = 'Les Pres Rus'
```

Résultat : 4.

```sql
INSERT INTO intervention (Int_Emp_Nss, Int_Par_Id, Int_Debut, Int_Nb_Jours)
VALUES ('280050512345678', 4, '2011-02-03', 10)
```

> **`INSERT` → « est-ce que je peux exister ? »**
>
> 1. Clé primaire libre ? La clé primaire est le triplet (Int_Emp_Nss, Int_Par_Id, Int_Debut) : il ne doit pas déjà exister d'intervention de Barnier sur la parcelle 4 commençant le 3/02/2011.
> 2. Clés étrangères : l'employé 280050512345678 doit exister dans `employe`, la parcelle 4 dans `parcelle`. C'est le cas.

> **Dans le fichier fourni, cette ligne existe déjà.** L'`INSERT` échoue donc avec *UNIQUE constraint failed: intervention.Int_Emp_Nss, intervention.Int_Par_Id, intervention.Int_Debut* : le triplet est déjà pris. C'est exactement la vérification n° 1 ci-dessus. Si vous l'avez exécuté une première fois avec succès sur une autre copie, la deuxième exécution donne la même erreur.

### Q.8.14. Écrivez la requête qui calcule le coût total de l'intervention que vous avez ajoutée dans l'exercice Q.8.13.

Le coût = nombre de jours × tarif journalier. Le nombre de jours est dans `intervention`, le tarif en euros dans `tarif`. Pour passer de l'un à l'autre, il faut traverser `employe` (et `parcelle` pour filtrer sur le nom de la parcelle) :

```
parcelle ── intervention ── employe ── tarif
```

```sql
SELECT Int_Nb_Jours, Tar_Euro, Int_Nb_Jours * Tar_Euro AS Total
FROM intervention, employe, parcelle, tarif
WHERE intervention.Int_Emp_Nss = employe.Emp_Nss
AND intervention.Int_Par_Id = parcelle.Par_Idf
AND employe.Emp_Tarif = tarif.Tar_Description
AND Par_Nom = 'Les Pres Rus'
AND Emp_Nom = 'Barnier'
AND Int_Debut = '2011-02-03'
```

| Int_Nb_Jours | Tar_Euro | Total |
|-------------:|---------:|------:|
| 10 | 119 | 1190 |

> **4 tables → 3 conditions de jointure**, puis 3 conditions pour désigner l'intervention. Il faut les trois : Barnier pourrait intervenir plusieurs fois sur Les Pres Rus, à des dates différentes. Les trois conditions correspondent aux trois colonnes de la clé primaire de `intervention`.

> **Le tarif utilisé est le tarif actuel de l'employé** (super-special, 119 €, depuis la Q.8.12). La base ne garde pas l'historique des tarifs : si on change à nouveau le tarif de Barnier, le coût affiché de ses anciennes interventions change aussi.

### Q.8.15. Mettez à jour la table intervention : M Barnier fait une petite intervention d'un jour le 3 février 2011 sur la parcelle Le Pré au Vent. Est-ce que c'est possible ? Expliquez pourquoi.

```sql
SELECT Par_Idf
FROM parcelle
WHERE Par_Nom = 'Le Pre au Vent'
```

Résultat : 1.

```sql
INSERT INTO intervention (Int_Emp_Nss, Int_Par_Id, Int_Debut, Int_Nb_Jours)
VALUES ('280050512345678', 1, '2011-02-03', 1)
```

**Oui, c'est possible** (et, comme pour la Q.8.13, la ligne est déjà dans le fichier fourni).

**Pourquoi :** la clé primaire de `intervention` est le triplet (Int_Emp_Nss, Int_Par_Id, Int_Debut). Comparons avec l'intervention de la Q.8.13 :

| | Int_Emp_Nss | Int_Par_Id | Int_Debut |
|---|---|---:|---|
| Q.8.13 | 280050512345678 | **4** | 2011-02-03 |
| Q.8.15 | 280050512345678 | **1** | 2011-02-03 |

Seules 2 colonnes sur 3 sont identiques : le triplet est différent, la clé primaire est donc libre. Les clés étrangères sont valides (Barnier et la parcelle 1 existent).

### Q.8.16. Affichez la liste de toutes les interventions sur toutes les parcelles.

```sql
SELECT Par_Nom, Int_Debut, Int_Nb_Jours
FROM intervention, parcelle
WHERE intervention.Int_Par_Id = parcelle.Par_Idf
```

| Par_Nom | Int_Debut | Int_Nb_Jours |
|---------|-----------|-------------:|
| Le Pre au Vent | 2011-12-14 | 5 |
| Le grand Verger | 2012-01-10 | 3 |
| Lafosse | 2012-01-20 | 6 |
| Le Pre au Vent | 2011-12-11 | 3 |
| Le grand Verger | 2012-01-10 | 3 |
| Les Pres Rus | 2011-02-03 | 10 |
| Le Pre au Vent | 2011-02-03 | 1 |

### Q.8.17. Affichez la liste de toutes les interventions de tous les employés.

```sql
SELECT Emp_Nom, Par_Nom, Int_Debut, Int_Nb_Jours
FROM intervention, parcelle, employe
WHERE intervention.Int_Par_Id = parcelle.Par_Idf
AND intervention.Int_Emp_Nss = employe.Emp_Nss
```

| Emp_Nom | Par_Nom | Int_Debut | Int_Nb_Jours |
|---------|---------|-----------|-------------:|
| Pernet | Le Pre au Vent | 2011-12-14 | 5 |
| Pernet | Le grand Verger | 2012-01-10 | 3 |
| Pernet | Lafosse | 2012-01-20 | 6 |
| Grandet | Le Pre au Vent | 2011-12-11 | 3 |
| Grandet | Le grand Verger | 2012-01-10 | 3 |
| Barnier | Les Pres Rus | 2011-02-03 | 10 |
| Barnier | Le Pre au Vent | 2011-02-03 | 1 |

> C'est la même requête que Q.8.6. La table `parcelle` n'est pas obligatoire, mais sans elle on n'afficherait que le numéro de la parcelle (Int_Par_Id), moins lisible.

### Q.8.18. Calculez le nombre de parcelles pour chaque propriétaire.

« Pour chaque propriétaire » → `GROUP BY`.

```sql
SELECT Agr_Id, Agr_Nom, count(*) AS Nb_Parcelles
FROM agriculteur, parcelle
WHERE agriculteur.Agr_Id = parcelle.Par_Prop
GROUP BY Agr_Id, Agr_Nom
```

Résultat sur le fichier d'origine (avant la Q.8.11) :

| Agr_Id | Agr_Nom | Nb_Parcelles |
|-------:|---------|-------------:|
| 1 | Dulhac | 3 |
| 2 | Martoz | 1 |
| 4 | Ferrer | 1 |

Après la vente de Lafosse (Q.8.11) :

| Agr_Id | Agr_Nom | Nb_Parcelles |
|-------:|---------|-------------:|
| 1 | Dulhac | 2 |
| 2 | Martoz | 1 |
| 3 | Carrez | 1 |
| 4 | Ferrer | 1 |

> **On regroupe par Agr_Id, pas par Agr_Nom.** La base contient deux Martoz différents : avec `GROUP BY Agr_Nom`, s'ils possédaient tous les deux des parcelles, elles seraient additionnées dans un seul groupe « Martoz ». Le numéro est la clé primaire : un groupe = un agriculteur. On ajoute Agr_Nom dans le `GROUP BY` pour pouvoir l'afficher (voir l'exercice 5).

> **Les agriculteurs sans parcelle n'apparaissent pas** (Mernaz, le Martoz n° 6, et Carrez avant la Q.8.11). Une jointure ne garde que les agriculteurs qui ont au moins une parcelle : on ne verra jamais de ligne « 0 parcelle » avec cette requête.

---

### Questions de révision

#### Q.R.1. Expliquez ce que fait la requête suivante sur la BD gie_agricole.

```sql
SELECT * FROM parcelle
WHERE Par_Lieu LIKE '%Mont%' AND Par_Superficie > 300
```

Elle affiche toutes les colonnes (`*`) des parcelles dont le lieu **contient** « Mont » (le `%` remplace n'importe quelle suite de caractères, même vide, avant et après « Mont ») **et** dont la superficie est strictement supérieure à 300. Les deux conditions doivent être vraies en même temps (`AND`).

| Par_Idf | Par_Nom | Par_Lieu | Par_Superficie | Par_Prop |
|--------:|---------|----------|---------------:|---------:|
| 5 | Lafosse | Montargy | 600 | 1 |

> Plan des Bauges est aussi à Montargy, mais sa superficie (220) n'est pas supérieure à 300.

#### Q.R.2. Expliquez ce que fait la requête suivante sur la BD gie_agricole.

```sql
DELETE FROM employe
WHERE Emp_Prn LIKE '%Henri%'
```

Elle essaie de supprimer de la table `employe` tous les employés dont le **prénom** contient « Henri ». Un seul employé est concerné : Henri Pernet (Nss 165070712345678).

`DELETE` → « est-ce que quelqu'un dépend de moi ? » Oui : Henri Pernet a 3 interventions, et la table `intervention` fait référence à `employe` :

```sql
FOREIGN KEY (Int_Emp_Nss) REFERENCES employe (Emp_Nss)
```

- **Avec les clés étrangères activées** (`PRAGMA foreign_keys = ON`), la suppression est refusée : *FOREIGN KEY constraint failed*. Aucune ligne n'est supprimée.
- **Sans les clés étrangères** (par défaut dans le terminal `sqlite3`), la suppression est faite, et ses 3 interventions font référence à un employé qui n'existe plus : la base n'est plus cohérente.

> Pour supprimer Henri Pernet proprement, il faut d'abord supprimer (ou réattribuer) ses interventions, puis l'employé : d'abord les enfants, ensuite le parent (comme Q.7.5).

> `%Henri%` attraperait aussi « Jean-Henri » ou « Henriette ». Pour supprimer un employé précis, on utilise sa clé primaire : `WHERE Emp_Nss = '165070712345678'`.

#### Q.R.3. Expliquez ce que fait la requête suivante sur la BD gie_agricole.

```sql
SELECT Par_Nom FROM parcelle WHERE Par_Superficie IN
(SELECT min(Par_Superficie) FROM parcelle)
```

Elle affiche le nom de la (ou des) parcelle(s) qui a (ont) la **plus petite superficie**.

1. La sous-requête calcule la plus petite superficie : `min(Par_Superficie)` = 220.
2. La requête principale affiche le nom des parcelles dont la superficie est égale à 220.

Résultat : Plan des Bauges.

> Avec cette écriture, si plusieurs parcelles ont la même superficie minimale, elles sont **toutes** affichées (voir Q.9.11).

#### Q.R.4. Quelles sont les clés primaires et étrangères des tables de la base de données gie_agricole ?

**Clés primaires :**

| Table | Clé primaire | Type |
|-------|--------------|------|
| `agriculteur` | Agr_Id | INTEGER |
| `employe` | Emp_Nss | TEXT |
| `intervention` | (Int_Emp_Nss, Int_Par_Id, Int_Debut) | TEXT, INTEGER, TEXT |
| `parcelle` | Par_Idf | INTEGER |
| `tarif` | Tar_Description | TEXT |

> La table `intervention` a **une seule** clé primaire, composée de **3 colonnes** : c'est le triplet qui doit être unique (Q.8.15), pas chaque colonne séparément.

**Clés étrangères :**

| Table | Clé étrangère | Table parent | Colonne référencée |
|-------|---------------|--------------|--------------------|
| `agriculteur` | aucune | | |
| `employe` | Emp_Tarif | `tarif` | Tar_Description |
| `intervention` | Int_Emp_Nss | `employe` | Emp_Nss |
| `intervention` | Int_Par_Id | `parcelle` | Par_Idf |
| `parcelle` | Par_Prop | `agriculteur` | Agr_Id |
| `tarif` | aucune | | |

> **Lecture avec la méthode :**
>
> - `INSERT` : on ne peut ajouter une intervention que si l'employé et la parcelle existent (Q.8.13) ; une parcelle que si son propriétaire existe ; un employé que si son tarif existe.
> - `DELETE` : on ne peut pas supprimer un employé qui a des interventions (Q.R.2), une parcelle qui a des interventions, un agriculteur qui possède des parcelles, ni un tarif utilisé par un employé. On peut toujours supprimer une intervention : personne ne la référence.

---

[Exercice 9 →]({{ '/teaching/programming-databases/correction-td/td-8-exo-9.html' | relative_url }})
