# Analisi catalogo Netflix — Data Visualization 

Analisi esplorativa e visuale del catalogo Netflix (`netflix_titles.csv`, **8.807 titoli**) realizzata nell'ambito del percorso **Master in AI e Agenti AI per il Business** (Università degli Studi Guglielmo Marconi e start2impact), con l'obiettivo di valutare trend storici, distribuzione geografica, target per rating e struttura multi-genere del catalogo.

## Risorse del progetto

* **Dashboard interattiva (Tableau Public):** `(https://public.tableau.com/app/profile/lorenzo.d.angeli/vizzes)`
* **Dataset di partenza:** `netflix_titles.csv` (8.807 righe)

## Struttura delle dashboard (Tableau Public)

Per mantenere la navigazione pulita e focalizzata, la pubblicazione espone esclusivamente le tre dashboard principali nascondendo le singole viste di lavoro:

1. **Dashboard 1 — Trend e mercati:** andamento temporale delle aggiunte al catalogo per formato (`Movie` vs `TV Show`) e distribuzione geografica dei titoli a livello globale.
2. **Dashboard 2 — Target e generi:** distribuzione per rating e formato (`Distribuzione del catalogo per rating e formato`) e classifica delle prime 15 categorie combinate (`Top 15 categorie di genere per formato`), con **filtri cross-vista** attivi e nota esplicativa che chiarisce come la codifica colore (`Movie` / `TV Show`) rappresenti il formato prevalente.
3. **Dashboard 3 — Analisi generi:** approfondimento sulla struttura multi-genere del catalogo e sul peso reale dei principali generi chiave (`Dramas`, `Comedies`, `Documentaries`, `Thrillers`), evitando la distorsione legata a etichette aggregate come *International* o alle stringhe multi-valore non disaggregate.

## Metodologia, pulizia dati e campi calcolati

* **Gestione valori mancanti (`IF ISNULL`):** sostituzione dei valori `NULL` nei campi descrittivi testuali (es. `cast`, `director`) con `"Non specificato"` tramite logica condizionale (`IF ISNULL([Campo]) THEN "Non specificato" ELSE [Campo] END`), così da preservare i titoli validi nelle analisi complessive
* **Isolamento dei generi chiave (`IF CONTAINS` + `MEDIA`):** poiché la colonna `Listed In` raccoglie più categorie nella stessa cella, sono stati creati flag binari (`1` / `0`) per isolare i generi chiave (`Dramas`, `Comedies`, `Documentaries`, `Thrillers`), calcolandone la media per misurare l'incidenza reale sul catalogo (es. **Dramas: 36,2%**).
* **Conteggio dei generi per titolo (`LEN` / `REPLACE`):** calcolo del numero di categorie associate a ciascun titolo tramite differenza di lunghezza della stringa (`LEN([Listed In]) LEN(REPLACE([Listed In], ",", "")) + 1`), distinguendo titoli mono-genere (**22,9%**) e multi-genere (**77,1%** complessivi: **34,7%** con 2 generi e **42,3%** con 3 generi).

## Principali evidenze

* **Volumi storici:** i lungometraggi (`Movie`) trainano storicamente il volume delle aggiunte al catalogo (con picco nel 2019), mentre le serie TV (`TV Show`) mantengono volumi più regolari.
* **Geografia e rating:** leadership produttiva degli Stati Uniti affiancata da mercati rilevanti (come India, Regno Unito e Giappone), con forte concentrazione dei rating **TV-MA** e **TV-14**.
* **Struttura multi-genere:** la maggior parte dei titoli combina più etichette di genere nel campo `Listed In`, rendendo indispensabile distinguere tra stringa combinata completa e incidenza del singolo genere.
* **Limiti del dataset:** presenza di valori mancanti o multipli in campi come `country` e `cast`, e assenza di metriche di visualizzazione/ore guardate per valutare le performance reali.


