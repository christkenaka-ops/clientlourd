# SAVClientLourd — application C# / SQLite

Application **client lourd Windows WPF** réalisée à partir du cahier des charges et de la fiche de conception UML fournis.

> Le cahier des charges décrit à l'origine une application web responsive + API REST. Pour répondre à la demande « client lourd dans Visual Studio Code », cette version transpose le périmètre fonctionnel en **WPF desktop + SQLite local**. Les exigences web (responsive navigateur, HTTPS/TLS, API REST, e-mail/SMS) ne sont donc pas implémentées dans cette variante locale.

## Prérequis
- Windows 10/11
- .NET 8 SDK
- Visual Studio Code
- Extension **C# Dev Kit** (Microsoft)

## Ouvrir dans VS Code
1. Décompresser le projet.
2. Ouvrir le dossier `SAVClientLourd` dans VS Code.
3. Terminal :
   ```powershell
   dotnet restore
   dotnet build
   dotnet run
   ```
4. La base `sav.db` est créée automatiquement dans le dossier de l'exécutable.

## Comptes de démonstration
| Rôle | Email | Mot de passe |
|---|---|---|
| Responsable SAV | admin@sav.local | admin |
| Conseiller SAV | conseiller@sav.local | sav |
| Entrepôt / Logistique | logistique@sav.local | log |
| Service financier | finance@sav.local | fin |
| Client | client@sav.local | client |

## Couverture fonctionnelle
- UC1 Créer une demande SAV
- UC2 Joindre des preuves
- UC3 Suivre un dossier via la grille et son historique
- UC4 Échanger avec le SAV
- UC5 Qualifier la demande
- UC6 Vérifier l'éligibilité
- UC7 Proposer une solution
- UC8 Autoriser un retour
- UC9 Réceptionner un retour
- UC10 Organiser un échange
- UC11 Émettre un avoir ou un remboursement
- UC12 Clore le dossier
- UC13 Tableau de bord et indicateurs

## Structure
- `Models/` : entités correspondant au diagramme de classes
- `Data/` : réservé aux scripts/exports de données
- `Services/Database.cs` : SQLite, création du schéma, seed et opérations métier
- `Views/LoginWindow.*` : authentification
- `Views/MainWindow.*` : interface de gestion SAV

## Limites à traiter pour une V2
- mot de passe hashé et vraie gestion des permissions par écran/action
- sélection réelle des fichiers avec validation format/taille et stockage sécurisé
- pièces jointes binaires plutôt que chemin texte
- génération PDF du bon de retour
- notifications e-mail/SMS
- règles d'éligibilité paramétrables
- gestion de commande/date d'achat pour calcul automatique de garantie
- audit renforcé et RGPD
- tests unitaires et tests fonctionnels
- architecture API si retour à l'exigence web du cahier des charges
