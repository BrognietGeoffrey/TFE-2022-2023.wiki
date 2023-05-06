# US-8.1 : Création d'un libellé 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir créer des libellés que je pourrais utiliser pour réaliser la comptabilité lorsque que j'ajoute des factures.    

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Libelles doit exister dans la base de données

## Les détails de cette US

Le client peut créer des libellés dans la section de création des libellés.  

## Critères de validation de l'US

- [x] Le libellé se créé sans soucis.


## Route de l'API
````json 
method : POST
url : /api/libelle
body : 
{
   "title" : "titre du libelle", 
}
````
Cette route créée des libellés 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-8.2 : Modification d'un libellé 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir modifier des libellés. Cela est toujours utile en cas de faute de frappe ou de changement de comptabilité. 

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Libelles doit exister dans la base de données

## Les détails de cette US

Le client peut modifier des libellés dans la tableau regroupant tous les libellés.  

## Critères de validation de l'US

- [x] Le libellé se modifie sans soucis.


## Route de l'API
````json 
method : PUT
url : /api/libelle/:id
body : 
{
   "title" : "titre du libelle", 
}
````
Cette route modifie des libellés 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-8.3 : Création d'un objet 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir créer des objets que je pourrais utiliser pour réaliser la comptabilité lorsque que j'ajoute des factures.    

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Objets doit exister dans la base de données

## Les détails de cette US

Le client peut créer des objets dans la section de création des objets.  

## Critères de validation de l'US

- [x] L'objet se créé sans soucis.


## Route de l'API
````json 
method : POST
url : /api/objet
body : 
{
   "title" : "titre de l'objet", 
}
````
Cette route créée des objets 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur
a requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-8.4 : Modification d'un objet 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir modifier des objets. Cela est toujours utile en cas de faute de frappe ou de changement de comptabilité. 

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Objets doit exister dans la base de données

## Les détails de cette US

Le client peut modifier des objets dans la tableau regroupant tous les objets.  

## Critères de validation de l'US

- [x] L'objet se modifie sans soucis.


## Route de l'API
````json 
method : PUT
url : /api/objet/:id
body : 
{
   "title" : "titre de l'objet", 
}
````
Cette route modifie des objets 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur


# US-8.5 : Création d'une TVA 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir créer des TVA facilement. Les factures possèdent des TVA différentes et il est nécessaire de pouvoir en rajouter si changement de législations, de comptabilité ou de simplement de taux.   

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables TVA doit exister dans la base de données

## Les détails de cette US

Le client peut créer des TVA dans la section de création des TVA.  

## Critères de validation de l'US

- [x] La TVA se créé sans soucis.


## Route de l'API
````json 
method : POST
url : /api/tva
body : 
{
   "tva_value" : Valeur de la TVA,
   "tva_description" : "Description de la TVA 
}
````
Cette route créée des TVA 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-8.6 : Modification d'une TVA 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir modifier des TVA. Cela est toujours utile en cas de faute de frappe ou de changement de comptabilité. 

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables TVA doit exister dans la base de données

## Les détails de cette US

Le client peut modifier des TVA dans la tableau regroupant toutes les TVA.  

## Critères de validation de l'US

- [x] La TVA se modifie sans soucis.


## Route de l'API
````json 
method : PUT
url : /api/tva/:id
body : 
{
   "tva_value" : valeur de la TVA,
   "tva_description : "Description de la TVA 
}
````
Cette route modifie des TVA 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-8.7 : Création d'un décompte 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir créer des décomptes que je pourrais utiliser pour réaliser la comptabilité lorsque que j'ajoute des factures.    

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Decomptes doit exister dans la base de données

## Les détails de cette US

Le client peut créer des décomptes dans la section de création des décomptes.  

## Critères de validation de l'US

- [x] Le décompte se créé sans soucis.


## Route de l'API
````json 
method : POST
url : /api/decomptes
body : 
{
   "num_decompte" : "Numéro du décompte",
   "title_decompte: "Titre du décompte"
 
}
````
Cette route créée des décomptes 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

# US-8.8 : Modification d'un décompte 

## 🚫 Qui a accès à cette US ?

Seuls les membres du conseil de gérance ayant le role Admin ou Moderator peuvent avoir accès à cette fonctionnalité

     En tant que client, je souhaite pouvoir modifier des décomptes que ce soit à cause de fautes de frappe, de changement de comptabilité ou tout autre raison

## 💼 Prérequis pour la réalisation de cette US : 
- Les tables Decomptes doit exister dans la base de données

## Les détails de cette US

Le client peut modifier des décomptes dans le tableau regroupant la listes des décomptes  

## Critères de validation de l'US

- [x] Le décompte se modifie sans soucis.


## Route de l'API
````json 
method : PUT
url : /api/decomptes/:id
body : 
{
   "num_decompte" : "Numéro du décompte",
   "title_decompte: "Titre du décompte"
 
}
````
Cette route modifie des décomptes 

✅ Si la requête est un succès, un message de confirmation s'affiche. 

❌ Si la requête n'est pas un succès, la route ne rajoute rien et indique un message d'erreur

