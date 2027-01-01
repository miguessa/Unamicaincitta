# 1aic | Decisione linguistica e fonti per Business Model Canvas e business plan

**Decisione consolidata:** la prima versione dell'interfaccia di Un'amica in città utilizza quattro lingue: **arabo, spagnolo, inglese e cinese mandarino**. La scelta vale per l'MVP Stage 1 (orientamento all'avvio dell'apprendimento gratuito dell'italiano), con accessibilità vocale e visiva anche per persone con difficoltà di lettura. Non è un'esclusione definitiva di altre lingue.

**Data decisione:** 1 gennaio 2027. **Ambito geografico:** Milano; per la quantificazione è usata la provincia/Città metropolitana, non il solo Comune.

## Ratio / metodologia

1. **Domanda pertinente = nuovi flussi, non stock di residenti.** Si considerano i nuovi permessi di soggiorno rilasciati a cittadini non UE, per cittadinanza, dal 2022 in avanti, quando disponibili. È un indicatore amministrativo imperfetto degli arrivi: non rappresenta tutti i cittadini UE, le persone senza permesso, tutti i richiedenti asilo o l'insieme dei nuovi residenti; i permessi annuali non coincidono necessariamente con persone uniche appena entrate.
2. **Criterio linguistico deliberato dall'utente:** contare soltanto la cittadinanza di Stati in cui una delle quattro lingue ha uno status **ufficiale o un uso legale esplicitamente autorizzato per funzioni statali**. Non assegnare persone a una lingua in base a un'ipotizzata lingua ponte, a una diffusione culturale non ufficiale o alla competenza individuale presunta. Lo status esatto e l'applicabilità a territori plurilingui vanno controllati Stato per Stato.
3. **Evitare il doppio conteggio:** la stessa cittadinanza non può figurare più volte nel totale di copertura se più lingue selezionate sono ufficiali nello stesso Paese.
4. **Criterio di scelta:** combinare consistenza numerica dei flussi recenti, copertura aggiuntiva delle cittadinanze e sostenibilità operativa dell'MVP. La scelta delle quattro lingue è stata approvata dall'utente.
5. **Precisazione fondamentale:** copertura *potenziale per cittadinanza* ≠ quota di migranti che effettivamente parlano, capiscono, leggono o ascoltano quelle lingue. La seconda non è ricavabile dai soli permessi e va verificata con utenti e operatori.

## Stima di lavoro citata nella decisione

In chat è stata presentata una **stima preliminare del 62,5%** per il biennio **2024–2025**, derivata da **49.457** permessi associati a cittadinanze attribuite alle quattro lingue su **79.083** permessi non UE complessivi, con quote indicative: arabo 27,3%; spagnolo 19,1%; inglese 10,0%; cinese 6,0%.

**Stato della prova: STIMA DA RI-VALIDARE prima di usarla come dato definitivo in un BMC, business plan pubblico o presentazione a finanziatori.** Il totale 79.083 è coerente con i due totali annuali 2024 (30.935) e 2025 (48.148), ma in questa verifica non è stato possibile riaprire l'intero dettaglio originale provincia × cittadinanza × anno e riconciliare indipendentemente tutti i 49.457 casi. Anche il perimetro delle cittadinanze attribuite all'inglese richiede revisione giuridica Stato per Stato, e alcuni Paesi ufficialmente plurilingui richiedono cautela. Non trasformare il 62,5% in percentuale di persone sicuramente raggiungibili. **Niente coefficiente di conoscenza linguistica inventato.**

## Fonti da conservare

**Primarie / istituzionali**
- ISTAT, *Cittadini non comunitari in Italia – Anno 2025*, comunicato e dataset associati: https://www.istat.it/comunicato-stampa/cittadini-non-comunitari-in-italia-anno-2025/
- ISTAT, *Cittadini non comunitari in Italia – Anno 2024*: https://www.istat.it/comunicato-stampa/cittadini-non-comunitari-in-italia-anno-2024/
- Ministero del Lavoro e delle Politiche Sociali, *La presenza migrante nelle Città metropolitane*: https://www.lavoro.gov.it/priorita/pagine/la-presenza-migrante-nelle-citta-metropolitane
- Ministero del Lavoro, *Rapporto annuale 2025 sulla presenza dei migranti nelle aree metropolitane*: https://www.lavoro.gov.it/priorita/pagine/la-presenza-dei-migranti-nelle-citta-metropolitane-pubblicato-il-rapporto-annuale

**Elaborazioni secondarie utili alla verifica territoriale**
- *Atlas of Visas*, Milano, permessi per motivo e cittadinanza (dichiara fonte ISTAT, CC BY 4.0), serie 2016–2025: https://www.atlasofvisas.com/it/countries/italy/province/milano/
- *Milano in dati*, «Le comunità di Milano», nota metodologica su nuovi permessi, serie provinciale e distinzione rispetto ai residenti: https://milanoindati.it/comunita/

## Implicazioni per il BMC

- **Customer Segments:** nuovi migranti non UE nell'area metropolitana milanese, con attenzione a giovani, minori non accompagnati e persone con basse competenze linguistiche o alfabetiche, senza esclusività.
- **Value Proposition:** onboarding gratuito nella lingua selezionata, con ascolto delle istruzioni e supporti visivi; accompagnamento fino al primo utilizzo di una risorsa didattica esterna pertinente.
- **Key Activities / Key Resources:** mantenere quattro localizzazioni curate, output audio effettivamente funzionanti su dispositivi comuni e un catalogo di risorse formative verificate per lingua ed età.
- **Metrics:** paese e lingua scelti *solo con dati aggregati, privacy by design e particolare cautela per minori*; quota utenti che aprono una risorsa, che riescono a iniziare, difficoltà di riconoscimento audio, richiesta di lingue non disponibili.
- **Cost Structure:** traduzioni preparate e conservate staticamente; evitare chiamate a modelli AI a ogni visita; testare la sintesi vocale e la dettatura del browser, senza presupporre copertura universale per ogni dispositivo e lingua.

## Regola di aggiornamento

La decisione sulle quattro lingue resta congelata fino a nuovi elementi sostanziali (dati ufficiali aggiornati o test utenti). Per il business plan citare il **62,5% soltanto come stima preliminare non validata**; mantenere URL, anno, geografia, denominatore, classificazione per cittadinanza, esclusioni e data di estrazione.

## Limite da approfondire in una fase successiva

La base statistica dei nuovi permessi di soggiorno **non intercetta tutti i flussi migratori in ingresso a Milano** (es. alcune situazioni di irregolarità, segmenti dei richiedenti protezione, cittadini UE, altri casi non rilevati dalla metrica). Questo **limite è deliberatamente rimandato** a un'analisi successiva del mercato/beneficiari potenziali e non modifica ora le quattro lingue dell'MVP. La misura del bacino servito non va descritta come copertura di *tutti* i migranti in arrivo.

## Stato implementazione mock-up (1 gennaio 2027)

La schermata iniziale del prototipo GitHub espone esclusivamente **العربية · Español · English · 中文**. Traduzioni dell'interfaccia, messaggi del microfono e sintesi vocale inglese sono stati aggiunti. Il bengalese non figura più fra le lingue selezionabili nell'MVP. Funzionamento vocale e customer journey completo ancora da validare su dispositivi reali.
