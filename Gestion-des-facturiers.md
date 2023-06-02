Un facturier ne peut être lié qu'à une seule facture, un seule décompte, un seul extrait, un seul libellé, un seul objet, une seule TVA et un seul client et/ou fournisseur. 


# US-7.1 : Création d'un facturier 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir ajouter un facturier via l'ajout d'une facture. Je veux que l'ajout du facturier se fasse de manière automatique après l'ajout d'une facture. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Factures doit exister dans la base de données. 
- La table des Extraits, Décomptes, Tvas, des Libelles et des Objets doivent exister dans la base de données. 
- La table des Clients et des Fournisseurs doivent exister. 

***

- La fonctionnalité de création des factures doit être fonctionnelle 
- La fonctionnalité de récupération des clients, des fournisseurs, des décomptes, des tvas, des libellés, des objets et des extraits doit être opérationnelle 

Cette US dépends principalement de la création des factures, sans ça l'US ne peut pas être réalisée. 


## Les détails de cette US

Le client peut, via le bouton Facturier dans la barre de navigation et via le bouton ajout dans la page du Facturier, ajouter une nouvelle facture dans la base de données. Le formulaire d'ajout se présente comme ceci : 
* N° de facture
* N° de facture du syndicat de l'immeuble
* Date de facture
* Montant de la facture 
* Libelle de la facture
* Objet de la facture
* Decompte de la facture
* Fournisseur de la facture
* Client de la facture
* Extrait de la facture
* Tva de la facture

## Critères de validation de l'US

- [x] Le client peut ajouter une facture sans problème

- [x] Si le numéro de facture existe déjà, il n'est pas possible de l'ajouter dans la base de données ni même d'ajouter un facturier dans la base de données

- [x] Si un des éléments requis n'est pas complété ou erroné, alors la facture n'est pas ajoutée dans la base de données ni même le facturier. 

- [x] Si la facture n'a pas pu être ajouté, alors les champs d'ajout reste remplis jusqu'à ce que l'ajout puisse se faire. 
- [x] Si le facturier n'a pas pu être ajouté, alors aucune facture ne sera ajouté dans la base de données. 


## Route de l'API
````json 
method : POST
url : /api/facturiers
body : 
{
  "facture_id" : "num_facture", 
  "decompte_id" : "num_facture_lamy", 
  "libelle_id" : libelle_id, 
  ...
}
````
Cette route ajoute toutes les informations fournies par l'utilisateur dans le formulaire d'ajout. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-7.2 : Modification d'un facturier 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir modifier le status d'un facturier directement dans le tableau regroupant tous les facturiers. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Factures et des Facturiers doivent exister
- La table des Extraits doit pouvoir exister

## Les détails de cette US

Le client, peut dans un tableau regroupant toutes les facturiers, appuyer sur le statut de la facture. Celui-ci ouvrira une fenêtre demandant d'indiquer l'extrait de la facture. Une fois fais, la facture passera automatiquement en "payée et l'extrait sera ajouté dans le facturier. 

## Critères de validation de l'US

- [x] Le client peut modifier le statut de la facture sans problème

- [x] Si le numéro de l'extrait existe déjà, aucune modification de statut et aucun ajout d'extrait sera réalisé



## Route de l'API
Pour réaliser cette modification, il est nécessaire de passer par " différentes routes : 
> Tout d'abord on ajoute l'extrait
````json 
method : POST
url : /api/extrait/
body : 
{
   "num_extrait" : num_extrait, 
   "montant": montant de l'extrait, 
   "date_extrait" : date de l'extrait,
   "description" : "Description de l'extrait
}
````
> Ensuite nous modifions le facturier pour ajouter l'extrait_id que nous venons de créer 
````json 
method : PUT
url : /api/facturiers/:id
body : 
{
   "extrait_id" : extrait_id
}
````
> Et enfin, nous modifions la facture en question pour passer le status de la facture en "true"
````json
method : PUT
url : /api/facture/:id
body : 
{
  "estpaye" : Boolean passé en true
}
````

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-7.3 : Consulter la liste de tous les facturiers 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir consulter la liste de tous les facturiers 

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Factures, Decomptes, Extraits, Libelles, Objets, Clients et Fournisseurs doivent exister dans la base de données 
- Les fonctions de récupérations doivent exister pour les tables cités ci-dessus


