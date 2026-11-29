# Alert sonori in file di log grafici per sistemi autonomi complessi

**Autore:** Rodolfo Berretti · ORCID [0009-0008-3313-1951](https://orcid.org/0009-0008-3313-1951)

**Versione inglese di questa pagina:** [README_EN.md](README_EN.md)

Software dimostrativo di un file di log grafico per sistemi autonomi complessi. La base a terra lo usa per verificare dall'esterno le decisioni prese a bordo. L'esempio è una spedizione su Marte: un modulo di discesa e tre robot, 144 parametri su 4 pagine da 6 aree × 6 parametri.

Questa versione aggiunge gli **alert sonori**. Sono solo due e si distinguono bene all'ascolto, perché segnalano guasti gravi:

| Suono | Quando suona |
|---|---|
| **3 toni acuti** (880 Hz, 0,2 s ciascuno) | un parametro supera la soglia B2 |
| **tono lungo grave** (220 Hz, 5 s) | si perde il segnale fra la navetta e la Terra |

Il superamento della soglia B1 non suona: si vede solo come colore nella griglia.

> **Nomi, valori e scenari sono inventati e dichiarati**, solo per provare il metodo.

## Le demo
| Lingua | Demo |
|---|---|
| Italiano | [Apri la demo italiana](https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/it.html) |
| Inglese | [Apri la demo inglese](https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/en.html) |


Ogni demo è un unico file HTML: si apre con qualsiasi browser, senza installare programmi. Le demo si aprono direttamente da questi indirizzi:

- pagina d'ingresso, con tutte e due le demo: https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/
- italiano: https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/it.html
- inglese: https://rodolfoberretti-hub.github.io/alert-sonori-log-grafici/en.html

## Come si usa

1. Scegli lo scenario con i tasti **A** o **B** in cima al pannello.
2. Se vuoi simulare la perdita del segnale, spunta **«Perdita del segnale a T+50 h, senza ripristino»**.
3. Premi **«Avvia»**. La simulazione parte da T+0 e i fotogrammi arrivano uno alla volta, come a terra. Ogni fotogramma corrisponde a 1 ora di missione: il contatore accanto ai comandi segna l'ora, per esempio «T+36 h».

I browser fanno suonare una pagina solo dopo un clic dell'utente, perciò i suoni partono dopo la pressione di «Avvia».

**Comandi dei suoni:**

- I tasti **«Ascolta»** fanno sentire i due suoni prima della simulazione, così chi legge li riconosce.
- Suono e colore arrivano insieme. Quando suonano i 3 toni, il fotogramma successivo aspetta che finiscano (0,8 s): ogni suono parte nell'istante in cui compare il suo colore, e due suoni non si sovrappongono mai.
- Il suono in corso si spegne in quattro modi: «Presa visione», «Pausa», togliendo la casella «Suono» oppure ripremendo un tasto «Ascolta».

## Le classi di gravità

Ogni area del sistema ha una **classe**, cioè la gravità della conseguenza se un suo parametro supera B2. Le classi si decidono in progettazione, ragionando come chi è a bordo e vuole prima di tutto salvarsi e tornare a casa.

| Classe | Conseguenza | Aree della demo |
|---|---|---|
| **4** | perdita della navetta, nessun ritorno a casa | modulo di discesa: energia, termico, assetto e struttura, calcolo |
| **3** | perdita del collegamento con la Terra | modulo di discesa: comunicazioni |
| **2** | perdita di un robot | robot: energia, termico, mobilità, navigazione, comunicazioni e calcolo |
| **1** | perdita di dati scientifici | strumenti del modulo; braccio e strumenti dei robot |

La classe decide l'ordine delle emergenze: se due arrivano insieme, prima si apre quella di classe più alta, e una di classe 4 toglie subito lo schermo a una di classe inferiore. Un **non ritorno vero** è una combinazione di parametri vitali, prevista in progettazione, tutta oltre le soglie: per esempio, nello scenario B, la carica della batteria del modulo oltre B2 insieme alla potenza dei pannelli oltre B1.

## Scenario A: ruote del Robot 2 e collegamento del modulo

| Ora di missione | Suono | Causa |
|---|---|---|
| T+42 h | 3 toni | Robot 2, D1 corrente motori ruote oltre B2: il robot si ferma e va in sicurezza |
| T+43 h | 3 toni | Modulo, D1 margine relay oltre B2: la combinazione «Collegamento del modulo» diventa vera (classe 3). Il modulo prende lo schermo e il Robot 2 va in coda |
| T+44 h | 3 toni | Modulo, D2 pacchetti persi oltre B2 |
| dopo T+50 h | tono lungo | Perdita del segnale, al primo fotogramma che non arriva (solo con la casella spuntata) |

Prima di T+42 h la demo resta in silenzio.

## Scenario B: tempesta di polvere, energia del modulo (classe 4)

| Ora di missione | Suono | Causa |
|---|---|---|
| T+36 h | 3 toni | Modulo, A3 carica batteria oltre B2 con A4 oltre B1: la combinazione «Energia del modulo» è completa. È un non ritorno vero di classe 4: nessun ritorno a casa |
| T+41 h | 3 toni | Modulo, A4 potenza pannelli oltre B2 |
| T+42 h | 3 toni | Robot 2, D1 corrente motori ruote oltre B2: il robot si ferma e va in coda |
| T+44 h | 3 toni | Modulo, A6 polvere sui pannelli oltre B2 |
| T+50 h | 3 toni | Robot 1, E6 visibilità camere oltre B2. L'opacità dell'atmosfera conferma il calo: è reale, il robot va in coda |
| dopo T+50 h | tono lungo | Perdita del segnale (solo con la casella spuntata) |
| T+55 h | 3 toni | Modulo, F4 opacità polvere oltre B2 (solo senza perdita del segnale) |

Prima di T+36 h la demo resta in silenzio.

L'ora di missione è quella del contatore nella demo («Fotogramma … · T+… h»). Il suono parte nello stesso istante in cui il colore compare sulla griglia.

## Il file di log

Il tasto **«Memorizza il file di log»** salva tutta la sequenza in due file:

- un file HTML, che si apre con qualsiasi browser: per ogni fotogramma contiene la fascia di sintesi, le quattro griglie, la tabella dei valori di bordo, l'orario, il fotogramma codificato (9 bit per parametro) e l'impronta SHA-256 dei suoi dati;
- un file JSON con gli stessi dati.

## Pubblicazioni di riferimento

Questa demo aggiunge gli alert sonori al lavoro:

- *File di log grafici multipli per più sistemi complessi indipendenti a gestione autonoma* (italiano), DOI [10.5281/zenodo.24476255](https://doi.org/10.5281/zenodo.24476255)
- *Multiple graphical log files for several independent, autonomously managed complex systems* (inglese), DOI [10.5281/zenodo.24477890](https://doi.org/10.5281/zenodo.24477890)

Schema circolare: italiano DOI [10.5281/zenodo.24398663](https://doi.org/10.5281/zenodo.24398663), inglese DOI [10.5281/zenodo.24399196](https://doi.org/10.5281/zenodo.24399196). Brevetto 1183052: DOI [10.5281/zenodo.18519910](https://doi.org/10.5281/zenodo.18519910).

## Licenza e citazione

Questo progetto, compresi il metodo, gli schemi grafici, il codice sorgente e la documentazione, è rilasciato apertamente a beneficio delle comunità scientifiche, tecniche e didattiche.

* **Metodo, schemi grafici e documentazione:** licenza [Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.it). Il materiale si può condividere, studiare e adattare per qualsiasi scopo, citando l'autore.
* **Codice sorgente (HTML / JavaScript):** [licenza MIT](https://opensource.org/license/mit), testo completo nel file [`LICENSE`](LICENSE). È permesso usare, copiare, modificare e integrare il codice in altri sistemi, mantenendo la nota di copyright originale.

### Come citare questo lavoro

Chi usa questo metodo, lo schema grafico o il codice in ricerche, prototipi o pubblicazioni è pregato di citare l'autore e i DOI permanenti di Zenodo:

> **Berretti, R. (2026).** *File di log grafici multipli per più sistemi complessi indipendenti a gestione autonoma.* Zenodo. DOI: [`10.5281/zenodo.24476255`](https://doi.org/10.5281/zenodo.24476255) (italiano) · Versione inglese: *Multiple graphical log files for several independent, autonomously managed complex systems*, DOI: [`10.5281/zenodo.24477890`](https://doi.org/10.5281/zenodo.24477890) — ORCID: [`0009-0008-3313-1951`](https://orcid.org/0009-0008-3313-1951)
>
> Demo: *Alert sonori in file di log grafici per sistemi autonomi complessi* — Spedizione su Marte: griglie di controllo, fotogramma codificato, decisioni autonome e alert sonori.
