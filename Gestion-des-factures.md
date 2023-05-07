Une facture peut être lié à un fournisseur et/ou un client. Cette facture peut également avoir la status de payé ou non. 

# US-2.1 : Création de factures 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir ajouter des factures de manière simple et rapide.

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Factures doit exister dans la base de données
- La table des Décomptes doit exister dans la base de données
- La table des Tvas, des Libelles et des Objets doivent exister dans la base de données 

## Les détails de cette US

Le client peut, via le bouton Facturier dans la barre de navigation et via le bouton ajout dans la page du Facturier, ajouter une nouvelle facture dans la base de données. Le formulaire d'ajout se présente comme ceci : 
* N° de facture
* N° de facture du syndicat de l'immeuble
* Date de facture
* Montant de la facture 
* Libelle de la facture
* Objet de la facture
* Decompte de la facture
* Extrait de la facture
* Tva de la facture

## Critères de validation de l'US

- [x] Le client peut ajouter une facture sans problème

- [x] Si le numéro de facture existe déjà, il n'est pas possible de l'ajouter dans la base de données 

- [x] Si un des éléments requis n'est pas complété, alors la facture n'est pas ajoutée dans la base de données


## Route de l'API
````json 
method : POST
url : /api/facture
body : 
{
  "num_facture" : "num_facture", 
  "num_facture_lamy" : "num_facture_lamy", 
  "libelle_id" : libelle_id, 
  "montant" : montant
  ...
}
````
Cette route ajoute toutes les informations fournies par l'utilisateur dans le formulaire d'ajout. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-2.2 : Modification de factures 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir modifier certains éléments des factures de manière simple et rapide.

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Factures doit exister dans la base de données
- La table des Décomptes doit exister dans la base de données
- La table des Tvas, des Libelles et des Objets doivent exister dans la base de données 

## Les détails de cette US

Le client, peut dans un tableau regroupant toutes les factures, appuyer sur un bouton qui rendra la colonne modifiable et pourra donc modifier le champ qu'il voudra. 

## Critères de validation de l'US

- [x] Le client peut modifier une facture sans problème

- [x] Si le numéro de facture existe déjà, il n'est pas possible de modifier ce champ dans la base de données 



## Route de l'API
````json 
method : PUT
url : /api/facture/:id
body : 
{
  
  ...
}
````
Cette route modifie la facture selon son id, seule la facture possédant l'id indiqué sera modifiée. 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-2.3 : Rechercher des factures 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir rechercher des factures de manières simples et rapide. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Factures doit exister dans la base de données


## Les détails de cette US

Le client peut via un bouton de recherche dans le tableau regroupant les factures, chercher le numéro d'une facture, son montant, son extrait, ... 


## Critères de validation de l'US

- [x] Le client peut rechercher une facture sans problème


# US-2.4 : Trier les factures 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir trier la liste des factures selon la colonne choisie. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Factures doit exister dans la base de données 

## Les détails de cette US

Le client peut, via le bouton de tri dans la table regroupant les factures, trier selon son numéro de facture, son montant, son extrait, sa date, si oui ou non elle est payé. 

## Critères de validation de l'US

- [x] Le client peut trier la liste des factures comme il le souhaite. 
 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-2.5 : Consulter la liste des factures 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir consulter la liste des factures simplement et rapidement. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Factures doit exister dans la base de données 

## Les détails de cette US

Le client peut, via le bouton "Base de données" et ensuite l'onglet "Factures", accéder à toutes les factures qui ont été ajoutées

## Critères de validation de l'US

- [x] Le client peut consulter la liste des factures
 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur
