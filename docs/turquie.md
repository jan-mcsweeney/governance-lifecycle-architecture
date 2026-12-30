**[Architecture (FR)](../README.md)** · **[Architecture (EN)](../README.en.md)**

# Une obligation qui ne lie personne

### La Türkiye et la Convention-cadre du Conseil de l'Europe sur l'IA (STCE n° 225)

Cette page présente la manière dont le registre représente une obligation issue
d'un traité, et ce qui arrive lorsque l'instrument existe, que son architecture
de surveillance est écrite, et qu'il ne lie personne.

Le cycle de vie reste générique : la juridiction réside dans le registre, le
jugement dans le moteur.

---

## L'instrument

La **Convention-cadre du Conseil de l'Europe sur l'intelligence artificielle et
les droits de l'homme, la démocratie et l'État de droit** (STCE n° 225) est le
premier traité international juridiquement contraignant en matière
d'intelligence artificielle.

| Étape | Date |
|---|---|
| Adoption par le Comité des Ministres | mai 2024 |
| Ouverture à la signature, à Vilnius | 5 septembre 2024 |
| Signatures recueillies | vingt et une, en septembre 2026 |
| Première Partie : ratification de l'Union européenne | mai 2026 |
| Entrée en vigueur | non advenue |

L'article 30, paragraphe 3, subordonne l'entrée en vigueur à cinq
ratifications, acceptations ou approbations, dont trois au moins émanant
d'États membres du Conseil de l'Europe. Deux ans et demi après son ouverture,
la Convention compte une seule Partie.

## L'obligation inscrite

**[`register/coe-ai-convention-16.json`](../register/coe-ai-convention-16.json)** —
article 16, cadre de gestion des risques et des incidences.

| Colonne | Contenu |
|---|---|
| Partie (`bearer`) | Partie à la Convention |
| Statut (`status`) | *adopted, not in force* |
| Applicable à compter du (`applies_from`) | — |
| Critères d'admissibilité (`gate_criteria`) | 5, dont 4 avec issue NO-GO |
| Contrôles (`controls`) | 7 |
| Types de preuve (`evidence_types`) | 6 |
| Activités d'assurance (`assurance_activities`) | 4 |

L'article 16 impose à chaque Partie — le débiteur de l'obligation, `bearer` au
registre — d'adopter ou de maintenir des mesures
d'identification, d'évaluation, de prévention et d'atténuation des risques que
les activités du cycle de vie des systèmes d'IA font peser sur les droits de
l'homme, la démocratie et l'État de droit. Ces mesures doivent être graduées et
différenciées, s'appliquer tout au long du cycle de vie, comporter un suivi,
une documentation et, le cas échéant, des essais préalables à la mise à
disposition. La Partie doit en outre apprécier s'il y a lieu d'instaurer un
moratoire, une interdiction ou d'autres mesures à l'égard des usages qu'elle
juge incompatibles avec ces mêmes valeurs.

C'est, formulée comme obligation conventionnelle pesant sur les États, ce que
cette architecture propose comme instrument exécutable.

## Le statut que le registre ne possédait pas

L'énumération des statuts comportait : *in force*, *transitional*, *pending*,
*proposed*, *advisory*, *superseded*. Aucune de ces valeurs ne décrit la
Convention.

*Proposed* est inexact : le texte est adopté. *Pending* l'est également : la
Convention n'attend pas son adoption, elle attend des ratifications émanant
d'États autres que celui qui serait lié.

L'énumération avait été construite à partir du droit de l'Union, où l'adoption
et l'entrée en vigueur sont séparées de quelques jours et s'enchaînent
automatiquement. En droit conventionnel, ce sont deux événements distincts et
l'écart peut être définitif. Le registre a donc reçu une septième valeur,
**`adopted, not in force`** : le texte existe et n'oblige personne.

## Trois champs qui restent vides

| Champ | Pourquoi |
|---|---|
| `applies_from` | La date se situe trois mois après une cinquième ratification qui n'a pas eu lieu. |
| `contingent_on.expected_by` | Aucun État ne s'est engagé à ratifier à une échéance quelconque. |
| Première activité d'assurance | Elle désigne la Conférence des Parties, organe qui n'est pas constitué. |

Le schéma suppose partout que le comportement du débiteur détermine le moment
où l'obligation produit ses effets. Sous un traité multilatéral, il ne le
détermine pas.

## L'assurance : la constatation la plus dure de cette entrée

Les quatre activités d'assurance recensées sont, sans exception, **soit non
constituées, soit non obligatoires**.

La Conférence des Parties relève du mécanisme de suivi propre à la Convention
et attend la même condition que l'obligation elle-même. L'institution
supérieure de contrôle, l'institution nationale des droits de l'homme et les
parties prenantes consultées pourraient chacune examiner le dispositif ; aucune
n'y est tenue.

L'obligation est donc UNASSURED de manière structurelle et non par omission. Il
ne s'agit pas d'une entrée qui aurait oublié de nommer une activité
d'assurance : il s'agit d'une obligation qui n'en a aucune à sa disposition.

Le contraste avec l'article 70 du règlement (UE) 2024/1689, déjà inscrit au
registre, est l'intérêt même de détenir les deux. L'article 70 est une force
sans mécanisme : l'obligation s'applique, le débiteur est identifié, et en
France personne n'a été désigné pour l'exécuter. L'article 16 est un mécanisme
sans force : l'instrument est adopté, vingt et un États l'ont signé,
l'architecture de surveillance est écrite, et il ne lie personne.

## La Türkiye, évaluée

La Türkiye est membre du Conseil de l'Europe et **n'a pas signé la Convention**.

Elle ne dispose d'aucune législation propre à l'intelligence artificielle. À la
mi-2026, quatre propositions de loi relatives à l'IA demeuraient en commission,
et la commission d'enquête de la Grande Assemblée nationale a remis en février
2026 un rapport recommandant une loi-cadre. Une proposition déposée le 9
janvier 2026 tend à modifier la loi n° 6698 sur la protection des données
personnelles afin de traiter la diffusion de contenus générés par IA sans
consentement et d'engager la responsabilité des plateformes.

L'IA y est donc régie par le droit général : la loi n° 6698, dont l'article
11, alinéa 1, lettre g) permet à la personne concernée de s'opposer à un
résultat défavorable produit par une analyse exclusivement automatisée. Cette
loi ne contient aucune occurrence de *yapay zekâ* et aucune disposition propre
à l'intelligence artificielle.

Une réserve de méthode s'impose ici. Le texte authentique de la loi n° 6698 est
en langue turque, que l'auteur ne lit pas ; ce qui précède s'appuie sur la
traduction anglaise publiée par l'autorité turque de protection des données et
sur des sources secondaires. Un lecteur turcophone qui contesterait cette
restitution rendrait à cette page le service le plus utile qu'elle puisse
recevoir.

## Ce que l'argile retient et que le nuage perd

L'accord de Qadesh, conclu vers 1259 avant notre ère entre l'empire hittite,
établi en Anatolie, et l'Égypte, est le plus ancien traité international dont
le texte subsiste **du côté des deux parties** : la version hittite en
akkadien, retrouvée à Hattusa, et la version égyptienne en hiéroglyphes, gravée
à Karnak. Les deux ne concordent pas entièrement.

Trente-trois siècles plus tard, une divergence documentée entre deux textes
authentiques d'un même instrument demeure lisible.

Les types de preuve de ce registre portent des durées de conservation. En voici
une, démontrée au-delà de toute échéance qu'un calendrier de conservation
saurait fixer — sur un support que son époque n'a pas choisi pour sa
durabilité, mais parce qu'elle n'avait rien d'autre.

Et cela se tient sur le territoire dont traite cette page : un État qui n'a pas
signé le premier traité sur l'intelligence artificielle, là où fut conclu le
premier traité dont le dossier a survécu à toutes les parties.

## Sources

Aucun texte législatif ou normatif n'est reproduit dans ce dépôt. Les entrées
paraphrasent et renvoient à la source.

- Convention-cadre du Conseil de l'Europe sur l'intelligence artificielle et
  les droits de l'homme, la démocratie et l'État de droit, STCE n° 225, Vilnius,
  5 septembre 2024
- Règlement (UE) 2024/1689, article 70
- Loi n° 6698 sur la protection des données personnelles (Türkiye), traduction
  anglaise publiée par l'autorité de protection des données ; texte authentique
  au *Resmî Gazete*
- Proposition de loi modifiant la loi n° 6698, Grande Assemblée nationale de
  Türkiye, 9 janvier 2026
