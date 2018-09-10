## Analyse du stock des tribunaux de commerce après import

* Au sein d'un même fichier de stock, un même numéro siren peut avoir deux numéros de gestion différents enregistrés avec le label "Création". A la date du stock, deux dossiers sont donc conservés pour un même numéro de siren, au sein d'un même greffe. S'agit-il d'une mise à jour avec un mauvais label ? Quel enregistrement choisir de ce cas là ? 
Ex: code_greffe 3902, siren 377585823, fichier 3902_S1_20170504_1_PM.csv

Quels sont les cas où le triplet (code greffe, siren, numéro de gestion) n'est plus un identifiant valide des dossiers au sein d'un même fichier de stock ? 

* Un même numéro de siren pour deux enregistrements avec le label "Création" dans deux greffes différentes. S'il s'agit d'un transfert la date de transfert n'est pas renseignée.

* A quoi correspond l'ID établissement ? Peut-on le rapprocher au numéro siret ?



