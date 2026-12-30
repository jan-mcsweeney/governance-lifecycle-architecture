**[English version](README.en.md)**

# Cadre des obligations vérifiables

Cycle de vie de la gouvernance, moteur d'évaluation des constats et registre des obligations.

**Modèle 1** — une architecture de référence reliant la gouvernance aux
opérations.

---

Un registre d'inspections d'actifs. Chaque enregistrement porte la date
d'inspection exacte. Rien ne manque, rien ne se contredit, et un auditeur
demandant *les enregistrements sont-ils complets* repartirait satisfait.

Les métadonnées révèlent qu'ils ont tous été créés en un seul lot, dix-huit mois
après les inspections, par un auteur unique.

Y a-t-il un problème ? Et si oui, lequel des éléments que l'on mesure
habituellement a réellement failli ? Ni l'exhaustivité — les enregistrements sont
complets. Ni la chronologie — les dates sont exactes et la séquence est claire.
C'est là toute la difficulté : ce constat échoue sur un axe dont la plupart des
outils d'évaluation ne disposent pas, et il est *d'autant plus mal noté* que sa
chronologie est claire.

Ce dépôt propose une réponse. Un cycle de vie de la gouvernance doté d'un point
de contrôle explicite préalable à l'exécution, un moteur qui évalue les
observations selon cinq dimensions indépendantes et en dérive un niveau de
priorité, et un registre qui décompose les obligations juridiques en étapes du
cycle de vie appelées à les porter. Des exemples traités et des vérificateurs de
conformité sont inclus, afin que le mécanisme puisse être exécuté et non
seulement lu.

## Par où commencer

Trois entrées possibles, selon ce que vous cherchez.

**Pour le voir fonctionner — environ une minute.** Lisez
[`examples/B-records-created-after-the-fact.input.json`](examples/B-records-created-after-the-fact.input.json)
et le résultat attendu. C'est le cas exposé ci-dessus. Exécutez ensuite
`python3 scripts/check_examples.py`, qui redérive chaque niveau à partir des
règles publiées.

**Pour le voir refuser de conclure.** Lisez
[`examples/D-authorised-absence.expected.json`](examples/D-authorised-absence.expected.json).
Des enregistrements manquent ; un calendrier de conservation en autorise la
destruction ; le moteur renvoie le niveau 0, aucun constat. Un instrument
incapable de ne *rien* renvoyer n'est pas un instrument de diagnostic, et c'est
le cas qui prouve qu'il en est capable.

**Pour voir la couche juridique.** Lisez
[`register/eu-ai-act-50-2.json`](register/eu-ai-act-50-2.json). Une disposition
du règlement européen sur l'IA, décomposée en ce qui doit être établi avant
qu'une action ne se poursuive, ce qui acquitte l'obligation, ce qui en rapporte
la preuve, et qui le confirme. Notez son historique : l'entrée a été rédigée
alors que le règlement modificatif n'était encore qu'un accord politique, et a dû
être corrigée lorsqu'il est devenu loi.

## Ce qui me serait le plus utile de votre part

Non pas une *pull request*. Une seule chose, et elle prend une dizaine de
minutes :

**Évaluez vous-même l'un des cinq exemples au regard du tableau des critères
dans [`docs/example-suite.md`](docs/example-suite.md), et indiquez où votre
jugement aurait différé.** Les critères d'évaluation (*rubric anchors*) sont la
partie la plus souple de ce cadre : ce sont des appréciations rédigées sous forme
de tableau, et la cohérence entre évaluateurs indépendants ne peut être testée
par une seule personne. Un désaccord motivé vaut mieux qu'un accord.

Ouvrez une *issue* sur ce dépôt, ou écrivez à l'adresse figurant sur le profil.

---

## Les trois couches

| Couche | Ce qu'elle contient | Document |
|---|---|---|
| **Cycle de vie** | Treize étapes, un filtre d'admissibilité, une correspondance avec les normes | [`docs/lifecycle.md`](docs/lifecycle.md) |
| **Registre des obligations** | Obligations juridiques, décomposées en étapes qui les portent | [`docs/obligation-register.md`](docs/obligation-register.md) |
| **Moteur d'évaluation** | Observations en entrée, niveau et action suivante en sortie | [`docs/example-suite.md`](docs/example-suite.md) |

Le cycle de vie est générique et le demeure. La juridiction réside dans le
registre ; le jugement réside dans le moteur. Chacun peut évoluer sans perturber
les autres.

```
schema/      Contrats d'entrée, de sortie et d'obligation (JSON Schema)
examples/    Cinq scénarios traités, entrée et sortie attendue
register/    Entrées d'obligation
scripts/     Vérificateurs de conformité pour les deux
docs/        Les trois couches expliquées
```

## Le moteur d'évaluation

Une observation entre sous forme d'entrée structurée — le constat, la preuve et
la méthode par laquelle il a été établi, la chronologie, et ce que l'évaluation
alimente. Elle ressort évaluée sur cinq dimensions, assortie d'un niveau de
priorité dérivé et d'une action suivante.

| Dimension | Question à laquelle elle répond |
|---|---|
| Force probante | Quelle immédiateté, et quelle corroboration ? |
| Clarté chronologique | La séquence est-elle établie ? |
| Pertinence au regard de la gouvernance | Touche-t-elle à la transparence, à l'assurance, à la responsabilité ? |
| Incidence opérationnelle | Quel effet sur l'auditabilité et sur la posture d'assurance ? |
| Capacité d'action | Existe-t-il un responsable, un levier et une instance ? |

Les niveaux sont **dérivés** des notes, et non attribués. La pertinence au regard
de la gouvernance est l'axe principal, et ce qui détermine le niveau en dessous
d'elle dépend de l'endroit où se situe cette pertinence :

- **Pertinence faible** — niveau 3, quelle que soit la force de la preuve.
- **Pertinence modérée** — le seuil probatoire décide. Une preuve ténue ou une
  chronologie ténue maintient le constat au niveau 3 ; au-delà du seuil, il passe
  au niveau 2.
- **Pertinence élevée** — la capacité d'action décide. Niveau 1 avec un levier,
  niveau 2 sans. Le seuil probatoire ne s'applique pas.

| Niveau | Ce qu'il signifie | Quand il est atteint |
|---|---|---|
| **Niveau 0 — aucun constat** | Expliqué | Un instrument d'autorisation rend compte de l'observation. Testé en premier, de sorte qu'une observation dûment justifiée ne peut jamais être relevée par des notes élevées |
| **Niveau 1 — prioritaire** | Agir maintenant | Pertinence **élevée** et capacité d'action **modérée ou supérieure** |
| **Niveau 2 — contextuel / à l'appui** | Consigner comme contexte | Pertinence **élevée** sans levier à actionner ; ou pertinence **modérée** au-delà du seuil probatoire |
| **Niveau 3 — à surveiller** | Conserver et réexaminer sur déclencheur | Pertinence **faible**, quelle que soit la force de la preuve ; ou pertinence **modérée** avec une preuve ou une chronologie trop ténue pour agir |

Les notes composées (`Faible–Modérée`, `Modérée–Élevée`) se résolvent **vers le
bas**, à leur ancrage inférieur, pour la dérivation du niveau : une note à cheval
ne promeut jamais un constat à elle seule.

### Le choix de conception qui compte

La capacité d'action est évaluée **indépendamment**, et une preuve solide à elle
seule n'atteint jamais le niveau 1. Un constat sur lequel on ne peut pas agir
n'est pas une priorité, si bien documenté soit-il. C'est délibéré : c'est ce qui
empêche un moteur de triage de faire primer le grief sur le remède. Cela permet
aussi au moteur de rendre un constat que la plupart des outils ne savent pas
exprimer — *entièrement documenté, totalement inerte* (exemple C).

**Là où le seuil probatoire se lève.** Une preuve ténue ne maintient un constat
au niveau 3 que tant que la pertinence demeure inférieure à élevée. À pertinence
élevée, le constat progresse sur sa pertinence, et la faiblesse probatoire est
consignée à son encontre plutôt qu'elle ne l'étouffe : ce qui importe et ne peut
pas encore être prouvé est une chose à poursuivre, non une chose à classer. Un
instrument qui classe sans suite tout ce qu'il ne peut pas encore documenter
classera précisément les constats qui méritaient d'être trouvés. La capacité
d'action est alors ce qui se tient entre la pertinence et le niveau 1 — le test
passe de *cela peut-il être prouvé* à *peut-on y faire quelque chose*.

Tout aussi délibéré : le moteur peut ne rendre **aucun constat**. L'exemple D est
une absence d'enregistrements qu'un calendrier de conservation autorise, et il
obtient le niveau 0. Un outil qui trouve toujours quelque chose n'est pas un
instrument de diagnostic.

