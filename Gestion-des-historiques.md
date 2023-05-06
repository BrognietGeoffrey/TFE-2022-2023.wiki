# US-3.1 : Création d'un historique 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir avoir une liste des actions réalisés lors d'ajout, de modification ou de suppression d'éléments. 

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Factures, Facturiers, Decomptes, Tva, Libelles, Client, CompteClient, Fournisseur, CompteFournisseur, Comments, Extraits, User doivent exister dans la base de données

## Les détails de cette US

Le client, après chaque modification, ajout, suppression, se voit ajouter dans l'historique des actions son action. Cela permet de garder une traçabilité des actions des membres du conseil de gérance. 

## Critères de validation de l'US

- [x] Un historique se créé à chaque modification, ajout ou suppression d'un élément. 


## Route de l'API
````json 
method : POST
url : /api/logs
body : 
{
  "facture_id" : facture_id, 
  "facturier_id": facturier_id, 
  "decompte_id" : decompte_id,
  ...
}
````
Cette route ajoute toutes les actions liés à l'ajout, suppression ou modification d'éléments.  

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-3.2 : Accès à l'historique 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir accéder de manière immédiate à l'historique des modifications, ajouts ou suppression. Cela permet, lors de la connexion de voir ce qui a été réalisé.  

## 💼 Prérequis pour la réalisation de cette US : 
- La table Logs doit exister dans la base de données

## Les détails de cette US

Le client peut directement sur la page des analyses, avoir un accès à l'historique et son contenu. Il peut donc voir qui a fait la modification, quand et quoi. 

## Critères de validation de l'US

- [x] L'accès à l'historique est complet, avec toutes les informations nécessaires.  


## Route de l'API
````json 
method : GET
url : /api/logs
````
Cette route récupère tout l'historique de la base de données  

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur
