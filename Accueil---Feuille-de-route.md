Une médiathèque souhaite créer une application de gestion de ses médias et de ses
emprunteurs.

Son cahier des charges fait apparaître les entités suivantes :

- Un média représente un objet qu’on peut emprunter.
o Il peut s’agir d’un livre, d’un CD audio ou d’un DVD
o Il a :
▪ Donc un type (Livre, CD ou DVD)
▪ Un identifiant unique dont le format diffère selon le type
▪ Un titre
▪ Un nombre d’exemplaire (*)

o On peut lui demander :
▪ Une description
▪ Le nombre d’exemplaires disponibles
▪ La date de prochaine disponibilité

----------------

- Un livre est un média
o Il a :
▪ Un ISBN comme identifiant unique
▪ Un auteur
▪ Un genre appartenant à Policer/Essai/SF/Conte/Roman/Biographie
▪ Une maison d’édition
▪ Un nombre de pages

-----------------

- Un CD audio est un média
o Il a :
▪ Un DiscId comme identifiant unique
▪ Un groupe
▪ Un genre appartenant à Pop/Rock/Classique/Jazz/Rap
▪ Une maison de production
▪ Une durée en minutes

-----------------

- Un DVD est un média
o Il a :
▪ Un EIRD comme identifiant unique
▪ Un réalisateur
▪ Un genre appartenant à Comédie/Drame/Thriller/Action/SF
▪ Une maison de production
▪ Une durée en minutes

----------------

- Un emprunteur peut emprunter jusqu’à 3 médias
o Il a :
▪ Un identifiant unique
▪ Un nom
▪ Un prénom
▪ Une adresse email
o On peut lui demander
▪ La liste de ses emprunts
- Un emprunt associe un emprunteur avec un média. Cet emprunt est daté. S’il excède
3 semaines, il est « en retard »

-------------------

- Une médiathèque
o Elle est unique
o Elle a :
▪ Une liste des médias
▪ Une liste des emprunteurs
▪ Une liste des emprunts
o On peut lui demander
▪ D’ajouter / supprimer un emprunteur
▪ D’ajouter / supprimer un média
▪ D’ajouter / retirer un exemplaire d’un média
▪ Emprunter un média pour un emprunteur
▪ Rendre un média pour un emprunteur
▪ D’envoyer un mail à tous les emprunteurs avec la liste des emprunts
en retard
▪ De se sauver en string JSON
▪ De se charger à partir d’un string JSON

(*) attribut modifiable


Aussi, écrivez le code applicatif répondant à ce cahier des charges en utilisant les concepts
nécessaires de la programmation orientée objet (classe, héritage, polymorphisme,
généricité, patron de conception, etc.)

L’application démontrera son bon fonctionnement avec une séquence d’appel du genre :
• Chargement de la médiathèque
• Ajout d’un média de chaque type
• Ajout d’un emprunteur
• Emprunt d’un média
• Retour d’un média
• Envoi d’un mail à tous les emprunteurs avec au moins un emprunt en retard
• Sauvegarde de la médiathèque

Le code devra être :
• Écrit en Typescript
• Commenté
Pour vous aider :
• En Typescript, il existe « readonly » équivalent au « public final » de Java
• Le fichier utils.ts contient quelques classes et fonctions utiles au projet
