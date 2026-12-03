# Diagramme de Gantt — SAVClientLourd

Ce planning estimatif décrit les étapes de réalisation et de livraison du client lourd SAV en WPF avec une base SQLite locale. Il s'appuie sur le périmètre fonctionnel du projet ; les dates ne constituent pas un relevé de l'avancement réel.

```mermaid
gantt
    title Planification estimative de SAVClientLourd
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    excludes weekends

    section Cadrage et conception
    Cadrage du besoin SAV et des rôles       :a1, 2026-11-02, 3d
    Conception des données et des écrans     :a2, after a1, 4d

    section Socle technique
    Initialisation WPF et configuration .NET :b1, after a2, 3d
    Création du schéma SQLite et des données :b2, after b1, 4d
    Connexion et comptes utilisateurs        :b3, after b2, 3d

    section Fonctionnalités métier
    Gestion des demandes SAV                 :c1, after b3, 5d
    Qualification et suivi des dossiers      :c2, after c1, 4d
    Solutions, retours et remboursements     :c3, after c2, 5d
    Tableau de bord et indicateurs           :c4, after c3, 3d

    section Vérification et livraison
    Tests fonctionnels et corrections        :d1, after c4, 5d
    Documentation et préparation de livraison :d2, after d1, 2d
    Livraison du client Windows              :milestone, after d2, 0d
```

Les étapes couvrent notamment les demandes, leur historique, les échanges avec le SAV, les retours, les solutions proposées et le tableau de bord. Le projet utilise SQLite localement : Docker n'est pas nécessaire pour son lancement.
