# Danea Promo Manager

[English](#english) | [Italiano](#italiano)

## English

A WordPress plugin that manages WooCommerce promotions for products synchronized from Danea Easyfatt. It connects promotion rules configured in WordPress with a code entered in Danea's product link field.

### How it works

1. In the **Promo Danea** administration panel, select an existing WooCommerce product category and set a discount percentage.
2. The plugin generates a code based on the category name. Optional aliases can also be configured.
3. Enter the generated code or an alias in the product link field in Danea Easyfatt.
4. A separate integration sends that value to WooCommerce as the `meta_product_link` product metadata field.
5. The plugin matches the value with the configured promotion, assigns the product to the corresponding category and calculates the sale price from its regular price.

For example, a product with a regular price of €100 and a configured discount of 20% receives a sale price of €80. A 0% discount assigns the promotional category without calculating a new sale price.

### Features

- Configure a percentage discount for each promotional category.
- Generate codes from category names and define optional aliases.
- Reprocess products when their promotion code or regular price metadata changes.
- Reprocess matching products in batches from the administration panel.
- Update promotional categories and remove an applied promotional sale price when the product no longer matches a promotion.

### Requirements

- WordPress with WooCommerce active
- PHP 7.4 or later
- A separate integration that transfers Danea's product link value to the WooCommerce `meta_product_link` metadata field

### Current behavior and limitations

- Variable products and variations are excluded from processing.
- Promotional products are set to appear in the catalog but not in WooCommerce search results.
- Applying a discount sets the product's sale price and clears scheduled sale dates.
- After changing a discount or deleting a promotion, use **Sincronizza ora** in the plugin panel to update existing products.

### Technologies

PHP, WordPress, WooCommerce, JavaScript and CSS.

---

## Italiano

Plugin WordPress per gestire le promozioni WooCommerce dei prodotti sincronizzati da Danea Easyfatt. Collega le regole promozionali configurate in WordPress a un codice inserito nel campo link del prodotto in Danea.

### Come funziona

1. Nel pannello di amministrazione **Promo Danea**, seleziona una categoria di prodotti WooCommerce esistente e imposta una percentuale di sconto.
2. Il plugin genera un codice a partire dal nome della categoria. È possibile definire anche alias facoltativi.
3. Inserisci il codice generato o un alias nel campo link del prodotto in Danea Easyfatt.
4. Un'integrazione separata trasferisce il valore a WooCommerce nel metadato di prodotto `meta_product_link`.
5. Il plugin associa il valore alla promozione configurata, assegna il prodotto alla categoria corrispondente e calcola il prezzo in offerta a partire dal prezzo di listino.

Ad esempio, un prodotto con prezzo di listino di 100 € e uno sconto configurato del 20% riceve un prezzo in offerta di 80 €. Uno sconto dello 0% assegna la categoria promozionale senza calcolare un nuovo prezzo in offerta.

### Funzionalità

- Configurazione di uno sconto percentuale per ogni categoria promozionale.
- Generazione di codici dai nomi delle categorie e definizione di alias facoltativi.
- Rielaborazione dei prodotti quando cambiano i metadati del codice promozionale o del prezzo di listino.
- Rielaborazione dei prodotti a blocchi dal pannello di amministrazione.
- Aggiornamento delle categorie promozionali e rimozione del prezzo in offerta applicato quando il prodotto non corrisponde più a una promozione.

### Requisiti

- WordPress con WooCommerce attivo
- PHP 7.4 o superiore
- Un'integrazione separata che trasferisca il valore del campo link di Danea nel metadato WooCommerce `meta_product_link`

### Comportamento attuale e limitazioni

- I prodotti variabili e le variazioni sono esclusi dall'elaborazione.
- I prodotti promozionali sono impostati per apparire nel catalogo, ma non nei risultati di ricerca di WooCommerce.
- L'applicazione di uno sconto imposta il prezzo in offerta del prodotto e rimuove le eventuali date di offerta programmate.
- Dopo aver modificato uno sconto o eliminato una promozione, usa **Sincronizza ora** nel pannello del plugin per aggiornare i prodotti esistenti.

### Tecnologie

PHP, WordPress, WooCommerce, JavaScript e CSS.
