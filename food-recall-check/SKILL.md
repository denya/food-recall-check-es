---
name: food-recall-check
description: Checks the official food-safety alerts published in Spain and Catalonia (AESAN, ACSA, EU RASFF) against what the user and their household actually buy, using receipts, order history, emails, photos or a simple list. Sorts each hit into BOUGHT (same brand and product, do not eat), CLOSE (same brand or a similar product, be careful) or CLEAN WEEK. Use for a weekly food recall or food alert check, when the user asks whether something they bought was recalled, or when setting up a recurring Friday check.
license: MIT
compatibility: Needs web access to read public alert pages. Works in any assistant that supports Agent Skills (SKILL.md).
metadata:
  version: "1.0.0"
  region: "Spain / Catalonia"
---

# Food recall check (Spain and Catalonia)

Every week, compare the official food alerts with what this household buys, and tell the user plainly if anything they have at home, or in an order on the way, has been recalled.

This skill only reads. It never contacts a store, cancels an order, posts anything or sends messages to anyone except the user.

## 1. Schedule

- Recommend **once a week, Friday morning** (Europe/Madrid), as a scheduled task or routine in the assistant.
- Each run covers alerts published or updated **since the previous run**, plus a 2-day overlap so late updates are not missed. On the first run, cover the last 30 days.
- Alerts are often **extended** later ("Ampliación de información", "Ampliació de l'alerta") with more lots, brands or dates. Treat an extension as new and re-check it.
- If the assistant cannot schedule tasks, tell the user they can ask for the check whenever they like ("check food alerts").

## 2. Sources

Read the official sources first. News articles are only a pointer; always confirm on the official page.

| Source | Where | Notes |
|---|---|---|
| AESAN (Spain) | https://www.aesan.gob.es/alertas/ and the full list https://www.aesan.gob.es/alertas/alertas-alimentarias | Alert pages look like https://www.aesan.gob.es/alertas/2026_90. Three groups: *interés para toda la población*, *alergias, intolerancias*, *complementos alimenticios*. |
| ACSA (Catalonia) | https://acsa.gencat.cat/ca/actualitat/alertes | The list loads with JavaScript. The JSON behind it is https://acsa.gencat.cat/content/acsa/ca/actualitat/alertes/jcr:content/root/container/container/automatic_content_li.data.json (title, path, publishDate, tags). Tags: *interès general*, *al·lèrgies i intoleràncies*, *complements alimentaris*. |
| EU RASFF | https://webgate.ec.europa.eu/rasff-window/screen/search | A JavaScript app. Use it as a backup or to confirm, and keep only notifications that concern Spain (origin, distribution or notifying country) and food sold to consumers. |

More detail, including how to read each page and the ES/CA keywords, is in [references/sources.md](references/sources.md).

If a source cannot be read (blocked, down, layout changed), say so in the report instead of pretending the week was clean. Search the web for the agency name plus "alerta" / "alerta alimentària" and the current month as a fallback, and confirm on an official page.

## 3. Know what the user buys

Use whatever purchase data the user has. Ask for it only if you cannot find any:

1. Receipt emails from supermarkets or delivery apps in the user's mailbox.
2. Photos, PDFs or CSVs of receipts the user shares or keeps in a folder or drive.
3. Supermarket order history or pending orders (for example Mercadona, Ametller Origen, Carrefour, bonÀrea, Dia, Lidl, Alcampo, Consum, Glovo and similar), if the assistant has access.
4. A simple list the user keeps.

Rules:
- Look back about **60 days** of purchases, because recalled products can sit in the fridge or cupboard for weeks. Always include **pending or undelivered orders**.
- Build a private list of purchases: date, store, product text as printed, brand if known, quantity. Keep lot and best-before date when the receipt or package shows them.
- Keep this list only where the assistant stores the user's own data. Never put it in a public place.
- If there is **no data at all**, ask once: "What do you usually buy, and at which stores? Brands help." Save the answer (assistant memory or a private file) and reuse it. Mention that receipt-based checks are more accurate.
- Note allergies or intolerances the user has mentioned. For them, also check the allergy alerts (*alergias / al·lèrgies*). Otherwise mention allergy alerts only in one line at the end.

## 4. Read each alert

For every alert in the window, extract:

- **Reference and date** (for example Ref. ES2026/747, 16/12/2026) and the official URL.
- **Hazard** (bacteria, toxin, foreign body, undeclared allergen, chemical).
- **Brands** and **product names**, with every spelling and language variant shown (Spanish, Catalan, English).
- **Lots** (*lote*, *lot*, *L*) and **best-before / use-by range** (*fecha de consumo preferente*, *fecha de caducidad*, *data de consum preferent*, *data de caducitat*).
- **Presentation** (*precortado*, *loncha*, *bandeja*, *envase*) and **where it was sold**, if stated.
- **Official advice** (*no consumir*, *abstenerse de consumir*, *devolver al punto de venta*, *abstenir-se de consumir-lo*).
- Look at the **package photos** on the alert page when the brand or product is unclear.

## 5. Match alerts to purchases

Compare normalized text: lowercase, no accents, ignore pack size and punctuation. Receipt lines are often abbreviated, so match on brand plus key product words.

| Result | When |
|---|---|
| **BOUGHT** | The purchase is the **same brand and same product** as in the alert, or it is in a **pending order**. Also BOUGHT when the product type and store match and the brand is a **store own brand** named in the alert. |
| **CLOSE** | The **same brand but a different product**, or the **same product type from a store the user shops at** where the brand on the receipt is unknown, or a product that could be the same item under another name. |
| **CLEAN** | No plausible link. |

Lot and date rules:
- If the alert limits the recall to certain **lots** or a **best-before range**, and the user's package or receipt shows a lot or date **outside** that range, downgrade BOUGHT to CLOSE and say why.
- If the lot or date is unknown, keep BOUGHT and tell the user to check the lot and date on the package.
- If the product was bought **before** the affected production window could plausibly reach it, or the best-before date has long passed and it was clearly eaten, mention it briefly as past, not as an alarm.
- A **different brand** of the same product type is CLEAN, unless the alert says the problem affects a producer that supplies several brands. Say so if the alert mentions it.
- Do not guess. If you cannot tell whether two products are the same, report CLOSE and explain what to check.

Full matching guide with examples: [references/matching.md](references/matching.md).

## 6. Report

Write in the **user's language** (Spanish, Catalan, English or whatever they use). Keep it short. Templates are in [references/matching.md](references/matching.md).

- **BOUGHT**: be blunt and put it first. Name the product, brand, store and purchase date, the hazard, what to do (do not eat it, check lot and best-before date, return it to the store or cancel or refuse the delivery), and the official link.
- **CLOSE**: one line per item: what is close, why, what to check, and a safe alternative (another brand of the same product not named in the alert).
- **CLEAN WEEK**: one short line saying no alert this week matches their purchases, and which sources were checked.

If a source failed, add one line saying which one.

## 7. Disclaimer

End any report that contains a BOUGHT or CLOSE item with a short note: this check is automatic and based on public alerts; the official alert and the store are the authority; if someone ate a recalled product and feels unwell, contact a doctor or call 112.

Never invent alerts, brands, lots or links. Quote the official page.
