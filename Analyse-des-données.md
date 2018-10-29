# Intro

Dans la mesure où les requêtes peuvent être soumises à erreurs et peuvent renvoyer trop de sirens,
j'ai donné quelques SIRENs de tests à chaque fois pour les cas que je mets en évidence.

# Inscriptions principales

Analyses faites sur le greffe 7601 => 13 556 dossiers, dont 12 706 inscriptions principales.

## SIRENs ayant plusieures inscriptions principales

**Il y en a un peu, 4 sur le greffe 7601.**

``` SQL
select siren
from dossiers_entreprises
where code_greffe = '7601'
group by siren, type_inscription
having count(*) > 1 and type_inscription = 'P'
```

### exemples

``` SQL
select d.siren, d.type_inscription, d.code_greffe, d.numero_gestion, e.type_etablissement
from etablissements e
inner join dossiers_entreprises d on d.id = e.dossier_entreprise_id
where e.siren in(
'345128326',
'477829568',
'308054436',
'301275178'
)
order by d.siren;
```

\# | siren | type\_inscription | code\_greffe | numero\_gestion | type\_etablissement
--- | --- | --- | --- | --- | ---
1 | 301275178 | P | 7601 | 1988D00010 | SEP
2 | 301275178 | P | 7601 | 1979D00015 | SEP
3 | 308054436 | P | 7601 | 2004D00038 | SIE
4 | 308054436 | P | 7601 | 1980D00010 | SEP
5 | 345128326 | P | 7601 | 2008D80034 | SEP
6 | 345128326 | P | 7601 | 2000D80158 | SEP
7 | 477829568 | P | 7601 | 2016A00407 | PRI
8 | 477829568 | P | 7601 | 2012A00069 | PRI

## SIRENs n'ayant pas d'inscription principale

**Il y en a pas mal, 183 sur le greffe 7601**, n'ayant aucune inscription principale ailleurs.

``` SQL
select ds.siren
from dossiers_entreprises ds 
left join dossiers_entreprises dp on dp.siren = ds.siren and dp.type_inscription = 'P'
where ds.code_greffe = '7601'
and ds.type_inscription = 'S'
and dp.id is null
group by ds.siren;
```

### Exemples

``` SQL
select siren, code_greffe, numero_gestion, type_inscription
from dossiers_entreprises
where siren in (
'005580121',
'005710082',
'006611552',
'015780349',
'015780364',
'015780372',
'017070269',
'017070277',
'300494580',
'301251914'
)
order by siren
```

\# | siren | code\_greffe | numero\_gestion | type\_inscription
--- | --- | --- | --- | ---
1 | 005580121 | 7601 | 1979B00001 | S
2 | 005580121 | 5902 | 1979B00007 | S
3 | 005580121 | 7606 | 1979B00021 | S
4 | 005580121 | 7608 | 1979B00015 | S
5 | 005580121 | 2901 | 1955B00024 | S
6 | 005710082 | 7601 | 1961A00151 | S
7 | 006611552 | 7601 | 2000A80109 | S
8 | 015780349 | 7601 | 1957B80034 | S
9 | 015780364 | 7601 | 1957B80036 | S
10 | 015780372 | 7601 | 1957B80037 | S
11 | 017070269 | 7601 | 1970A80026 | S
12 | 017070277 | 7601 | 1970A80027 | S
13 | 300494580 | 7601 | 1978A00079 | S
14 | 301251914 | 7601 | 1981B00015 | S

# Etablissements sièges SIE (ou SEP)
## SIRENs ayant plusieurs sièges
**4 540 sur toute la base**, liste complète sur demande ;)

``` SQL
select e1.siren, count(*)
from etablissements e1
inner join etablissements e2 on e2.siren = e1.siren and e2.id != e1.id
where e1.type_etablissement = 'SIE'
and e2.type_etablissement in ('SIE', 'SEP')
group by e1.siren
having count(*) > 1
```

### Exemples

``` SQL
select siren, code_greffe, type_etablissement
from etablissements
where siren in (
'063501738',
'056807712'
)
order by siren, type_etablissement;
```

\# | siren | code\_greffe | type\_etablissement
--- | --- | --- | ---
1 | 056807712 | 1303 | PRI
2 | 056807712 | 9401 | PRI
3 | 056807712 | 5103 | SEP
4 | 056807712 | 1303 | SIE
5 | 056807712 | 9401 | SIE
6 | 063501738 | 6901 | PRI
7 | 063501738 | 3801 | PRI
8 | 063501738 | 6901 | SIE
9 | 063501738 | 3801 | SIE

## SIRENs n'ayant pas de siège

**Des milliers, mais ils ont l'air d'avoir des établissments principaux**, 
ça a l'air d'être normal.

``` SQL 
select e1.siren, e1.type_etablissement, e1.code_greffe
from etablissements e1
left join etablissements e2 on e2.siren = e1.siren and e2.id != e1.id and e2.type_etablissement in ('SIE', 'SEP')
where e1.type_etablissement not in ('SIE', 'SEP') -- aka SEC & PRI
and e2.id is null
and e1.code_greffe = '7601'
```

