Welcome to the TestGitV2.0 wiki!
# Marche à suivre Repository Git
1. Créer le repository sur GitHub

2. Ajouter les collaborateurs sur le repository

3. Créer un nouveau projet sur visual studio 2022

4. Initialiser Git en cliquant sur "ajouter au contrôle de code source"

![limage](./ImagesGit/AjoutGit.jpg)

5. Sélectionner "local uniquement"

![image2](./ImagesGit/LocalUniquement.jpg)

6. Ouvrir le terminal PowerShell de Visual Studio 2022

7. Lier le projet local au repository GitHub en ligne, en effectuant les commandes données dans votre repository en ligne GitHub

![image3](./ImagesGit/Capture_LI.jpg)

8. Initialiser Git Flow avec la commande 
```csharp
[query]

git flow init

[result]
```
9. Envoyer les modifications effectuées sur le repositiory en ligne
```csharp
[query]

git push --set-upstream origin develop

[result]
```
10. Vous trouverez toutes les explications des commandes Git Flow sur [Workflow Gitflow](https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow)

11. Votre repository est prêt vous êtes contents