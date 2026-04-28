1. 🎯 Objectif général du projet

Ce projet est une application Java de gestion d'utilisateurs permettant d’ajouter, afficher, trier et supprimer des utilisateurs. Il illustre l’utilisation de deux design patterns majeurs :

    Stratégie (Strategy) : pour changer dynamiquement l’algorithme de tri (par nom ou par âge)

    Observateur (Observer) : pour notifier automatiquement l’interface à chaque modification de la liste d’utilisateurs

L’architecture respecte le patron MVC (Modèle-Vue-Contrôleur), garantissant une séparation claire des responsabilités.


📊 Tableau MVC - Architecture du projet
================================================================================
| COUCHE MVC | CLASSE(S)                     | RESPONSABILITÉ                    |
|================================================================================
|            | User.java                     | - Définit la structure d'un       |
|   MODEL    |                               |   utilisateur (nom, âge)          |
|            | UserModel.java                | - Stocke la liste des utilisateurs|
|            |                               | - Hérite de UserObservable        |
|            |                               | - Notifie les observateurs        |
|--------------------------------------------------------------------------------
|            | UserView.java                 | - Affiche la liste des utilisateurs|
|    VIEW    |                               | - Implémente UserObserver         |
|            |                               | - Réagit aux notifications        |
|--------------------------------------------------------------------------------
|            | UserController.java           | - Gère les actions utilisateur    |
| CONTROLLER |                               | - Lie le Modèle et la Vue         |
|            |                               | - Applique les stratégies de tri  |
|--------------------------------------------------------------------------------
|            | SortStrategy (interface)      | - Définit la méthode de tri       |
|  STRATEGY  | SortByName.java               | - Trie par ordre alphabétique     |
|            | SortByAge.java                | - Trie par âge numérique          |
|--------------------------------------------------------------------------------
|            | UserObserver (interface)      | - Définit la méthode update()     |
| OBSERVER   | UserObservable (classe)       | - Gère la liste des observateurs  |
|            |                               | - Envoie les notifications        |

================================================================================


📊 Tableau des patterns utilisés
=============================================================================
| PATTERN           | ROLE DANS LE PROJET                                            |
|=============================================================================
| MVC               | Sépare la logique métier (Model), l'affichage (View)            |
|                   | et le contrôle (Controller)                                     |
|-----------------------------------------------------------------------------
| STRATEGIE         | Permet de changer dynamiquement l'algorithme de tri             |
|                   | (nom ou âge) sans modifier le reste du code                     |
|-----------------------------------------------------------------------------
| OBSERVATEUR       | La Vue s'enregistre auprès du Modèle et est automatiquement     |
|                   | notifiée à chaque modification de la liste                      |
=============================================================================
