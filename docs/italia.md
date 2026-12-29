**[Architecture (FR)](../README.md)** · **[Architecture (EN)](../README.en.md)**

# Il livello giurisdizionale italiano

Questa pagina presenta il modo in cui il registro delle obbligazioni rappresenta
un'obbligazione di diritto italiano ed europeo, e ciò che il motore di
valutazione riesce e non riesce a dirne. Il ciclo di vita resta generico: la
giurisdizione risiede nel registro, il giudizio nel motore.

---

## La legge quadro

La **legge 23 settembre 2025, n. 132** (Gazzetta Ufficiale n. 223 del 25
settembre 2025, in vigore dal 10 ottobre 2025) è la prima legge quadro nazionale
sull'intelligenza artificiale adottata da uno Stato membro dell'Unione.

Due disposizioni ne definiscono la natura, e sono quelle che interessano
un'architettura di governance:

- **Articolo 1, comma 2** — la legge si interpreta e si applica in conformità al
  regolamento (UE) 2024/1689.
- **Articolo 3, comma 5** — la legge non introduce obblighi ulteriori rispetto a
  quelli già stabiliti dal regolamento.

Si tratta dunque di una legge di *macchina istituzionale* e non di contenuto
sostanziale: designa, coordina, sanziona, delega, senza creare doveri nuovi. È
la stessa separazione che questa architettura adotta — il ciclo di vita è
generico, la giurisdizione sta nel registro.

La legge designa l'**Agenzia per la Cybersicurezza Nazionale (ACN)** quale
autorità di vigilanza del mercato e l'**Agenzia per l'Italia Digitale (AgID)**
quale autorità di notifica.

## Le deleghe e il loro esercizio

L'**articolo 24** ha delegato al Governo l'adozione di decreti legislativi di
adeguamento dell'ordinamento nazionale al regolamento, entro dodici mesi
dall'entrata in vigore della legge: **10 ottobre 2026**.

La delega è stata esercitata, con tre giorni di margine:

| Atto | Firma | Pubblicazione | Entrata in vigore |
|---|---|---|---|
| D.Lgs. 160/2026 | 9 settembre 2026 | — | — |
| D.Lgs. 179/2026 | 7 ottobre 2026 | GU n. 234 dell'8 ottobre 2026 | 23 ottobre 2026 |

Il secondo decreto disciplina i poteri delle autorità nazionali, le sanzioni
amministrative, la formazione in materia di IA e la valutazione dei rischi nei
luoghi di lavoro.

Due elementi meritano di essere registrati. Il Consiglio dei ministri aveva
approvato i due schemi in via definitiva il **4 agosto 2026**, ma al **settembre
2026** i testi non erano ancora pubblicati in Gazzetta: una voce di registro
redatta in quelle settimane avrebbe riportato «approvati, non pubblicati» e
avrebbe richiesto una correzione un mese dopo. E le deleghe prevedono una
**proroga di sessanta giorni** quando i pareri parlamentari intervengono in
ritardo: un criterio di ammissibilità che poggia su una data che può spostarsi.

## Come il registro rappresenta l'obbligo

L'obbligo registrato non è la legge italiana — che, per l'articolo 3, comma 5,
non ne crea alcuno — ma la disposizione europea che l'Italia ha adempiuto con
essa:

**[`register/eu-ai-act-70-1-3.json`](../register/eu-ai-act-70-1-3.json)** —
regolamento (UE) 2024/1689, articolo 70, paragrafi da 1 a 3.

| Colonna | Contenuto |
|---|---|
| Soggetto obbligato | Stato membro |
| Stato | in vigore |
| Si applica dal | 2 agosto 2025 |
| Criteri di ammissibilità | 5, di cui 4 con esito NO-GO |
| Controlli | 7 |
| Tipi di prova | 7 |
| Attività di assurance | 3 |

Il paragrafo 3 impone allo Stato membro di dotare le autorità designate di
risorse tecniche, finanziarie e umane adeguate, con personale stabilmente
disponibile e competenze che coprano le tecnologie di IA, il trattamento dei
dati, la protezione dei dati personali, la cibersicurezza, i diritti
fondamentali e i rischi per la salute e la sicurezza. È uno dei rari casi in cui
la *capacità di adempiere* costituisce essa stessa l'obbligo.

L'articolo 70 è inoltre collegato all'articolo 50, paragrafo 2, da un fatto
condiviso e non da una dipendenza: entrambi sono stati modificati dal
regolamento (UE) 2026/1744 dell'8 luglio 2026. Il registro lo registra come
relazione simmetrica (`related_to`), distinta da `depends_on`, che è direzionale.

