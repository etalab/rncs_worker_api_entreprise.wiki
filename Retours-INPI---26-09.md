## Questions et retours sur l'implémentation des flux 

### Personnes physiques et morales sans greffe principal 

Après l'intégration des flux depuis le stock jusqu'à la fin de l'année 2017 nous trouvons 
* des personnes morales sans greffe principal avec plusieurs greffes secondaires 
* des personnes morales sans greffe secondaire avec plusieurs greffes principaux 
* des personnes physiques sans greffe principal avec plusieurs greffes secondaires 
* des personnes physiques sans greffe secondaire avec plusieurs greffes principaux 

Comment consolider de tels dossiers ?

### Dossiers personnes morales et personnes physiques non trouvés à l'application des flux quotidiens 

Lors de l'intégration des flux quotidiens de mise à jour des dossiers personnes morales et personnes physiques certaines lignes font référence à des dossiers inexistants.

Exemples non exhaustifs disponibles dans le fichier en pièce jointe : voir les parties "PM/PP manquantes dans le stock". Les dossiers qui y sont listés sont introuvables dans le stock et dans les fichiers de mise à jour précédent.

#### Mise à jour de la qualité d'un représentant 

D'après la documentation : _Chaque représentant d’un même siren aura un ID différent. En règle générale, un même représentant ayant 2 qualités différentes aura le même ID (autant de lignes que de qualités actives associées au même ID)._ 

La qualité d'un représentant est donc utilisée pour identifier le représentant à mettre à jour. Comment est mise à jour la qualité d'un représentant ? Si la valeur est mise à jour comme les autres il n'est plus possible d'identifier le bon représentant à mettre à jour.

D'après la documentation : _... si un identifiant de
représentant du flux (rep_nouveau_modifie_EVT.csv) ne trouve pas son équivalent dans le stock, il faudra le créer (nouveau représentant)_ 

Dès que la donnée à mettre à jour est introuvable, on devrait donc la créer par précaution... Dans le cas décrit plus haut, comment différencier une mise à jour d'une création ?
