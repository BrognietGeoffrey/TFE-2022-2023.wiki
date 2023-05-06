# US-4.1 : Création d'un mail 

## 🚫 Qui a accès à cette US ?

Tous les utilisateurs peuvent envoyer des mails. 

     En tant que client et utilisateurs, nous souhaitons pouvoir communiquer via mail directement depuis l'application, du moins lancer la conversation. Que ce soit pour une plainte, recommandation, remarque ou facture impayé dans le cas d'un mauvais payeur pour l'immeuble. 

## 💼 Prérequis pour la réalisation de cette US : 
- Le service de mail doit être configuré avec l'adresse mail du conseil de gérance. 

## Les détails de cette US

Le client ou l'utilisateur peur créer et envoyer un mail directement depuis l'application. 

## Critères de validation de l'US

- [x] Le mail s'envoie parfaitement, son contenu est intact et la reception du mail se réalise bien.  


## Route de l'API
````json 
method : POST
url : /api/sendMail
body : 
{
  "subject" : "Sujet du mail", 
  "message" : "contenu du mail"
}
````
Cette route permet de créer et envoyer un mail directement au conseil de gérance ou directement chez un utilisateur.  

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