## Due soggetti, un obbligo, due esiti

Una sola voce di registro, due Stati membri, comportamenti opposti. Nessuno dei
due è visibile a partire dall'altro.

### Francia

**Osservazione.** La Francia non ha adottato la designazione delle autorità
competenti ai sensi dell'articolo 70. Il disegno di legge DDADUE che reca lo
schema — DGCCRF con funzione di coordinamento, CNIL per le pratiche vietate e la
maggior parte degli usi di cui all'allegato III, Arcom e le autorità di settore —
è stato approvato dal Senato il **18 febbraio 2026** e da allora è fermo in
commissione all'Assemblea nazionale, a oltre un anno dal termine del **2 agosto
2025**.

**Prova.** L'elenco della Commissione indica il punto di contatto unico come
ancora pendente. La Corte dei conti francese, nella relazione del novembre 2025,
ha rilevato che la strategia nazionale sull'IA è rimasta priva di guida tra la
partenza del coordinatore nazionale nel luglio 2025 e l'arrivo del successore nel
marzo 2026: otto mesi.

**Valutazione.**

| Dimensione | Punteggio |
|---|---|
| Forza probatoria | Elevata |
| Chiarezza cronologica | Elevata |
| Rilevanza per la governance | Elevata |
| Impatto operativo | Elevato |
| Azionabilità | Moderata |

Rilevanza elevata e azionabilità almeno moderata: il motore deriva il
**livello 1 — prioritario**. La soglia probatoria non si applica, e qui non
servirebbe: la prova è solida. L'azionabilità è moderata e non elevata perché la
leva esiste — la procedura di infrazione della Commissione, con la Corte di
giustizia come sede — ma non è nelle mani del soggetto obbligato.

### Italia

L'Italia ha adempiuto. Le autorità sono designate per legge, il punto di
contatto unico è notificato, i decreti attuativi sono stati adottati entro il
termine.

**Il motore non ha modo di registrarlo.**

L'ingresso strutturato accoglie l'osservazione di un problema. Il solo campo che
restituisce il livello 0 è `authorising_instrument`, la cui definizione è
esplicita: «riferimento a qualsiasi strumento che autorizzi lo stato osservato —
piano di conservazione, esenzione approvata, certificato di distruzione». La
legge 132/2025 non *autorizza* uno stato di cose: lo *costituisce*.

Sono cose diverse. L'esempio D del repertorio è un'assenza che uno strumento
consente. L'Italia è un dovere che qualcuno ha effettivamente assolto.

## Ciò che il modello non riesce a esprimere

Il modello sa registrare l'inadempimento e l'assenza autorizzata. Non sa
registrare l'adempimento.

Un registro dei ventisette Stati membri potrebbe dire quali presentano un
problema; non potrebbe dire quali hanno adempiuto, ma soltanto quali non sono
stati osservati mentre non adempivano. Per uno strumento di governance è una
lacuna seria, e non è la Francia a rivelarla.

**È l'Italia.** Se ogni Stato membro si fosse comportato come la Francia, il
motore li avrebbe valutati tutti e nessuno si sarebbe accorto che non sa
esprimere l'adempimento. Il caso italiano è ciò che ha portato alla luce il
limite.

Un secondo limite emerge dallo stesso accostamento: l'ingresso strutturato non
dispone di alcun campo che colleghi un'osservazione alla voce di registro cui si
riferisce. Il lettore capisce dal testo che entrambe le valutazioni riguardano
l'articolo 70; nulla di leggibile da una macchina lo dice. I due livelli
dell'architettura sono uniti nella prosa e non nei dati.

Entrambi i limiti sono emersi applicando il modello a questo strumento, e non
ispezionando lo schema. È il modo in cui sono stati individuati tutti i limiti
registrati per questa architettura.

## Fonti

Nessun testo legislativo o normativo è riprodotto in questo repository. Le voci
parafrasano e rinviano alla fonte.

- Legge 23 settembre 2025, n. 132 — GU n. 223 del 25 settembre 2025
- D.Lgs. 160/2026 e D.Lgs. 179/2026 — GU n. 234 dell'8 ottobre 2026
- Regolamento (UE) 2024/1689, articolo 70 e articolo 50
- Regolamento (UE) 2026/1744 dell'8 luglio 2026
- Cour des comptes, relazione sulla strategia nazionale francese per
  l'intelligenza artificiale, novembre 2025
