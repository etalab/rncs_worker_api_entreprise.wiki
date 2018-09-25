## Questions et retours sur l'implémentation des flux 

### Personnes physiques et morales sans greffe principal 

Après l'intégration des flux depuis le stock jusqu'à la fin de l'année 2017 nous trouvons 
* 36 798 personnes morales sans greffe principal, 4 202 875 avec un greffe principal 
* 4 837 personnes physiques sans greffe principal, 805 526 avec un greffe principal 

Comment consolider de tels dossiers ?

### Plusieurs dossiers impactés par une même mise à jour

Lors de l'intégration des mises à jours quotidiennes, il arrive que plusieurs dossiers soient éligibles pour une même mise à jour. Voici les clés primaires utilisées pour identifier les dossiers à mettre à jour en fonction pour chaque type de fichier: 
* PM_EVT (code_greffe, numero_gestion) 
* PP_EVT (code_greffe, numero_gestion) 
