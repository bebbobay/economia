# Novità per versione

## 1.9 (dicembre 2026)
- **Statistiche → Andamento del saldo**: il saldo a fine mese (o giorno per giorno, scegliendo un mese) con una linea sola, una per conto o una per centro di costo (fino a 7). Con i filtri sui cdc si vede quanto c'è in quelle buste.
- **Statistiche → Confronta con**: affianca il periodo scelto a quello subito prima, allo stesso di un anno prima o a un altro della stessa durata, con variazione in euro e in percentuale. Se il mese è in corso, il confronto si ferma al giorno dell'ultimo movimento registrato (si può scegliere il periodo intero).
- **Statistiche → Preferiti**: si salva la vista con un nome e la si riapre con un tocco. Il periodo può spostarsi col tempo (es. sempre il mese in corso) o restare fisso. I preferiti si sincronizzano tra PC e telefono e sono nel backup.

## 1.8 (dicembre 2026)
- Nuova pagina **Statistiche**: si sceglie cosa guardare (uscite reali, entrate reali, allocazioni, previsto ed effettivo), il periodo, i filtri (conti, cdc, parola nella descrizione) e come dividere il risultato (mese, cdc, conto, descrizione).
- Riquadri con totale, media al mese e mese più alto (oppure previsto, effettivo e differenza), grafico e tabella. Toccando una barra o una riga si aprono i movimenti.
- I trasferimenti tra conti non sono né uscite né entrate: filtrando solo alcuni conti compaiono in un riquadro a parte.
- Grafico a scelta: **barre verticali**, **barre orizzontali** o **torta** (non vale per previsto/effettivo). Il grafico mostra tutte le voci e scorre; nella torta ogni voce ha la sua fetta (le prime 7 colorate, le altre in grigio).
- Divisione per mese: **linea tratteggiata della media** mensile.
- **Rimborso**: nel modulo Uscita si sceglie "Spesa" o "Rimborso". Il rimborso rimette i soldi nello stesso conto e cdc e nelle statistiche si sottrae alle uscite (non è un'entrata). Nello storico compare come "Rimborso" in verde.

## 1.7 (dicembre 2026)
- **In e Out contano anche i trasferimenti tra conti diversi**: per il conto che manda i soldi sono un'uscita del cdc, per quello che li riceve un'allocazione del cdc (es. bonifico del mutuo CC1 MUTUO → CC2 MUTUO: Out di CC1 e In di CC2). Nello stesso conto, come prima, contano solo le allocazioni da e verso Libero.

## 1.6 (dicembre 2026)
- **Trasferimento tra conti diversi** (es. prelievo CC1 → Cash): il cdc di arrivo è lo stesso di partenza e non si può cambiare (si sceglie solo da quale cdc esce). Nello stesso conto si può ancora spostare da un cdc all'altro.
- Corretto lo zero con il segno meno (**−0,00 €**), che poteva comparire nel Libero con molti movimenti.

## 1.5 (novembre 2026)
- Descrizione del movimento con **suggerimenti**: mentre scrivi compaiono le descrizioni già usate (es. "Co" → Conad).
- **Storico**: filtrando un solo cdc compare "Uscite per descrizione" (quanto speso per negozio o voce nel periodo filtrato).
- **Impostazioni → Cdc → Unisci cdc**: unisce un cdc in un altro (movimenti, previsioni, accantonamenti, saldi); i movimenti spostati prendono il nome del cdc unito nella descrizione.

## 1.4 (novembre 2026)
- Accantonamenti: la quota non si somma più da sola alle matrici. È un suggerimento; il pulsante **Scrivi nella matrice** la copia negli In (e i pagamenti negli Out) per i mesi scelti, sostituendo i valori di quel cdc.
- Per ogni busta: avviso se la matrice è diversa dal suggerito nei prossimi 12 mesi.
- La simulazione mostra il saldo della busta "se applichi" la quota.
- Frequenza in **mesi** (12 = ogni anno, 13, 24, 6…) con la data del **prossimo pagamento**; le spese già inserite vengono convertite in automatico.

## 1.3 (novembre 2026)
- Nuova pagina **In → Accantonamenti**: spese periodiche (assicurazione, bollo, gomme…) con quota mensile calcolata (importo ÷ anni ÷ 12, sommata per busta e arrotondata ai 5 € in su).
- La quota si somma alla matrice degli In; nel mese del pagamento l'uscita prevista si somma alla matrice degli Out (nelle celle compare "+importo").
- Simulazione del saldo della busta per 24 mesi con avviso se va sotto zero.
- Gli accantonamenti si sincronizzano tra i dispositivi.

## 1.2 (novembre 2026)
- Un dispositivo nuovo parte senza centri di costo: i nomi reali non sono più nel codice pubblico (arrivano dalla sincronizzazione o dal backup).

## 1.1 (novembre 2026)
- Numero di versione visibile in Impostazioni → Altro.
- L'app installata scarta la copia offline vecchia a ogni nuova versione.
- Un dispositivo nuovo parte con saldi iniziali a zero (i saldi veri arrivano dalla sincronizzazione o dal backup).

## 1.0 (novembre 2026)
- Prima versione fatta con Claude chat: Riepilogo, In, Out, Impostazioni, sincronizzazione Supabase.
