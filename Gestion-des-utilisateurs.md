Un utilisateur peut être un habitant d'un immeuble mais peut être également un membre du conseil de gérance. 

# US-1.1 : Création d'un utilisateur 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin peuvent créer un utilisateur.

     En tant que client, je souhaite pouvoir créer des utilisateurs selon un rôle. Ce rôle définit ces accès dans le site. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Roles doit exister dans la base de données
- La tables des UserRoles doit exister dans la base de données 

- Les rôles doivent être déjà présent dans la table des Rôles, actuellement ils sont au nombres de trois : 

  * Admin (Utilisateurs ayant le plus de droit) 
  * Moderator (Les comptables ou personnes qui gèrent la comptabilité)
  * User (Les habitants de l'immeuble) 

## Les détails de cette US

L'utilisateur peut cliquer sur un bouton "Ajouter un utilisateur" via la page du Profile de l'utilisateur (profile d'un admin). 
Ce bouton ouvrira un Dialog (Fenêtre flottante de Primereact) avec les champs suivants pour créer l'utilisateur : 
* Nom d'utilisateur 
* Email 
* Mot de passe
* Confirmer mot de passe
* Role (sous forme de liste qui comprends les trois rôles cités ci-dessus)

## Critères de validation de l'US

- [x] Le client peut ajouter un utilisateur sans problème, avec le rôle souhaité.

- [x] Si un utilisateur existe déjà, l'utilisateur n'est pas crée et un message d'erreur s'affiche en indiquant l'erreur. 

- [x] Si le mot de passe n'est pas le même que sa confirmation, l'utilisateur n'est pas crée et un message d'erreur s'affiche en indiquant l'erreur

## Route de l'API
````json 
method : POST
url : /api/auth/signup
body : 
{
  "username" : "username", 
  "email" : "email", 
  ...
}
````
Cette route ajoute toutes les informations fournies par l'utilisateur dans le formulaire d'ajout. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur


# US-1.2 : Création d'un utilisateur lié à un client
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin peuvent créer un utilisateur.

     En tant que client, je souhaite pouvoir créer des utilisateurs selon un rôle. Ce rôle définit ces accès dans le site. Je souhaite également avoir la possibilité de le lier à un client 

## 💼 Prérequis pour la réalisation de cette US : 
- Etant donné que cet US ressemble à la première US mais avec une fonctionnalité en plus, les prérequis sont l'US-1.1 et ses prérequis

## Les détails de cette US

L'utilisateur peut cliquer sur un bouton "Ajouter un utilisateur" via la page du Profile de l'utilisateur (profile d'un admin). 
Ce bouton ouvrira un Dialog (Fenêtre flottante de Primereact) avec les champs suivants pour créer l'utilisateur : 
* Nom d'utilisateur 
* Email 
* Mot de passe
* Confirmer mot de passe
* Role (sous forme de liste qui comprends les trois rôles cités ci-dessus)

Le client peut ensuite ajouter un client qui sera lié à l'utilisateur qu'il est en train de créer. Un bouton "Appuyer pour ajouter un lier l'utilisateur à un client" sert à afficher une autre partie du formulaire. Ce formulaire est composé des points suivants : 
* Prénom du client
* Nom du client
* Téléphone du client 
* Adresse du client 
* Numéro de compte du client (optionnel) 
* Numéro de compte en banque du client (optionnel)

Ces champs permettent l'ajout d'un client

## Critères de validation de l'US

- [x] Le client peut ajouter un utilisateur sans problème et le lié un à un client sans problème non plus

- [x] Si un utilisateur ou un client existe déjà, l'utilisateur et le client n'est pas crée et un message d'erreur s'affiche en indiquant l'erreur. 

- [x] Si le mot de passe n'est pas le même que sa confirmation, l'utilisateur et le client n'est pas crée et un message d'erreur s'affiche en indiquant l'erreur

## Route de l'API
> Route pour l'ajout d'un utilisateur
````json 
method : POST
url : /api/auth/signup
body : 
{
  "username" : "username", 
  "email" : "email", 
  ...
}
````
> Route pour l'ajout d'un client
````json
method : POST
url : /api/client
body : 
{
"name" : "name", 
"firstname" : "firstname", 
"email" : "email", 
"adresse_client" : "adresse du client"
...
}
````
> Route pour l'ajout du compte client (le facturier est lié au compte client qui est lié au client)
````json 
method : POST
url : /api/compteClients
body : 
{
"numCompteClient" : numéro de compte client
"Num_compte_banque" : "numéro de compte en banque"
"client_id" : client_id
}
````

Cette route ajoute toutes les informations fournies par l'utilisateur dans le formulaire d'ajout. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-1.3 : Rechercher un utilisateur
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin et Moderator peuvent rechercher un utilisateur

     En tant que client, je souhaite pouvoir rechercher des utilisateurs afin de les retrouver de manière plus simples et rapides.  

# US-1.4 : Trier la liste des utilisateurs
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin et Moderator peuvent rechercher un utilisateur

     En tant que client, je souhaite pouvoir trier la liste des utilisateurs sur les critères de mon choix afin de les retrouver plus facilement
