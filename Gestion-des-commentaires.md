# US-6.1 : Création d'un commentaire 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir créer des commentaires de manière simple et rapide. Cela servira de chat interne au conseil de gérance. La mise en place d'un chat en temps réel n'est pas nécessaire du fait que tous les membres ne travaillent pas en même temps sur l'application.   

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Comments doit exister dans la base de données

## Les détails de cette US

Le client peut créer, comme il le veut, un commentaire dans la section des commentaires. Il peut également indiquer que le commentaire est lié à une facture précise ou non.  

## Critères de validation de l'US

- [x] Le commentaire se créé parfaitement sans aucuns soucis
- [x] Le commentaire peut être lié à une facture sans aucun soucis 


## Route de l'API
````json 
method : POST
url : /api/comments
body : 
{
   "title" : "titre du commentaire", 
   "message: "contenu du commentaire", 
   "facture_id" : facture_id
}
````
Cette route créée des commentaires et liée une facture à ce commentaire   

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-6.2 : Accès aux commentaires

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite, tout comme l'historique, avoir accès au commentaire de manière direct quand je me connecte. Cela permet de directement savoir les nouvelles.   

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Comments doit exister dans la base de données

## Les détails de cette US

Le client peut accéder à tous les commentaires du membres de gérance.  

## Critères de validation de l'US

- [x] Les commentaires s'affiche, avec le titre, le contenu, la date de création et par qui. 


## Route de l'API
````json 
method : GET
url : /api/comments

````
Cette route récupère tous les commentaires de la base de données  

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur


