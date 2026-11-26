# Découpage du Sprint S5

## 1. Mission globale

Créer une page PHP modulaire qui charge une liste d’articles stockée dans un tableau et l’affiche proprement dans la page d’accueil.

## 2. Plan de travail : Les 4 sous-tâches

| Étape | Action | Fichier cible | Condition de validation |
|---|---|---|---|
| 1 | Déclarer le tableau de 3 articles en PHP | `data/articles.php` | Le fichier contient un tableau `$articles` avec 3 entrées valides. |
| 2 | Écrire une fonction de formatage d’un article | `includes/functions.php` | La fonction reçoit un article en paramètre et retourne un HTML propre. |
| 3 | Inclure les données et afficher les articles avec foreach | `index.php` | La boucle `foreach` parcourt les 3 articles sans erreur de syntaxe. |
| 4 | Tester et vérifier l'affichage dans le navigateur | Navigateur Web | Les 3 articles apparaissent correctement avec leur titre et leur résumé. |

## 3. Ordre logique et dépendances

- Étape 1 : Préparer les données nécessaires.
- Étape 2 : Créer la fonction de traitement.
- Étape 3 : Utiliser les données et la fonction dans la page d'accueil.
- Étape 4 : Vérifier le résultat final dans le navigateur.

Chaque étape dépend de la précédente et doit être validée avant de passer à la suivante.

## 4. Vérification finale

La dernière étape est consacrée à la recette visuelle et fonctionnelle.

La validation consiste à vérifier que les 3 articles s'affichent correctement, avec leurs titres et leurs résumés, sans erreur PHP.

## 5. Conclusion

Le découpage du Sprint S5 en quatre sous-tâches permet d'organiser le travail, de respecter les dépendances et de vérifier chaque étape avant de passer à la suivante.