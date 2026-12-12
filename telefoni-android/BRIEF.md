# Telefoni Android sui 200 € e sui 250 €

- **Per chi:** l'utente, per sé. Telefono Android nuovo, con garanzia italiana.
- **Cosa:** i 10 migliori **smartphone Android in due fasce**: **~200 €** (`CONFIG.budget`, tolleranza fino a ~230 €) e **~250 € (230-270 €)**, aggiunta il 12/12/2026. Filtri "Sotto 270 €", "Sotto 250 €", "Sotto 200 €". La classifica mescola le due fasce (7 modelli da 200 €, 3 da 250 €: Galaxy A27 5G, Nothing Phone (3a) Lite, Redmi Note 17 4G 6/256); dichiara la fascia nel verdetto. Nella fascia 250 € cerca il miglior rapporto qualità/prezzo: 5G, NFC, aggiornamenti lunghi, batteria, schermo AMOLED, processore.
- **Negozi:** solo **Unieuro, MediaWorld, Trony, Euronics, Expert** (`CONFIG.stores = "any"`: si mostrano i negozi che hanno l'offerta). **Amazon escluso.** Escludi i venditori esterni del marketplace MediaWorld (ID prodotto lunghi, 8-9 cifre: legali ma non venduti da MediaWorld) e le versioni brandizzate dagli operatori (TIM, Vodafone, Wind Tre).
- **Criteri:** 1) 5G; 2) RAM/memoria (almeno 4/128 GB, meglio 8/256 GB); 3) batteria e ricarica; 4) schermo (AMOLED/120 Hz meglio dell'HD+); 5) fotocamera; 6) NFC; 7) anni di aggiornamenti; 8) modello recente. Tieni qualche 4G solo se batteria o schermo sono molto meglio dei 5G dello stesso prezzo, e dichiaralo.
- **Colonne:** Rete, Memoria, Batteria. Nel confronto vince la batteria più grande.
- **Occhio sui modelli:** stesso nome con versioni diverse: **4G e 5G** (Honor 400 Smart 4G 8/256 contro 5G, Redmi Note 17 4G contro 5G, Redmi 15 4G contro 5G TIM, realme C100 5G contro C100x 4G), **memoria** (4/128, 4/256, 6/256, 8/256), colori con prezzi diversi, bundle con cuffie/custodie. Confronta sempre rete + memoria nel titolo della pagina. NFC e processore non sempre indicati: scrivi "n.d." se non confermati.
- **Come leggere i prezzi:**
  - Unieuro: `curl` della pagina prodotto, primo `"price":{...,"value":N}` e `stockLevelStatus` (outOfStock → `fresh: false`).
  - MediaWorld: `curl` della ricerca `/it/search.html?query=...` (JSON-LD con nome, prezzo, url), poi pagina prodotto.
  - Euronics: elenco `https://www.euronics.it/telefonia/smartphone-e-cellulari/smartphone/?p=N` con `curl` (URL dei prodotti), poi pagina prodotto `"price":"N"` e `availability`.
  - Trony: ricerca `https://www.trony.it/search.php?search_query=...&section=product`; sulla pagina il prezzo è `"price":{"with_tax":{...,"value":N}` (o `sale_price_with_tax`).
  - Expert: pagina prodotto con `curl`, `"@type":"Offer"` e `price`; la ricerca e gli elenchi sono bloccati, trova le pagine con WebSearch (`allowed_domains: expert.it`) o provando `https://www.expert.it/it/it/exp/shop/product/EXP<codice>` con codici vicini.
