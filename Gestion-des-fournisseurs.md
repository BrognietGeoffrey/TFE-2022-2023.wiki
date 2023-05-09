Un utilisateur peut être un habitant d'un immeuble mais peut être également un membre du conseil de gérance. 

# US-9.1 : Création d'un fournisseur 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin peuvent créer un utilisateur.

     En tant que client, je souhaite pouvoir créer des fournisseur afin d'avoir une base de données complètes pour l'ajout de facturier.  

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Fournisseurs doit exister dans la base de données

## Les détails de cette US

L'utilisateur peut cliquer sur un bouton "+" à côté de la liste des fournisseur dans l'ajout d'un facturier via la page du Facturier. 
Ce bouton ouvrira un Dialog (Fenêtre flottante de Primereact) avec les champs suivants pour créer le fournisseur : 
* Nom du fournisseur 
* Email du fournisseur
* Adresse du fournisseur
* Téléphone du fournisseur
* Numéro de compte du fournisseur
* Numéro de compte en banque du fournisseur
* Description du fournisseur

## Critères de validation de l'US

- [x] Le client peut ajouter un fournisseur sans problème

- [x] Si un fournisseur existe déjà, le fournisseur n'est pas crée et un message d'erreur s'affiche en indiquant l'erreur. 

## Route de l'API
````json 
method : POST
url : /api/fournisseurs/
body : 
{
  "name" : "Nom du fournisseur", 
  "email_fournisseur" : "email du fournisseur", 
  ...
}
````
Cette route ajoute toutes les informations fournies par l'utilisateur dans le formulaire d'ajout. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur


# US-9.2 : Modification d'un fournisseur 
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin peuvent créer un utilisateur.

     En tant que client, je souhaite pouvoir modifier des utilisateurs en cas de fautes de frappes ou changement de la part du fournisseur. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Fournisseurs doit exister dans la base de données
## Les détails de cette US

L'utilisateur, peut via la tableau regroupant tous les fournisseurs, se trouvant dans l'onglet Base de données => Fournisseurs, modifier les éléments qu'il veut dans le tableau directement. Celui-ci peut donc modifier les points suivants:  
* Nom du fournisseur 
* Email du fournisseur
* Adresse du fournisseur
* Téléphone du fournisseur
* Numéro de compte du fournisseur
* Numéro de compte en banque du fournisseur
* Description du fournisseur

L'utilisateur peut donc modifier un fournisseur. 

## Critères de validation de l'US

- [x] Le client peut modifier un fournisseur sans problème.

- [x] Si les éléments fournies correspondent à un fournisseur déjà existant, alors la modification ne se réalise pas. 

## Route de l'API
> Route pour l'ajout d'un utilisateur
````json 
method : PUT
url : /api/fournisseurs/
body : 
{
  Un ou plusieurs éléments cité ci-dessus
}
````

Cette route modifie toutes les informations changées dans le tableau par l'utilisateur. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-1.3 : Rechercher un fournisseur
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin et Moderator peuvent rechercher un utilisateur

     En tant que client, je souhaite pouvoir rechercher des fournisseurs afin de les retrouver de manière plus simples et rapides.  

# US-1.4 : Trier la liste des fournisseur
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin et Moderator peuvent rechercher un utilisateur

     En tant que client, je souhaite pouvoir trier la liste des fournisseurs sur les critères de mon choix afin de les retrouver plus facilement
