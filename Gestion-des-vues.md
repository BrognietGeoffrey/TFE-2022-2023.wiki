# US-4.1 : Création d'une vue 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir créer des vues qui regroupe certaines données. Ceci doit être dynamique et doit être facilement compréhensible.  

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Factures et Facturiers doivent exister dans la base de données

## Les détails de cette US

Le client peut créer une vue selon ce qu'il cherche. S'il cherche une facture possédant tel libelle, il doit être capable de le faire sans aucun problème et de manière intuitive. 

## Critères de validation de l'US

- [x] Une vue se créé selon les critères du client. Elle doit se créer sans aucun problème même si il n'y a aucune donnée à indiquer.  


## Route de l'API
````json 
method : POST
url : /api/createView
body : 
{
  Fonction qui récupère toutes les informations données afin d'y créer une requête sql
}
````
Cette route créée une vue de manière simple et dynamique.   

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-4.2 : Liste des vues

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir accéder à la liste des vues et leurs données de manière simple.  

## 💼 Prérequis pour la réalisation de cette US : 
- La ou les vues doivent exister dans la base de données

## Les détails de cette US

Le client peut, via un bouton, accéder à toute la liste des vues. Dans cette liste, il est possible d'agrandir une colonne afin d'y afficher les informations de la vue. 

## Critères de validation de l'US

- [x] Une liste doit être présente ainsi que les données des vues.  


## Route de l'API
````json 
method : GET
url : /api/getViews
body : 
````
Cette route récupère toutes les vues qui se trouvent dans la base de données.   

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-4.3 : Suppression d'une vue 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir supprimer une vue qui ne m'est plus utile. Cela permettra de garder une liste de vues ordonnées et remplies seulement par les vues qui sont toujours d'actualités. 

## 💼 Prérequis pour la réalisation de cette US : 
- La ou les vues doivent exister dans la base de données

## Les détails de cette US

Le client peut supprimer, s'il le souhaite, une vue qui ne l'intéresse plus. 

## Critères de validation de l'US

- [x] La vue se supprime sans soucis  


## Route de l'API
````json 
method : DELETE
url : /api/deleteView/:id
````
Cette route supprime la vue.   

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur


