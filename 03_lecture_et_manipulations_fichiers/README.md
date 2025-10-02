---
tags:
  - exercises
  - cli
---

# Exercice 03 : Lire et manipuler le contenu des fichiers

## Consignes

Dans le **terminal** :

1. créez un fichier avec du contenu :

   ```
   echo "Ceci est une première ligne" > test.txt
   echo "Deuxième ligne" >> test.txt
   echo "Troisième ligne" >> test.txt
   ```

2. lisez-le avec `cat test.txt`

3. puis lisez-le avec `head -n 2 test.txt` et `tail -n 1 test.txt`

## Conseil

`>` écrase le contenu du fichier, `>>` ajoute à la suite du contenu du fichier.
