# Economia domestica: contesto del progetto

App personale (un solo utente, interfaccia in italiano) per gestire l'economia domestica con il metodo dei **centri di costo (cdc) virtuali**, che sostituisce il file Excel "Economia 2026". I soldi stanno nei **conti** (CC1, CC2, Cash) e sono suddivisi in **cdc** (buste virtuali), per esempio l'assicurazione dell'auto: si accantona ogni mese una quota, così la spesa annuale non pesa su un solo mese.

## Come lavorare con l'utente
- Non è un programmatore: spiega cosa fai in modo semplice, in italiano, e mostra il codice solo se lo chiede (gli piace vedere cosa viene fatto e dove).
- Non cambiare le regole sui dati senza chiedere. Dichiara le ipotesi. Non dire "fatto" prima di aver controllato (almeno `node --check` sullo script).
- Passi piccoli e verificabili. Dopo ogni modifica dì all'utente cosa guardare.
- Lavora su un branch e apri una pull request; il sito si aggiorna quando la PR viene unita in `main`.
- **Versione:** a ogni aggiornamento alza `VER` in `index.html` e `C` in `sw.js` allo stesso numero (es. 1.2) e aggiungi una voce in `CHANGELOG.md`.

## Struttura del repository
- `index.html`: l'intera app (HTML + CSS + JavaScript puro, un solo file, senza build né librerie). Lo script ha un blocco di sincronizzazione tra i marcatori `/*SYNC*/` e `/*END*/`.
- `config.js`: `window.ECON_CFG={url,anon}` con l'indirizzo del progetto Supabase (forma `https://CODICE.supabase.co`, non l'indirizzo della dashboard) e la chiave pubblica (publishable). Pubblica per progettazione.
- `sw.js`, `manifest.webmanifest`, `icon-*.png`: PWA installabile e funzionante offline.
- `supabase.sql`: tabelle `app_state` e `app_backup` con regole di sicurezza (RLS) e backup giornaliero.
- `GUIDA.md`: guida alla messa online.
- Sito: GitHub Pages (`https://bebbobay.github.io/economia/`). Database: Supabase (regione UE).
- **Nel repository non devono mai finire i dati dell'utente** (né l'importazione dell'Excel) né chiavi `service_role`/`secret`. Il repository è pubblico.

## Modello dati (stato `S`, salvato in localStorage `economia-v2`)
- `accounts[{id,name,open,color}]`: CC1 `#8fd3f4` (celeste), CC2 `#c7e8a9` (verde), Cash `#ffd08a` (arancione). `open` è il saldo iniziale. L'ordine dell'array è l'ordine scelto dall'utente.
- `cdcs[{id,name}]`: anche qui l'ordine dell'array è quello scelto dall'utente e va rispettato ovunque.
- `txs[{id,type,date,acc,cdc,acc2,cdc2,amt,desc}]`, tipi:
  - `in`: entrata su un conto (finisce in "Libero").
  - `out`: uscita da conto e cdc. Con `amt` negativo è un **rimborso** (dalla 1.8): rimette i soldi nello stesso conto e cdc e si sottrae alle uscite; nello storico è il tipo "Rimborso" (`ty2`).
  - `tr`: trasferimento (da conto/cdc a conto/cdc). `cdc="_"` significa **Libero** (parte del conto non allocata).
  - `sw`: scambio (due conti e due cdc, un solo importo): in A il cdc x passa a y e in B il cdc y passa a x.