# Etablissements principaux PRI (ou SIE)
## SIRENs ayant plusieurs établissements principaux

**Environ 10 000 sur toute la base**, liste complète sur demande ;)
Parfois dans le même greffe.

``` SQL
select e1.siren, count(*)
from etablissements e1
inner join etablissements e2 on e2.siren = e1.siren and e2.id != e1.id
where e1.type_etablissement = 'PRI'
and e2.type_etablissement in ('PRI', 'SEP')
--and e1.code_greffe='7601'
group by e1.siren
having count(*) > 1
```

### Exemples

``` SQL
select siren, code_greffe, type_etablissement, numero_gestion
from etablissements
where siren in (
'054800958',
'045550290',
'300345808',
'477829568'
)
and type_etablissement in ('PRI', 'SIP')
order by siren, type_etablissement;
```

\# | siren | code\_greffe | type\_etablissement | numero\_gestion
--- | --- | --- | --- | ---
1 | 045550290 | 6201 | PRI | 2008B40633
2 | 045550290 | 5910 | PRI | 2002B01164
3 | 054800958 | 9401 | PRI | 1986B29117
4 | 054800958 | 9301 | PRI | 1987B13865
5 | 054800958 | 8305 | PRI | 1955B00135
6 | 054800958 | 1303 | PRI | 1954B00095
7 | 054800958 | 0603 | PRI | 1972B00005
8 | 054800958 | 7802 | PRI | 1974B01202
9 | 300345808 | 5103 | PRI | 2009B00830
10 | 300345808 | 9301 | PRI | 1995B01525
11 | 477829568 | 7601 | PRI | 2016A00407
12 | 477829568 | 7601 | PRI | 2012A00069

## SIRENs n'ayant pas d'établissements principal

**638 pour le greffe 7601 et peu d'entre eux semblent avoir des sièges**

``` SQL
select e1.siren, e1.type_etablissement, e1.code_greffe
from etablissements e1
left join etablissements e2 on e2.siren = e1.siren and e2.id != e1.id and e2.type_etablissement in ('PRI', 'SEP')
where e1.type_etablissement not in ('PRI', 'SEP') -- aka SEC & SIE
and e2.id is null
and e1.code_greffe = '7601'
```

### Exemples

``` SQL
select siren, code_greffe, type_etablissement, numero_gestion
from etablissements
where siren in (
'692741317',
'526314000',
'692033822',
'017070269',
'017070277',
'702750183',
'306292574',
'641006325',
'616870846'
)
order by siren;
```

\# | siren | code\_greffe | type\_etablissement | numero\_gestion
--- | --- | --- | --- | ---
1 | 017070269 | 7601 | SEC | 1970A80026
2 | 017070277 | 7601 | SEC | 1970A80027
3 | 306292574 | 7601 | SIE | 1976B00027
4 | 526314000 | 7601 | SEC | 1970A00066
5 | 616870846 | 7601 | SEC | 1972A00159
6 | 641006325 | 7601 | SEC | 1970A00086
7 | 692033822 | 7601 | SEC | 1964B00009
8 | 692033822 | 6201 | SEC | 1975B00042
9 | 692033822 | 4901 | SEC | 1975B00160
10 | 692033822 | 4601 | SEC | 1958B00019
11 | 692033822 | 1601 | SEC | 1975B00064
12 | 692741317 | 7601 | SEC | 1969A00131
13 | 702750183 | 7601 | SEC | 1970B00018

# SIRENs sans établissement principal ni siège

**186 sur le greffe 7601, et 50 000 sur la base**, liste complète sur demande ;)

``` SQL
select e1.siren, e1.type_etablissement, e1.code_greffe
from etablissements e1
left join etablissements e2 on e2.siren = e1.siren and e2.id != e1.id and e2.type_etablissement in ('PRI', 'SEP', 'SIE')
where e1.type_etablissement = 'SEC'
and e2.id is null
and e1.code_greffe = '7601'
```

## Exemples

``` SQL
select siren, code_greffe, type_etablissement, numero_gestion
from etablissements
where siren in (
'015780349',
'552750119',
'552750176',
'552750499',
'572750537',
'572750909',
'572750966',
'572751022',
'572751030',
'572751048'
)
order by siren;
```

\# | siren | code\_greffe | type\_etablissement | numero\_gestion
--- | --- | --- | --- | ---
1 | 015780349 | 7601 | SEC | 1957B80034
2 | 552750119 | 7601 | SEC | 1955B00011
3 | 552750176 | 7601 | SEC | 1955B00017
4 | 552750499 | 7601 | SEC | 1955B00049
5 | 572750537 | 7601 | SEC | 1957B00053
6 | 572750909 | 7601 | SEC | 1957B00090
7 | 572750966 | 7601 | SEC | 1957B00096
8 | 572751022 | 7601 | SEC | 1957B00102
9 | 572751030 | 7601 | SEC | 1957B00103
10 | 572751048 | 7601 | SEC | 1957B00104