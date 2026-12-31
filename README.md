# RoomBook API

Projet fictif du TP « Automatisation du pipeline CI/CD » (module DevOps).
Gestion des réservations de salles : une salle ne peut pas être réservée deux fois
sur le même créneau, ni au-delà de sa capacité.

## Construire et tester

    mvnw.cmd clean verify       # Windows
    ./mvnw clean verify         # Linux/macOS

Le wrapper télécharge Maven 3.9.9 dans le cache utilisateur lors de sa première
exécution. Le rapport de couverture est ensuite disponible dans
`target/site/jacoco/index.html`.

## Lancer

    java -jar target/roombook-api-1.0.0-SNAPSHOT.jar

## Pipeline CI/CD Azure DevOps

Le fichier `azure-pipelines.yml` contient les stages `Build` et `DeployRecette` :
cache Maven, compilation/tests, publication de la couverture JaCoCo et du JAR,
puis lancement du JAR sur `main` uniquement.

Configuration à effectuer dans Azure DevOps :

1. Pousser le dépôt dans Azure Repos et créer le pipeline à partir de
   `azure-pipelines.yml`.
2. Créer l'environnement `recette` et ajouter une approbation dans
   **Approvals and checks**.
3. Ajouter dans les politiques de `main` une validation de build obligatoire et
   au moins un relecteur.