## Les détails de cette US

Le client peut, via le bouton "Facturier" dans la barre de navigation, accéder à la liste des facturiers 


## Critères de validation de l'US

- [x] Le client peut avoir accès à toutes la liste des facturiers. 

## Route de l'API
````json
method : GET
url : /api/facturiers
}
````
Cette route récupère tous les facturiers. 

✅ Si la requête est un succès, le tableau s'affiche bien avec toutes les données

❌ Si la requête n'est pas un succès ou s'il n'y pas de données, le tableau affiche qu'il n'y a pas de données. 


# US-7.4 : Trier le facturiers

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir trier la liste des facturiers selon la colonne choisie. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Facturiers doit exister dans la base de données 

## Les détails de cette US

Le client peut, via le bouton de tri dans la table regroupant les facturiers, trier selon son numéro de facture, son montant, son extrait, sa date, si oui ou non elle est payé, son fournisseur ou son client.  

## Critères de validation de l'US

- [x] Le client peut trier la liste des factures comme il le souhaite. 

# US-7.5 : Rechercher un facturier dans la liste des facturiers

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir rechercher un facturier selon les critères de mon choix. 

# US-7.6 : Création d'un facturier via l'ajout OCR

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir ajouter un facturier via l'ajout OCR, cela veut dire que je souhaite pouvoir compléter les informations requises grâce au scan d'un document ou d'une photo directement dans l'application. 

## 💼 Prérequis pour la réalisation de cette US : 
- La table des Factures doit exister dans la base de données. 
- La table des Extraits, Décomptes, Tvas, des Libelles et des Objets doivent exister dans la base de données. 
- La table des Clients et des Fournisseurs doivent exister. 
- Un système OCR doit être mis en place

***

- La fonctionnalité de scan ou de prise de photo doit être fonctionnelle
- La fonctionnalité d'autocomplétion doit être fonctionnelle
- La fonctionnalité de récupération des clients, des fournisseurs, des décomptes, des tvas, des libellés, des objets et des extraits doit être opérationnelle 

Cette US dépends principalement de la création des factures, sans ça l'US ne peut pas être réalisée. 


## Les détails de cette US

Le client peut, via le bouton Facturier dans la barre de navigation et via le bouton ajout dans la page du Facturier, ajouter une nouvelle facture dans la base de données. Le formulaire d'ajout se présente comme ceci : 
* N° de facture
* N° de facture du syndicat de l'immeuble
* Date de facture
* Montant de la facture 
* Libelle de la facture
* Objet de la facture
* Decompte de la facture
* Fournisseur de la facture
* Client de la facture
* Extrait de la facture
* Tva de la facture

## Critères de validation de l'US

- [x] Les champs se complètent automatiquement.

- [x] Le client peut changer la valeur des champs si jamais il y a une erreur.

- [x] Si un des éléments requis n'est pas complété ou erroné, alors la facture n'est pas ajoutée dans la base de données ni même le facturier. 

- [x] Si la facture n'a pas pu être ajouté, alors les champs d'ajout reste remplis jusqu'à ce que l'ajout puisse se faire. 
- [x] Si le facturier n'a pas pu être ajouté, alors aucune facture ne sera ajouté dans la base de données. 


## Route de qui récupère les informations de la facture 
````json
method : POST
url : /api/ocr-mindee
body : 
{
    Toutes les informations récupérées par Mindee
}
````
## Route pour l'ajout du facturier
````json 
method : POST
url : /api/facturiers
body : 
{
  "facture_id" : "num_facture", 
  "decompte_id" : "num_facture_lamy", 
  "libelle_id" : libelle_id, 
  ...
}
````
Cette route ajoute toutes les informations fournies par l'utilisateur dans le formulaire d'ajout. 
Comme précisé dans les critères de validations : 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur


