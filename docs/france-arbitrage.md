**[Architecture (FR)](../README.md)** · **[Architecture (EN)](../README.en.md)**

# Une obligation qui commence trois fois

### La France et la réforme du livre IV du code de procédure civile (décret n° 2026-741)

Cette page a été établie le 2 janvier 2027, deux jours après l'entrée en vigueur
du décret. Elle sera révisée à mesure que le texte consolidé et la pratique des
premiers mois se préciseront.

Cette page présente la manière dont le registre représente une obligation issue
d'un décret, et ce qui arrive lorsqu'un même instrument entre en vigueur à trois
dates distinctes selon l'événement que l'on considère.

Le cycle de vie reste générique : la juridiction réside dans le registre, le
jugement dans le moteur.

---

## L'instrument

Le **décret n° 2026-741 du 6 août 2026 portant diverses mesures de clarification
et de modernisation de la procédure arbitrale** réécrit une partie substantielle
du livre IV du code de procédure civile, en arbitrage interne comme
international. C'est la première réforme d'ampleur du droit français de
l'arbitrage depuis le décret n° 2011-48 du 13 janvier 2011.

| Étape | Date |
|---|---|
| Signature du décret | 6 août 2026 |
| Publication au Journal officiel (JORF n° 183, texte n° 11) | 7 août 2026 |
| Circulaire de présentation | 7 août 2026 |
| Entrée en vigueur | 1er janvier 2027 |
| Réforme précédente du livre IV | décret n° 2011-48 du 13 janvier 2011 |
| Proposition de loi n° 3310, arbitrage des personnes publiques | déposée le 13 octobre 2026 |
| Adoption de la proposition de loi | non advenue |

La réforme procède en deux temps. Le décret épuise ce qui relève du pouvoir
réglementaire ; la partie législative — l'arbitrage auquel les personnes
publiques sont parties — fait l'objet d'une proposition de loi déposée à
l'Assemblée nationale le 13 octobre 2026, encore pendante.

Parmi les modifications : l'article 1448 permet désormais d'écarter l'effet
négatif du principe compétence-compétence par une clause *expresse et non
équivoque* ; l'article 1462-1, nouveau, autorise une procédure unique pour des
demandes relevant de plusieurs contrats ; l'article 1464 impose au tribunal
d'adapter la procédure à la complexité et aux enjeux du litige ; l'article 1496
prive le recours en annulation de son effet suspensif ; l'article 1504 substitue
les « intérêts économiques internationaux » aux « intérêts du commerce
international » ; et les articles 1478 à 1480-2 définissent la sentence et
consacrent sa forme numérique.

## L'obligation inscrite

**[`register/fr-cpc-1480-1.json`](../register/fr-cpc-1480-1.json)** —
article 1480-1, forme de la sentence et garanties attachées à la forme numérique.

| Colonne | Contenu |
|---|---|
| Débiteur (`bearer`) | le tribunal arbitral |
| Statut (`status`) | *in force* |
| Applicable à compter du (`applies_from`) | 1er janvier 2027 |
| Caractère du devoir (`duty_character`) | *standing* |
| Critères d'admissibilité (`gate_criteria`) | 4, dont 3 avec issue NO-GO |
| Contrôles (`controls`) | 6 |
| Types de preuve (`evidence_types`) | 5 |
| Activités d'assurance (`assurance_activities`) | 4 |

L'article 1480-1 admet que la sentence soit établie sur papier ou sous forme
numérique et, dans ce second cas, assortit cette faculté de garanties
d'intégrité et de conservation. L'article 1480-2 exige la signature de tous les
arbitres et, pour la sentence numérique, une signature électronique qualifiée ;
le refus de signer d'un arbitre minoritaire est mentionné et demeure sans effet
sur la validité.

Le devoir n'est pas acquitté par la création du fichier. Une sentence est
produite aux fins de reconnaissance ou d'exécution des années après avoir été
rendue ; l'intégrité doit alors pouvoir être établie par quelqu'un qui n'a pas
participé à sa confection. Le devoir court donc aussi longtemps que la sentence
peut être invoquée — ce que le registre enregistre comme `duty_character:
standing`.

## Trois entrées en vigueur pour un seul instrument

L'article 22 du décret ne donne pas au texte une entrée en vigueur, mais trois,
rattachées à trois événements différents.

| Dispositions | Condition d'application du texte nouveau |
|---|---|
| Articles 1448, 1504, 1506 (1°) | convention d'arbitrage **conclue** après le 1er janvier 2027 |
| Articles 1452 à 1454, 1456 à 1457, 1462-1, 1468-1, 1506 (3°) | tribunal arbitral **constitué** après cette date |
| Articles 1478 à 1480-2, 1483, 1484, 1487, 1487-1, 1488, 1493, 1495, 1495-1, 1496 à 1498, 1500, 1506 (4°), 1515 à 1527-5 | sentence **rendue** après cette date |

Une même instance peut donc relever du texte ancien pour certaines dispositions
et du texte nouveau pour d'autres : une convention conclue en 2026, un tribunal
constitué en 2027, une sentence rendue en 2028 traversent les trois régimes à la
fois.

Le champ `applies_from` contient une date. Le champ `status` contient une
valeur. Ni l'un ni l'autre ne peut exprimer un instrument qui s'applique à une
même affaire dans plusieurs états, selon plusieurs faits générateurs. L'entrée
n'enregistre donc que le troisième de ces déclencheurs, celui qui commande la
disposition inscrite, et la difficulté est consignée comme limitation plutôt que
dissimulée dans le champ.

