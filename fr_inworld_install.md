# Etapes
* Créer un cube qui sera le "terminal"
* Ajouter les scripts dedans (attention, tous les scripts doivent être dans la prim root)
* Ajouter la notecard et la configurer
* Cliquer sur le cube pour l'initialiser

# Détails
* Le owner du terminal doit être "estate manager".
* Créer une toute petite parcelle en y interdisant l'acces puis y poser le terminal dessus.
* Découper les parcelles mises à disposition.
* Noter un point de coordonnées à l'intérieur de cette parcelle.
* Ajouter le point de coordonnées de chaque parcelle mise à disposition dans la notecard.

# Détails de la notecard
## terminal_password
Ceci est le mot de passe du terminal qui sert au site web pour parler au terminal.
## max_parcels_per_user
Cette valeur est la quantité de parcelles que peut louer un même avatar (par défaut 1).
## renting_duration
Cette valeur est la durée de location limite (en jours). Un script tourne sur le site web et permet de remettre la parcelle à zéro si la date est dépassée donc la personne louant la parcelle doit revenir avant la date limite pour renouveller sa location.
## default_owner
Ceci est l'uuid du owner par défaut à qui sera remise la parcelle quand la date sera expirée (il peut être différent du owner du terminal et pas forcément estate manager).
## default_title
Ceci est le nom de la parcelle qui sera remis quand la date sera expirée.
## default_desc
Ceci est la description de la parcelle qui sera remise quand la date sera expirée.
## Les parcelles...
Comme déjà dit (pour ceux qui suivent pas), on doit donner un point de coordonnées pris dans chaque parcelle mise à disposition (pas besoin de la valeur en z).
Chaque parcelle doit être entrée sur une ligne comme ceci : 

```
parcel=<32,32,0>
parcel=<195,67,0>
```
etc...
Bien sûr, ne pas mettre à disposition la parcelle sur laquelle le cube est posé...

# Les infos dans le chat
Le script possède un systeme de "logging" qui centralise les informations affichées dans le chat et sur le cube.
Si vous avez trop d'infos affichées (ou pas assez), vous pouvez changer le "niveau de log".
Pour cela, editer le script "logging.lsl" et changer la valeur de "logging_level" entre 5 (peu de blabla) et 7 (trop de blabla)
