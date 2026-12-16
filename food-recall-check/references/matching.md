# Matching guide and report templates

## Normalize before comparing

- Lowercase, remove accents (paté -> pate, ànec -> anec), drop pack sizes (60g, 500 ml, x2) and punctuation.
- Expand common receipt abbreviations only when obvious.
- Keep a mapping of product names across languages: "Paté de pato a las 4 pimientas" = "Paté amb ànec i 4 pebres" = "duck pâté with 4 peppers".
- Supermarket own brands carry the store name (for example a store's own label). If an alert names a store brand, any receipt from that store with the same product type and no other brand is at least CLOSE.

## Decision steps

1. Same brand and same product (any language or spelling)? -> **BOUGHT**.
2. In a pending or undelivered order? -> **BOUGHT**, and suggest cancelling or refusing that item.
3. Same brand, different product? -> **CLOSE**.
4. Same product type, store the user shops at, brand unknown? -> **CLOSE**.
5. Lot or best-before known and outside the recalled range? -> downgrade one level and explain.
6. Otherwise -> **CLEAN**.

## Worked example (real alert)

AESAN alert 2026_90, Ref. ES2026/747, published 16/12/2026, also on ACSA the same day:
"Alerta por presencia de semillas de Abrus precatorius en paté procedente de España". The seeds contain the toxin abrin. Affected, with best-before date before March 2027:

- Mitjans: Paté de pato a las 4 pimientas; Fondant de foie con manzana y butifarra negra
- Casa Forner: Paté de pato a las 4 pimientas
- Ametller Origen: Paté de pato a las 4 pimientas (Catalan label: Paté amb ànec i 4 pebres)
- Establiments Andreu: Fondant de foie con manzana y butifarra negra

Official pages: https://www.aesan.gob.es/alertas/2026_90 and https://acsa.gencat.cat/ca/actualitat/alertes/2026/alerta-abrus-precatorius.html

Example outcomes for a made-up household:

| Purchase | Result | Why |
|---|---|---|
| "PATE ANEC 4 PEBRES" bought at a store whose own brand is Ametller Origen | BOUGHT | Same brand and product, Catalan name |
| "Bloc foie-gras Mitjans 55g" | CLOSE | Same brand (Mitjans), different product, not listed |
| "Paté de pato Martiko" | CLEAN | Different brand, not listed |
| "Paté" with no brand, bought at a store that sells the recalled brands | CLOSE | Brand unknown, ask the user to check the package |

## Report templates

Use the user's language. Replace the placeholders.

### Spanish

BOUGHT:
> ⚠️ **Atención: has comprado un producto retirado.**
> **{producto}** ({marca}), comprado en {tienda} el {fecha}{, pedido pendiente si aplica}.
> Motivo: {peligro}. Alerta oficial {referencia} del {fecha_alerta}.
> No lo comas. Comprueba el lote y la fecha ({lote_o_fecha_afectados}). Devuélvelo a la tienda{ o cancela ese producto del pedido}.
> Alerta oficial: {enlace}

CLOSE:
> Ojo: {producto_comprado} es de la misma marca que {producto_retirado}, pero no está en la alerta. Si aún lo tienes, comprueba marca y lote. Alternativa segura: {alternativa}.

CLEAN WEEK:
> ✅ Semana limpia: ninguna alerta alimentaria de esta semana coincide con tus compras (AESAN, ACSA{, RASFF}).

### Catalan

BOUGHT:
> ⚠️ **Atenció: has comprat un producte retirat.**
> **{producte}** ({marca}), comprat a {botiga} el {data}{, comanda pendent si escau}.
> Motiu: {perill}. Alerta oficial {referència} del {data_alerta}.
> No te'l mengis. Comprova el lot i la data ({lot_o_data_afectats}). Torna'l a la botiga{ o cancel·la aquest producte de la comanda}.
> Alerta oficial: {enllaç}

CLOSE:
> Compte: {producte_comprat} és de la mateixa marca que {producte_retirat}, però no és a l'alerta. Si encara el tens, comprova marca i lot. Alternativa segura: {alternativa}.

CLEAN WEEK:
> ✅ Setmana neta: cap alerta alimentària d'aquesta setmana coincideix amb les teves compres (ACSA, AESAN{, RASFF}).

### English

BOUGHT:
> ⚠️ **Warning: you bought a recalled product.**
> **{product}** ({brand}), bought at {store} on {date}{, pending order if applicable}.
> Reason: {hazard}. Official alert {reference}, {alert_date}.
> Do not eat it. Check the lot and date ({affected_lot_or_date}). Return it to the store{ or cancel that item from the order}.
> Official alert: {link}

CLOSE:
> Heads-up: {bought_product} is from the same brand as {recalled_product}, but is not listed in the alert. If you still have it, check brand and lot. Safe alternative: {alternative}.

CLEAN WEEK:
> ✅ Clean week: no food alert this week matches your purchases (AESAN, ACSA{, RASFF}).

### Disclaimer line (append when there is a BOUGHT or CLOSE item)

- ES: Comprobación automática basada en alertas públicas. Manda siempre la alerta oficial y la tienda. Si alguien ha comido un producto retirado y se encuentra mal, consulta a un médico o llama al 112.
- CA: Comprovació automàtica basada en alertes públiques. Sempre preval l'alerta oficial i la botiga. Si algú s'ha menjat un producte retirat i es troba malament, consulta un metge o truca al 112.
- EN: Automatic check based on public alerts. The official alert and the store are the authority. If someone ate a recalled product and feels unwell, contact a doctor or call 112.
