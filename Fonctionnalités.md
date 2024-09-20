- **Gestion des utilisateurs** : Les utilisateurs peuvent se connecter à l'application avec des rôles spécifiques (ROLE_USER, ROLE_ADMIN). Chaque utilisateur voit et gère uniquement sa propre liste de jeux.
- **Liste des jeux de société** : Visualisez tous les jeux de société associés à l'utilisateur connecté, avec des filtres pour une recherche facile.
- **Ajout, modification et suppression de jeux** : Gérez les jeux de société directement depuis l'interface.
- **Gestion des types de jeux** : Chaque jeu peut être catégorisé selon plusieurs types.
- **Gestion des extensions** : Les jeux peuvent avoir des extensions, qui sont des ajouts spécifiques à un jeu principal.
- **Affichage en arborescence** : Les jeux et leurs extensions sont affichés sous forme d'une hiérarchie pour une meilleure visualisation.
- **Téléchargement d'images** : Associez des images aux jeux pour les rendre plus reconnaissables dans l'interface.
- **Création de compte** : Depuis la page de login, vous avez la possibilité de créer un compte USER.
- **Gestion des utilisateurs par l'administrateur** : Un utilisateur avec le rôle ADMIN peut gérer les utilisateurs (ajouter, modifier ou supprimer) via une interface dédiée.
- **Sécurité** : L'application intègre une gestion de la sécurité avec authentification et autorisation basée sur les rôles des utilisateurs.

## Utilisation
### Authentification
![img.png](login.png)

Lors de la connexion, un utilisateur avec le rôle ADMIN a accès à des fonctionnalités supplémentaires, telles que la gestion des utilisateurs. Les utilisateurs avec le rôle USER ne peuvent voir et gérer que leurs propres jeux.

### Enregistrement des utilisateurs
![img.png](register.png)

L'application permet aux utilisateurs de créer leur propre compte via un formulaire d'enregistrement. Voici comment utiliser cette fonctionnalité :

1. **Page de création de compte** : Sur la page de connexion, un bouton "Créer un compte" est disponible pour les nouveaux utilisateurs.
2. **Création d'un compte** : Sur la page d'enregistrement, l'utilisateur doit renseigner un nom d'utilisateur et un mot de passe. Ces informations sont ensuite envoyées et le mot de passe est encodé avant d'être stocké de manière sécurisée dans la base de données.
3. **Retour à la page de connexion** : Une fois le compte créé, l'utilisateur est redirigé vers la page de connexion pour accéder à l'application.

Si vous êtes administrateur, vous n'avez plus besoin de créer des comptes manuellement pour chaque utilisateur. Ils peuvent désormais s'enregistrer eux-mêmes directement via l'interface.

Cette fonctionnalité simplifie la gestion des utilisateurs et permet à l'application de gérer un plus grand nombre d'utilisateurs sans surcharge pour l'administrateur.

### Liste des Jeux
![img.png](game_list.png)

La page principale affiche une liste de tous les jeux de société associés à l'utilisateur connecté. Vous pouvez filtrer cette liste en utilisant le champ de recherche en haut de la page.

### Ajouter/Modifier un Jeu
![img.png](editGame.png)

Pour ajouter un nouveau jeu, cliquez sur le bouton "**Ajouter jeu**". Pour modifier un jeu existant, cliquez sur une ligne de la liste. Un formulaire s'affiche alors, vous permettant de remplir ou de modifier les informations suivantes :

* Nom du jeu
* Note du jeu
* Types de jeu (vous pouvez en sélectionner plusieurs)
* Nombre minimum et maximum de joueurs
* Âge minimum requis
* Temps de jeu moyen
* Image du jeu

### Gestion des Extensions
Si un jeu n'est pas une extension, un bouton "**Ajouter une extension**" apparaît dans le formulaire. En cliquant dessus, vous pouvez ajouter une nouvelle extension associée au jeu sélectionné. Les extensions existantes sont affichées sous forme de liste avec la possibilité de les supprimer.

### Suppression d'un Jeu
Vous pouvez supprimer un jeu ou une extension en cliquant sur le bouton "**Supprimer**" dans le formulaire d'édition.

### Gestion des Utilisateurs (Admin)
![img.png](users.png)

L'utilisateur avec le rôle ADMIN peut accéder à la gestion des utilisateurs via un menu dédié. Il peut ajouter de nouveaux utilisateurs, modifier leurs informations (nom d'utilisateur, mot de passe, rôle) ou les supprimer. Cependant, un contrôle est en place pour empêcher la suppression du dernier administrateur.

### Gestion de compte
![img.png](profil.png)

En tant qu'utilisateur, je peux éditer les informations de mon profil.<br>
