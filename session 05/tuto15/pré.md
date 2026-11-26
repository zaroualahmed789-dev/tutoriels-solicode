# Présentation : Rédiger des messages de commit professionnels et sécurisés

### Slide 1 : Page de garde
**M5 – Collaborer au sein d'une équipe**

**Sujet :** Rédiger des messages de commit professionnels et sécurisés.

**Compétence :** C.151 – Versionner son propre travail.

### Slide 2 : Introduction
Git est un outil de gestion de versions qui permet de suivre les modifications d'un projet.

Un commit représente une sauvegarde des modifications effectuées dans le code.

### Slide 3 : Pourquoi vérifier avant de commiter ?
La vérification permet de :
- Éviter les erreurs dans le code.
- Détecter les modifications inutiles.
- Protéger les informations confidentielles.
- Garder un historique propre du projet.

### Slide 4 : Le rôle de git status et git diff
- `git status` : affiche les fichiers modifiés.
- `git diff` : affiche les lignes ajoutées et supprimées.

Les signes :
- `+` : ligne ajoutée.
- `-` : ligne supprimée.

### Slide 5 : Les informations sensibles
Les informations sensibles ne doivent jamais être enregistrées dans un dépôt Git public.

Exemples :
- Mots de passe.
- Clés API.
- Identifiants privés.
- Informations confidentielles.

### Slide 6 : Les conventions de commit
Les préfixes les plus utilisés sont :

- `feat:` : ajouter une nouvelle fonctionnalité.
- `fix:` : corriger un bug.
- `docs:` : modifier la documentation.

### Slide 7 : Le commit atomique
Un commit atomique représente une seule modification bien définie.

**Exemple :**
`feat: ajout du formulaire de contact`

Un message doit être court, clair et précis.

### Slide 8 : La pratique
Les étapes pour créer un commit sécurisé :

1. Vérifier les fichiers avec `git status`.
2. Examiner les modifications avec `git diff`.
3. Ajouter le fichier avec `git add article.php`.
4. Créer le commit avec `git commit -m "feat: ajout du formulaire"`.
5. Vérifier le résultat avec `git status`.

### Slide 9 : Les critères de réussite
- Vérifier les modifications avant chaque commit.
- Éviter les données sensibles.
- Utiliser des messages professionnels.
- Respecter les conventions de commit.
- Créer des commits atomiques.

### Slide 10 : Conclusion
Pour travailler efficacement avec Git, il est important de vérifier les modifications, protéger les informations confidentielles et rédiger des messages de commit clairs et professionnels.

**Merci pour votre attention !**