## Questions et retours sur l'implémentation des flux 

### Personnes physiques et morales sans greffe principal 

Après l'intégration des flux depuis le stock jusqu'à la fin de l'année 2017 nous trouvons 
* 36 798 personnes morales sans greffe principal, 4 202 875 avec un greffe principal 
* 4 837 personnes physiques sans greffe principal, 805 526 avec un greffe principal 

Comment consolider de tels dossiers ?

### Plusieurs dossiers impactés par une même mise à jour

Lors de l'intégration des mises à jours quotidiennes, il arrive que plusieurs dossiers soient éligibles pour une même mise à jour. Voici les clés primaires utilisées pour identifier les dossiers à mettre à jour pour chaque type de fichier: 
* PM_EVT (code_greffe, numero_gestion) 
* PP_EVT (code_greffe, numero_gestion) 
* rep_nouveau_modifie_EVT (code_greffe, numero_gestion, id_representant, qualite) 
* rep_partant_EVT (code_greffe, numero_gestion, id_representant, qualite) 
* ets_nouveau_modifie_EVT (code_greffe, numero_gestion, id_etablissement) 
* ets_supprime_EVT (code_greffe, numero_gestion, id_etablissement)

Est-ce là les bons champs à utiliser comme clés pour identifier les dossiers à mettre à jour ?

#### Mise à jour de la qualité d'un représentant 

D'après la documentation : _Chaque représentant d’un même siren aura un ID différent. En règle générale, un même représentant ayant 2 qualités différentes aura le même ID (autant de lignes que de qualités actives associées au même ID)._ 

La qualité d'un représentant est donc utilisée pour identifier le représentant à mettre à jour. Comment est mise à jour la qualité d'un représentant ? Si la valeur est mise à jour comme les autres il n'est plus possible d'identifier le bon représentant à mettre à jour.

D'après la documentation : _... si un identifiant de
représentant du flux (rep_nouveau_modifie_EVT.csv) ne trouve pas son équivalent dans le stock, il faudra le créer (nouveau représentant)_ 

Dès que la donnée à mettre à jour est introuvable, on devrait donc la créer par précaution... Dans le cas décrit plus haut, comment différencier une mise à jour d'une création ?

La question ne se poserait pas si tout les établissements créés étaient fournis dans les fichiers "*_5_rep.csv" **sachant que ce processus est déjà en place**. Même remarque pour les établissements.

