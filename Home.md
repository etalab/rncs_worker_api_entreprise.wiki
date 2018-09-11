## Analyse du stock des tribunaux de commerce après import

* Au sein d'un même fichier de stock, un même numéro siren peut avoir deux numéros de gestion différents enregistrés avec le label "Création". A la date du stock, deux dossiers sont donc conservés pour un même numéro de siren, au sein d'un même greffe. S'agit-il d'une mise à jour avec un mauvais label ? Quel enregistrement choisir de ce cas là ? 
Ex: code_greffe 3902, siren 377585823, fichier 3902_S1_20170504_1_PM.csv

Quels sont les cas où le triplet (code greffe, siren, numéro de gestion) n'est plus un identifiant valide des dossiers au sein d'un même fichier de stock ? 

* Un même numéro de siren pour deux enregistrements avec le label "Création" dans deux greffes différentes. S'il s'agit d'un transfert la date de transfert n'est pas renseignée. A la fin de l'import du stock, deux enregistrements avec le même numéro de siren sont "créés".
Ex: Le cas décrit ci-dessus est rencontré pour le siren 413156795 chez les greffes numéro 401 et 2104 (fichiers 0401_S1_20170504_1_PM.csv et 2104_S1_20170504_1_PM.csv).
Quel est le bon enregistrement à prendre en compte ? A chacun de ces deux dossiers sont rattachés des établissements : nous avons donc des établissements rattachés à une même société, dans des greffes différentes, sous des numéros de dossier différent. Quelles sont les règles sous-jacentes à ce comportement ? Peut-on enregistrer des établissements, des représentants chez un greffe différent de celui où a été immatriculée la société ? Si oui, un nouveau dossier est-il créé chez le deuxième greffe (il se pourrait que ce soit le cas dans notre situation décrite ci-dessus) ? 

* A quoi correspond l'ID établissement ? Peut-on le rapprocher au numéro siret ?

* Qu'est-ce que le type d'inscription (principale ou secondaire) d'une personne morale ou physique ?

* Même couple (siren, numéro de gestion) chez deux greffes différents.
Ex : Siren 300571049, numéro gestion 2005B00051, greffe 8401 et 8701.