L'énumération des statuts avait été construite à partir d'instruments dont
l'entrée en vigueur est un événement unique et daté. Un décret de procédure peut
en comporter plusieurs, et leur ordre dépend du comportement des parties et du
tribunal, non du débiteur de l'obligation.

## Un champ qui porte autre chose que son nom

L'exposition latente de cette entrée se mesure en années : combien de temps la
sentence doit-elle demeurer vérifiable. Le registre ne dispose que d'un seul
champ de durée, `confidentiality_horizon_years`.

Or l'horizon en cause n'est pas un horizon de confidentialité. La sentence n'a
pas à rester secrète ; elle a à rester **vérifiable**. La durée se déduit de
l'étendue du délai d'exécution, non d'un calendrier de conservation. Le champ a
été employé faute d'un autre, et ce choix est consigné dans `basis` : le nom du
champ décide de ce que le registre peut se représenter, et il ne connaît que la
confidentialité.

## L'assurance : la constatation la plus dure de cette entrée

Les quatre activités d'assurance recensées supposent toutes qu'une sentence
numérique soit vérifiée, à une date sensiblement postérieure à son prononcé, par
quelqu'un qui ne l'a ni rendue ni conservée.

Aucun organe n'en est chargé. Le tribunal arbitral est dessaisi. Le dossier de
l'institution est clos. Le certificat de signature aura expiré, et l'algorithme
qui le porte aura été retiré avant la fin du délai pendant lequel la sentence
peut être exécutée. Le décret impose l'intégrité et la conservation ; il
n'impose à personne de renouveler quoi que ce soit, ni ne désigne qui s'en
assurerait.

L'obligation est donc UNASSURED par construction, comme l'article 16 de la
Convention-cadre du Conseil de l'Europe, mais pour une raison inverse. L'article
16 est un mécanisme sans force : l'architecture de surveillance est écrite et
l'instrument ne lie personne. L'article 1480-1 est une force sans mécanisme :
l'obligation s'applique depuis le 1er janvier 2027, le débiteur est identifié, et
la vérification qu'elle appelle n'incombe à aucun organe constitué.

## La France, évaluée

La France est l'un des sièges arbitraux les plus employés au monde et le siège
de la Cour internationale d'arbitrage de la Chambre de commerce internationale.
Le décret se présente comme une mesure de clarification et de modernisation, et
non comme un changement de doctrine : il resserre des règles existantes, en
codifie d'autres que la pratique institutionnelle appliquait déjà, et laisse
intacte l'économie générale du livre IV.

Le devoir de révélation n'est pas touché. Les articles 1456 et 1457 ne sont
modifiés que pour substituer « le centre d'arbitrage ou une autre personne
chargée par les parties d'organiser l'arbitrage » à la formule antérieure. Une
entrée portant sur l'obligation de révélation porterait sur un texte inchangé.

Le corpus contenait déjà une constatation française, inscrite ailleurs : sous
l'article 70 du règlement (UE) 2024/1689, l'obligation s'applique, le débiteur
est identifié, et en France personne n'a été désigné pour l'exécuter. Deux
instruments, deux matières, une même forme de défaut — l'obligation existe et
l'organe qui devrait en répondre n'est pas là.

## Ce que le parchemin n'exige de personne

Les *Olim*, premiers registres du Parlement de Paris, s'ouvrent en 1254 et
sont conservés aux Archives nationales sous les cotes X¹A 1 à 4. Ce qui y fut
inscrit se lit encore. Le parchemin n'a pas été retenu pour sa durabilité ni
préféré à autre chose : il n'y avait rien d'autre.

À compter du 1er janvier 2027, la sentence peut être établie sous forme
numérique et revêtue d'une signature électronique qualifiée. Elle devra
pouvoir être produite, et son intégrité établie, aussi longtemps qu'elle peut
être exécutée.

La différence n'est pas de durée, elle est d'exigence. Le parchemin peut
brûler — ceux-ci ont échappé à l'incendie de 1618 — mais il ne se périme pas
faute d'entretien. La sentence numérique demande qu'à intervalles quelqu'un
renouvelle ce qui la prouve, et le décret, qui impose l'intégrité et la
conservation, ne désigne personne.

## Sources

Aucun texte législatif ou réglementaire n'est reproduit dans ce dépôt. Les
entrées paraphrasent et renvoient à la source.

Le libellé des articles cités provient du décret tel que publié au Journal
officiel et de la circulaire de présentation, et non du texte consolidé.

- Décret n° 2026-741 du 6 août 2026 portant diverses mesures de clarification et
  de modernisation de la procédure arbitrale, JORF n° 183 du 7 août 2026,
  texte n° 11
- Circulaire de présentation du décret n° 2026-741, 7 août 2026
- Code de procédure civile, livre IV, texte consolidé sur Légifrance
- Décret n° 2011-48 du 13 janvier 2011 portant réforme de l'arbitrage
- Proposition de loi n° 3310, Assemblée nationale, 13 octobre 2026
- Règlement (UE) 2024/1689, article 70
- Convention-cadre du Conseil de l'Europe sur l'intelligence artificielle et les
  droits de l'homme, la démocratie et l'État de droit, STCE n° 225, article 16
  - Archives nationales, série X¹A 1 à 4, registres dits *Olim* (1254-1319),
  Parlement de Paris
