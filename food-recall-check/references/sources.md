# Sources: official food alerts in Spain and Catalonia

All sources are public and free. Read them with a normal web fetch. Some lists are rendered with JavaScript; the JSON endpoints below return the same data.

## AESAN: Agencia Española de Seguridad Alimentaria y Nutrición (Spain)

- Home of the alert network: https://www.aesan.gob.es/alertas/ (Catalan: https://www.aesan.gob.es/ca/alertas)
- Full list: https://www.aesan.gob.es/alertas/alertas-alimentarias
- Search: https://www.aesan.gob.es/alertas/buscador-alertas
- Single alerts: https://www.aesan.gob.es/alertas/YYYY_NN, for example https://www.aesan.gob.es/alertas/2026_90. Extensions add a suffix, for example /alertas/2026_87_ampliacion.

How to read an alert page:
- Title line gives the hazard, the product and the origin, plus the reference: "(Ref. ES2026/747)".
- The date is shown under the title (dd/mm/yyyy).
- "Los datos de los productos implicados son:" starts the list of brands and products.
- Look for "lote", "fecha de consumo preferente", "fecha de caducidad", "cualquier presentación".
- "Se adjuntan imágenes disponibles:" is followed by package photos.
- "Se recomienda a las personas que tengan en su domicilio..." gives the official advice.

Groups:
- *Alertas alimentarias de interés para toda la población*: general public. Always check.
- *Alertas alimentarias para personas con alergias, intolerancias...*: undeclared allergens. Check for users with allergies; otherwise one line at the end.
- *Alertas alimentarias para personas que consumen complementos alimenticios*: food supplements. Check only if the user buys supplements.

## ACSA: Agència Catalana de Seguretat Alimentària (Catalonia)

- List: https://acsa.gencat.cat/ca/actualitat/alertes
- JSON list (works without JavaScript): https://acsa.gencat.cat/content/acsa/ca/actualitat/alertes/jcr:content/root/container/container/automatic_content_li.data.json
  Each item has "title", "path" (relative to https://acsa.gencat.cat), "publishDate" (UTC) and "tags".
- Single alerts: https://acsa.gencat.cat/ca/actualitat/alertes/YYYY/<slug>.html, for example /ca/actualitat/alertes/2026/alerta-abrus-precatorius.html
- Tags: "Alertes d'interès general", "Alertes d'al·lèrgies i intoleràncies", "Alertes complements alimentaris".
- ACSA often publishes Catalan alerts before or alongside AESAN, and lists products by "Marca" and "Producte".

## RASFF: EU Rapid Alert System for Food and Feed

- Portal: https://webgate.ec.europa.eu/rasff-window/screen/search
- It is a JavaScript app. If the assistant cannot use it, rely on AESAN and ACSA, which relay the RASFF notifications that affect Spain.
- Keep only notifications about food for consumers where Spain is the origin, a distribution country or the notifying country. Many RASFF entries never reach shops.

## Keywords (ES / CA / EN)

| Meaning | Spanish | Catalan | English |
|---|---|---|---|
| alert | alerta alimentaria | alerta alimentària | food alert |
| recall / withdrawal | retirada del mercado, retirar | retirada del mercat, retirar | recall, withdrawal |
| extension | ampliación de información | ampliació de l'alerta | update |
| brand | marca | marca | brand |
| lot | lote, L | lot | lot, batch |
| best before | fecha de consumo preferente | data de consum preferent | best before |
| use by | fecha de caducidad | data de caducitat | use by |
| do not eat | no consumir, abstenerse de consumir | no consumir, abstenir-se de consumir-lo | do not consume |
| return | devolver al punto de venta | retornar al punt de venda | return to the shop |
| undeclared | presencia no declarada | presència no declarada | undeclared |
| allergen | alérgeno, alergia | al·lergen, al·lèrgia | allergen |

Common hazards: Salmonella, Listeria monocytogenes, E. coli, hepatitis A, norovirus, histamina, fragmentos de vidrio / fragments de vidre, fragmentos de metal / metall, plástico / plàstic, aflatoxinas, mercurio, sulfitos no declarados, frutos de cáscara no declarados / fruits de closca.
