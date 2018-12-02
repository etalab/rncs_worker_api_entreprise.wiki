Voilà les différences notables trouvées jusqu'à présent : 

# Général
On va supposer que certains champs manquant sont dans "Actes" que nous n'avons pas encore intégré, et c'est pour ça qu'on ne trouve aucune trace de certaines chose.

Exemple : transfert de greffe par exemple on a pas le greffe d'origine, ou parfois des adresses incomplètes ?!

# Entreprises avec 2 dossiers principaux (+15 000 cas)

Un seul exemple (pour le moment) 538552407 où on a obtenu un Kbis. Le `numero_gestion` indiqué est le plus récent (2017B16755 > 2011XXXXX). Ça ne semble pas basé sur la date d'immatriculation qui est nulle sur le nouveau dossier.

Ça a l'air périlleux comme tentative surtout "juste pour 15 000" dossiers. Analyse possible de la solution pour chacun des 15 000 cas pour garantir que c'est fiable et fonctionnel.

# sections possibles à ajouter facilement
Facile mais champs manquants : 

- radiation : Motif (manquant), date et observations correspondantes (par regex sur 'radiation')

Le contenu serait la liste des observations basé sur une regex simple :

- société résultant d'une fusion ou d'une scission (regex: fusion et/ou scission?!)
- DISSOLUTION OU DECISION PRONONCANT LA NULLITE (regex: dissolution)

# Capital

Sous le capital il semble y avoir la liste des observations contenant la regex 'capital' ajoute-t-on cette information ?

# Siren ayant des écarts significatifs
## 347859977
Il manque les sections : 
- RADIATION : Motif, date et observation correspondante
    - Motif manquant (Acte?), date OK, obsevration OK (par regex "simple")
- DISSOLUTION OU DECISION PRONONCANT LA NULLITE 
    - C'est juste l'observation liée par regex "simple" (dissolution)

## 390577948
Adresse siège incomplète, le Kbis contient une adresse au pays bas que nous n'avons pas en base (Actes?)

## 487585234/490817384
dossiers non trouvé en base

## 542014428 :
section manquante :

IMMATRICULATIONS HORS RESSORT : on dirait la liste des greffe où il y a une inscription

on en a 12 en base il y en a 15 dans le fichier ;)

Cf. à la fin de la page, ne mettons pas ces informations pour le moment

## 572104891 (BDF)
Durée PM : "Durée illimitée" (chez nous "<durée manquante> ans à partir du 1957-07-08") ça semble normal... 

mais c'est clairement un cas particulier... on fait quoi ?

on fait quoi ? un if "catégorie juridique", "siren" ?

Et l'ordre des représentants c'est : Gouverneur, Premier sous-gouverneur, second-sous gouverner, conseiller général & reste

## 632012100:
section manquante : 

SOCIETE RESULTANT D'UNE FUSION OU D'UNE SCISSION

C'est juste la liste des observations liées par regex "simple" (fusion (et scission?))

## 662042449 (BNP)
Durée PM = duree_pm + date_immat - 4 jours ?! 

Est-ce lié à la date d'immatriculation d'une autre inscription ?

Trouvé 2 inscriptions avec date début activité **avant** la date d'immatriculation.
Et 2 inscriptions secondaires avec une date d'immatriculation **avant** ce qui est marqué sur le Kbis... (**5 ans** et l'autre 6 mois)

Du coup d'où sort cette "Durée" ? Calcul incompréhensible

## 712029990
Aucun établissement principal dans l'inscription principale

On renvoie une erreur 500, car cette entreprise est radiée, donc ça ne devrait pas gêner la création du PDF ou l'API. 

Et dans la section "établissement principal" il y a uniquement `dossier_entreprise.date_cessation_activité`

# Sections à ignorer
les sections suivantes on ne devrait pas chercher à les mettre à court terme : 

- IMMATRICULATIONS HORS RESSORT
- RENSEIGNEMENTS RELATIFS AUX AUTRES ETABLISSEMENTS DANS LE RESSORT

Certaines sections comme "IMMATRICULATIONS HORS RESSORT" ne sont pas présentes pour toutes les entreprises pourquoi ? quelle règle.

Elles ne semblent pas présenter un intérêt quelconque. Et alourdiraient énormément le PDF pour très peu de plus-value.