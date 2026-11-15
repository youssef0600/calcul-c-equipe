# TP Digital Engineering · Git et GitHub

**Youssef Bouyzourn**
Étudiant en 1re année du cycle ingénieur IID (Ingénierie Digitale), ENSA Khouribga
Module : Introduction à l'ingénierie digitale · Encadrante : Pr. MAFTOUH

Ce dépôt sert d'index pour la remise du TP. Il ne contient pas le code : les deux projets restent dans leurs propres dépôts Git.

---

## Les deux dépôts du TP

| Exercice | Dépôt | Compte GitHub |
|----------|-------|---------------|
| 1 · Du dépôt local à GitHub | [calcul-c](https://github.com/youssefbz60/calcul-c) | youssefbz60 |
| 2 · Du dépôt GitHub à la collaboration | [calcul-c-equipe](https://github.com/youssef0600/calcul-c-equipe) | youssef0600 |

## Exercice 2 : mon rôle

Je n'ai pas de binôme. J'ai réalisé l'exercice 2 seul, avec deux comptes GitHub pour jouer les deux étudiants :

| Compte | Rôle dans le dépôt collaboratif |
|--------|---------------------------------|
| `youssef0600` | Étudiant A, propriétaire du dépôt |
| `youssefbz60` | Étudiant B, collaborateur invité |

Pull request fusionnée : [#1 · feature/produit](https://github.com/youssef0600/calcul-c-equipe/pull/1)

---

## Bilan des commandes (exercice 2, clone de A)

### `git status`

```
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        exo2.txt
        main.exe

nothing added to commit but untracked files present (use "git add" to track)
```

`exo2.txt` (brouillon) et `main.exe` (programme compilé) sont des fichiers locaux, je ne les ai pas ajoutés au dépôt.

### `git remote -v`

```
origin  https://github.com/youssef0600/calcul-c-equipe.git (fetch)
origin  https://github.com/youssef0600/calcul-c-equipe.git (push)
```

### `git log --oneline --graph --all`

```
*   b2a87c9 (HEAD -> main, origin/main, origin/HEAD) Resoudre le conflit de fusion
|\
| * f648198 Modifier le message d'accueil
* | bcf8768 Changer le message principal
|/
* 2f2216b (feature/moyenne) Ajouter la fonction moyenne
*   39eac75 Merge pull request #1 from youssef0600/feature/produit
|\
| * c7d4a72 (origin/feature/produit) Ajoute la fonction produit
|/
* 02cf3c8 Ajouter le programe principal
* a46c631 Initial commit
```

---

Le compte rendu détaillé (avec les captures de l'exercice 1) est déposé sur Google Classroom.
