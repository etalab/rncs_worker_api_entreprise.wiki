# Fiche d'identité au RNCS - Etude du périmètre éligible 

Ce document est une étude de la donnée importée en base à partir des fichiers de mise à jour transmis par les Greffes. Il a pour but de détailler l'algorithme de constitution de la fiche d'identité des entreprises enregistrées au RNCS, et les limites rencontrées suite aux défauts de qualité de la donnée.

## Identification de l'immatriculation principale

Premièrement, il faut identifier le greffe de l'immatriculation principale de l'entreprise. Cela peut être compliqué lorsque la donnée n'est pas mise à jour chez le greffe de départ après un transfert de siège sociale dans un greffe différent par exemple.

#### Numéros siren avec une unique immatriculation principale 

On compte environ 97,7% de numéros siren avec une seule immatriculation principale

```sql 
select siren, count(numero_gestion) 
from dossiers_entreprises 
group by siren, type_inscription 
having count(numero_gestion) = 1 and type_inscription = 'P';
``` 

#### Numéros siren avec plus d'une immatriculation principale

On compte environ 1.5% de numéros siren avec de multiples immatriculations principales

```sql 
select siren, count(numero_gestion) 
from dossiers_entreprises 
group by siren, type_inscription 
having count(numero_gestion) > 1 and type_inscription = 'P';
```

#### Numéros siren avec immatriculations secondaires uniquement

On compte environ 0,8% de numéros siren avec immatriculations secondaires uniquement.

```sql 
select ds.siren, dp.siren 
from (select * from dossiers_entreprises where type_inscription = 'S') ds 
left join (select * from dossiers_entreprises where type_inscription = 'P') dp 
on ds.siren = dp.siren 
where dp.siren is null;
```
