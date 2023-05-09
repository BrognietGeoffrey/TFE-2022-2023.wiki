Un client est une personne ou société interne à l'immeuble, il s'agit d'habitant propriétaire.  

# US-9.1 : Création d'un client/habitant 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin peuvent créer un utilisateur.

     En tant que client, je souhaite pouvoir créer des clients/habitants afin d'avoir une base de données complètes pour l'ajout de facturier.  

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Clients doit exister dans la base de données

## Les détails de cette US

L'utilisateur peut cliquer sur un bouton "+" à côté de la liste des clients dans l'ajout d'un facturier via la page du Facturier. 
Ce bouton ouvrira un Dialog (Fenêtre flottante de Primereact) avec les champs suivants pour créer le client : 
* Nom du client 
* Prénom du client
* Email du client
* Adresse du client
* Téléphone du client
* Numéro de compte du client
* Numéro de compte en banque du client
* Description du client

## Critères de validation de l'US

- [x] L'utilisateur peut ajouter un client sans problème

- [x] Si un client existe déjà, le client n'est pas crée et un message d'erreur s'affiche en indiquant l'erreur. 

## Route de l'API
````json 
method : POST
url : /api/clients/
body : 
{
  "name" : "Nom du client", 
  "email_client" : "email du client", 
  ...
}
````
Cette route ajoute toutes les informations fournies par l'utilisateur dans le formulaire d'ajout. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur


# US-9.2 : Modification d'un client 
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin et Moderator peuvent modifier un client.

     En tant que client, je souhaite pouvoir modifier des clients en cas de fautes de frappes ou changement de la part du client. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Clients doit exister dans la base de données
## Les détails de cette US

L'utilisateur, peut via la tableau regroupant tous les clients, se trouvant dans l'onglet Base de données => Clients, modifier les éléments qu'il veut dans le tableau directement. Celui-ci peut donc modifier les points suivants:  
* Nom du client 
* Prénom du client
* Email du client
* Adresse du client
* Téléphone du client
* Numéro de compte du client
* Numéro de compte en banque du client
* Description du client

L'utilisateur peut donc modifier un client. 

## Critères de validation de l'US

- [x] L'utilisateur peut modifier un client sans problème.

- [x] Si les éléments fournies correspondent à un client déjà existant, alors la modification ne se réalise pas. 

## Route de l'API
> Route pour la modification d'un client
````json 
method : PUT
url : /api/client/
body : 
{
  Un ou plusieurs éléments cité ci-dessus
}
````

Cette route modifie toutes les informations changées dans le tableau par l'utilisateur. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-9.3 : Rechercher un client
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin et Moderator peuvent rechercher un client

     En tant que client, je souhaite pouvoir rechercher des clients afin de les retrouver de manière plus simples et rapides.  

# US-9.4 : Trier la liste des clients
## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin et Moderator peuvent trier la liste des clients

     En tant que client, je souhaite pouvoir trier la liste des clients sur les critères de mon choix afin de les retrouver plus facilement