**L'incidence opérationnelle est consignée, non dérivée.** Le niveau dérive de
quatre des cinq dimensions. L'incidence opérationnelle est évaluée, rapportée et
comparée entre constats ; elle ne déplace pas le niveau. La faire varier seule,
pour toutes les combinaisons des quatre autres, ne change jamais le résultat. La
question de savoir si elle devrait peser sur le niveau reste ouverte, et elle est
consignée comme limite dans l'architecture de développement. Y répondre
modifierait les exemples traités publiés ; il n'y est donc pas répondu ici.

## Le registre des obligations

Les lois particulières n'ont pas leur place à l'intérieur d'un cycle de vie — les
nommer daterait le modèle d'une juridiction et d'un moment. Elles figurent dans
un registre, où chaque disposition se décompose en étapes appelées à la porter :

| Colonne | Étape du cycle de vie |
|---|---|
| Critères d'admissibilité | Filtre d'admissibilité — ce qui doit être établi avant que l'action ne se poursuive |
| Contrôles | Contrôles — ce qui acquitte l'obligation |
| Types de preuve | Preuve — ce qui montre que le contrôle a fonctionné |
| Activités d'assurance | Assurance — qui le confirme de manière indépendante |

Cela donne au moteur quelque chose à évaluer au-delà des observations isolées :
la **couverture**. Une obligation assortie d'un critère d'admissibilité mais
d'aucun type de preuve est un constat de la même forme que l'exemple C —
documenté et inerte.

Les entrées sont choisies parce que chacune se comporte différemment. Article
50(2) du règlement européen sur l'IA, une obligation de transparence liant une
partie déterminée. Article 70, paragraphes 1 à 3, du même règlement,
l'obligation faite aux États membres de désigner et de doter leurs autorités
compétentes, où la mention « en vigueur » ne renseigne en rien sur son
exécution. Article 16 de la Convention-cadre du Conseil de l'Europe, un cadre de
gestion des risques inscrit dans un instrument adopté qui ne lie personne.
Migration cryptographique post-quantique, le cas anticipatif, où l'obligation se
cristallise dans l'avenir mais où le dommage commence dès maintenant.

Deux pages juridictionnelles accompagnent le registre :
[`docs/italia.md`](docs/italia.md), en italien, sur la loi-cadre 132/2025 et
l'entrée relative à l'article 70 ; et [`docs/turquie.md`](docs/turquie.md), sur
une obligation conventionnelle qui n'est pas encore entrée en vigueur et sur un
État qui ne l'a pas signée. 

Une couche d'exécution est proposée dans un dépôt distinct : [governance-lifecycle-api](https://github.com/jan-mcsweeney/governance-lifecycle-api) — architecture proposée, non implémentée.

Aucun texte législatif ou normatif n'est reproduit dans ce dépôt. Les entrées
paraphrasent et renvoient à la source.

## Exécuter les vérifications

```bash
python3 scripts/check_examples.py     # conformité au schéma + dérivation du niveau
python3 scripts/check_register.py     # structure + constats de couverture
``` 

Aucune dépendance. Sous Windows, utiliser py à la place de python3. Le premier redérive chaque niveau à partir des règles
publiées : si un niveau ne peut pas être reproduit, ce sont soit les règles soit
l'exemple qui sont erronés, et c'est précisément à cela que sert un exemple
traité. Le second signale les cas où une obligation est consignée mais non
portée, non prouvée ou non assurée, y compris les entrées qui déclarent un
inconnu.

## État d'avancement, et ce qui demeure provisoire

**v0.1.0.** Le cycle de vie, les règles de niveau et les contrats de schéma sont
stables.

**Les critères d'évaluation sont provisoires.** Les définitions Faible / Modérée
/ Élevée figurant dans [`docs/example-suite.md`](docs/example-suite.md) sont des
appréciations rédigées sous forme de tableau, et leur cohérence entre évaluateurs
indépendants n'a pas été testée — ce qui ne peut être fait seul. Elles pourront
changer avant la v1.0 — voir *Ce qui me serait le plus utile de votre part*,
ci-dessus.

Vous ajoutez des exemples ? Faites varier le **mode de défaillance**, non les
étiquettes. Deux scénarios portant des noms différents mais de même forme
sous-jacente sollicitent deux fois la même branche du barème. Les cinq exemples
présents échouent sur cinq dimensions différentes : conflit, reconstitution a
posteriori, inertie, absence autorisée, invérifiabilité. Les exemples publiés
sont fictifs et le demeurent.

## Licence

| Composant | Licence |
|---|---|
| Code — schéma, scripts | Apache License 2.0 (`LICENSE`) |
| Documentation — cadre, barème, exemples, registre | CC BY 4.0 (`LICENSE-DOCS.md`) |

Les deux imposent l'attribution en aval. Voir `NOTICE`.
