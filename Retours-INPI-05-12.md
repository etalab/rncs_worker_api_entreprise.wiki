## Cohérence de données
- Stock du greffe : 9761
- Sirens : 814846226 et 414552406
- Numéro de gestion : 2015A00865

Ces deux entreprises semblent être la même. Qu'est-ce que ça signifie ?
Chez l'INSEE 814846226 redirige automatiquement (code 301) vers 414552406 sans aucune information relatives à 814846226. 814846226 n'existe dans aucun fichier de stock de l'INSEE, il nous manque des infos.

## Entreprises avec 2 dossiers principaux (+15 000 cas)
Exemple : 538552407

Le numéro de gestion indiqué sur le Kbis est le "plus récent" (2017B16755 > 2011XXXXX). Ça ne semble pas basé sur la date d'immatriculation qui est nulle sur le nouveau dossier.

**Est-ce une règle pour trouver l'établissement principal quand il y en a plusieurs ?**

## Adresse du siège incomplète
Exemple : 390577948

L'adresse du siège est incomplète, le Kbis contient une adresse au pays bas que nous n'avons pas en base.

- Kbis: `8 Quai DES DOCKS 06300 Nice 1-5 SCHELDEWEG 3144 ES-MAASSLUIS (NEDERLAND)`
- RCS : `8 Quai DES DOCKS 06300 Nice`

## Dossiers absents 
Exemples : 487585234 - 490817384

## Date d'immatriculation et durée PM
Exemple : 662042449 (BNP)

La Durée PM indiquée sur le Kbis (23/09/1966) n'est pas "calculable". La règle devrait être : 
- `Durée PM + Date Immatriculation (ou date première immatriculation)` (23/09/1966 + 126 ans)

mais ici c'est : 
- `Durée PM + Date Immatriculation - 4 jours`

Est-ce lié à la date d'immatriculation d'une autre inscription ?

=> *Non*, il n'y a aucun dossier immatriculé le 17/09/1966.

Cependant il y a 2 inscriptions secondaires avec date d'immatriculation **avant** la date d'immatriculation officielle du Kbis.

- 1968B00063 : 1966-03-09
- 1967B00028 : 1961-03-11 **5 ans avant!**