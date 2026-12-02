# Robot lavapavimenti

- **Per chi:** casa grande, anche su più piani.
- **Cosa:** i 10 migliori robot che aspirano e lavano i pavimenti.
- **Budget:** intorno ai **150 €** (`CONFIG.budget`), filtri "Sotto 300 €" e "Sotto 200 €".
- **Aggiornamento 29/11/2026:** casa su **3 piani**, in più **3 gradini normali (15–18 cm) tra salotto e camera**: nessun robot li sale
  (i modelli che superano ostacoli arrivano a 4–6 cm e costano 500 €+), quindi si sposta a mano. Priorità: 1) **aspirazione alta**;
  2) **lavaggio anche leggero** (panno manuale va bene); 3) **mappe multipiano** e peso/dimensioni contenuti per portarlo. Il lavaggio automatico
  dei panni nella base non è più prioritario. Budget invariato (~150 €). Ordina per aspirazione + lavaggio + mappe, non per base.
- **Aggiornamento 02/12/2026 (priorità attuali):** il **budget (~150 €) conta più di tutto**. Dentro il budget: 1) **aspirazione massima** (Pa);
  2) **batteria il più lunga possibile** (minuti di autonomia, colonna "Autonomia"); 3) **base** che svuota la polvere e, meglio ancora, gestisce l'acqua:
  è un "in più", non un requisito (una base tutto-in-uno sotto i 200 € con ritiro a Vicenza quasi non esiste). Lavaggio anche leggero.
  Al massimo 3 modelli fuori budget (fino a ~300–330 €), solo se molto superiori in aspirazione/autonomia, e dillo nel verdetto.
  Robot che salgono le scale: il più economico (Dreame Cyber X) costa ~1.199 € e non è nei negozi di Vicenza, quindi esclusi.
- **Priorità precedenti:** 1) **lavaggio automatico dei panni nella base**; 2) **casa grande / più piani** (mappe multipiano, LiDAR, batteria lunga).
- **Attenzione:** il lavaggio automatico dei panni intorno ai 150 € è raro. Tieni i migliori veri da ~150 € e al massimo
  3 modelli un po' sopra (fino a ~300 €) che lo hanno, dicendo chiaramente nel verdetto che sono fuori budget.
- **Modelli facili da confondere su Amazon:** varianti con lo stesso nome base (es. Q5 / Q5 Pro / Q5 Max, versioni "+" con base
  autosvuotante): controlla nome completo e contenuto della confezione (base inclusa o no).
- **Vincolo (30/11/2026): ogni prodotto deve essere ritirabile in un negozio fisico in zona Vicenza** (click & collect gratuito). Amazon non conta (niente ritiro in negozio): tieni in `offers` solo negozi con ritiro verificato e scrivi nella `note` il punto vendita ("Ritiro in negozio: MediaWorld Vicenza (Centro Palladio)…"). Se un prodotto non ha nessuna offerta ritirabile, toglilo e sostituiscilo. Come verificare ogni giorno, con il browser integrato (le pagine sono Angular/JS, `curl` non basta):
  - **MediaWorld Vicenza** (Centro Palladio, S.S. Padana Sup. 60): sulla pagina prodotto clicca "Il tuo negozio" in alto, scrivi `Vicenza`, Invio, scegli "Vicenza", conferma. Poi ogni pagina prodotto mostra "Ritiro GRATUITO in negozio dal …" se è ritirabile; se la riga manca (di solito è un'offerta di un venditore terzo del marketplace) non lo è. La data e "MediaWorld Vicenza" si caricano dopo 5–15 s: se leggi solo "Ritiro GRATUITO in negozio / Verifica ritiro in negozio / Scegli il negozio" la pagina non ha ancora caricato il negozio, quindi clicca "Verifica ritiro in negozio" e leggi nel pannello la riga sotto "MediaWorld Vicenza". I prodotti con codice articolo a 9 cifre nell'URL sono di solito del marketplace (niente ritiro).
  - **Unieuro**: "Scegli il negozio" → CAP `36100` (il campo è un menu: usa `form_input`, poi clicca il suggerimento "Vicenza" e "Imposta CAP") → scegli "Unieuro Torri di Quartesolo" (a ~5 km; vicini anche Altavilla Vicentina, Mason Vicentino, Thiene, Schio, Rosà). Sulla pagina si legge "Ritiro a Unieuro Torri di Quartesolo — Gratuito"; se c'è "Non è possibile ritirare la tua prenotazione in questo punto vendita" non è ritirabile lì (prova Altavilla Vicentina).
  - **Euronics**: sulla pagina prodotto "Cambia negozio" / "Trova negozio" → città `Vicenza`, poi clicca il suggerimento "Vicenza, Veneto, Italia" (solo Invio lascia le distanze da un'altra posizione). Elenco con distanza e "Ritiro in negozio tra N giorni". Il punto più vicino col prodotto era Zurlo (Cittadella, 23,6 km); Euronics Bruno Vicenza (Centro Palladio) spesso non ha il prodotto. Oltre ~25 km non conta. Il prezzo in negozio può differire da quello online: scrivilo nella nota.
  - Non accettare cookie oltre lo stretto necessario ("Consenti solo cookie tecnici" / "Rifiuta tutti").
- **Colonne:** Aspirazione, Autonomia, Lavaggio. Nel confronto vince l'aspirazione più alta.