- Tutti i saldi sono **derivati** da `calc()`: nessun saldo viene memorizzato. Libero = saldo conto − somma delle quote dei cdc nel conto.
- Regole: **conti e Libero non possono andare negativi** (`neg()` blocca il salvataggio), **i cdc sì**. Nel trasferimento il campo "A cdc" non ammette Libero: per disallocare si modifica o si elimina il movimento di allocazione. **Tra conti diversi il cdc di arrivo è uguale a quello di partenza** (campo bloccato, dalla 1.6; Libero → Libero ammesso): cdc diversi solo nello stesso conto o con lo Scambio.
- `pm["AAAA-MM"]["alloc|conto|cdc" oppure "out|conto|cdc"] = importo`: previsioni. Il tab In usa le allocazioni, il tab Out le uscite.
- `acc[{id,name,acc,cdc,amt,months,due,from}]`: **Accantonamenti** (In → Accantonamenti). Frequenza in mesi (`months`: 12 = annuale, 13, 24…). Quota mensile = somma per conto|cdc di amt/months, arrotondata ai 5 € in su (`ceil5`), conteggiata dai mesi ≥ `from`. Pagamento previsto in `due` ("AAAA-MM", "" = senza data fissa) e ogni `months` mesi dopo (`accDue`, `accNext`). `nz()` converte il vecchio formato 1.3 (every in anni, month, next anno). È solo un **suggerimento** (`accPlan(mo)`, cache `ap`): entra in `pm` solo col pulsante "Scrivi nella matrice" (`accWrite`), che per quel conto|cdc nei mesi scelti sostituisce alloc e out con i valori suggeriti. `pval(mo,chiave)` = solo `pm`. (In 1.3 si sommavano: tolto in 1.4 su richiesta dell'utente perché creava doppioni.) La simulazione a 24 mesi mostra il saldo "se applichi".
- `fav[{id,name,q,off}]` (1.9): preferiti delle Statistiche. `q` = copia dei campi `FK` di `Q`; `off` = distanza in mesi o anni da oggi (periodo che si sposta) oppure null (periodo fisso). Uniti per id in `mrg()`.
- `plans` (vecchie regole) non è più usato. `theme`: "", "light" o "dark".

## Schermate
Riepilogo · In · Out · Statistiche · Impostazioni (Storico con filtri e, con un solo cdc filtrato, "Uscite per descrizione"; Conti; Cdc con "Unisci cdc" = `cdcMerge(from,to)`; Altro).
La descrizione dei movimenti ha suggerimenti (`descList`, datalist). Per la spesa l'utente usa un solo cdc SPESA e mette il negozio nella descrizione.
In e Out hanno Annuale (Costruzione = matrice di previsioni con bozza e pulsante Salva; Situazione = previsto/effettivo/differenza) e Mensile (tabella con una macro-riga per cdc, righe Prev., Eff., Diff., colonne per conto più Tot).
Colori di stato: Diff. = 0 verde, > 0 giallo, < 0 rosso; Eff. = Prev. verde, maggiore rosso, minore arancione; previsione vuota (0) con effettivo 0 verde; colonna Tot gialla; linee spesse tra i mesi e a sinistra dei Tot.

**In/Out e trasferimenti (1.7):** `effs(t)` dà l'effettivo di In e Out. Un trasferimento tra conti diversi conta come uscita del cdc per il conto che manda e come allocazione del cdc per quello che riceve.
**Statistiche (1.8):** stato `Q` (non salvato), `qdata()` calcola, `statHtml()` disegna (`chartV`, `chartH`, `chartP`); sola lettura. In uscite/entrate reali i trasferimenti tra conti non contano: con un filtro sui conti compaiono in un riquadro a parte. Previsto/effettivo usa `effs` e `pm`, come le tabelle In e Out. Le entrate non hanno previsto (scelta dell'utente).
**Statistiche (1.9):** `cdata()` = `qdata()` del periodo scelto (`v`) più quello di confronto (`p`), stessa durata, mesi affiancati per posizione; con un periodo non finito si ferma al giorno di `cday()` (ultima entrata/uscita registrata). `bdata()`, `chartL()`, `balHtml()` = andamento del saldo, con le stesse regole di `calc()` (`fx(t)` = effetto di un movimento). Preferiti: `favOpen`, `favForm`, `favHtml`.

## Sincronizzazione (local-first)
`fetch` diretto alle API REST di Supabase (senza libreria). Login con email e password dell'unico utente. Un solo documento `app_state(user_id, data jsonb, version)` per utente, con aggiornamento condizionato sulla versione e **unione a tre vie per id** (`mrg()`) tra base locale, stato locale e stato remoto. La base sta in localStorage `economia-sync`. È stata provata con un server simulato e poi in uso reale con Supabase (PC e telefono).

## Da fare
1. ~~Accantonamenti~~ (fatto in 1.3/1.4). **Verificare i dati importati dall'Excel**: il residuo 2025 dei cdc risulta registrato come allocazione di gennaio 2026 (es. BMW CC1 Eff. gennaio 483,19 invece di 220).
2. ~~Statistiche, seconda parte~~ (fatta in 1.9). Le entrate previste non si fanno: l'utente le considera non prevedibili.
3. Formato data e valuta, movimenti ricorrenti, importazione CSV dell'estratto conto.
4. Messaggi d'errore di sincronizzazione più chiari.
