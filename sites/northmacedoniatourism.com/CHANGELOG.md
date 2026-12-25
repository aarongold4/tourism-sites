# northmacedoniatourism.com changelog

Fact fixes to the compiled app (`app/assets/index-*.js`) are exact single-occurrence string replacements (CLAUDE.md rule 3).

## 2026-12-24 — weekly audit

- **Struga Poetry Evenings dates (4 strings)** — the 2026 (65th) edition ran 24–29 June, not in late August as the site said. On /destinations/struga: "held each late August since the early 1960s" → "held every summer since the early 1960s (traditionally late August; the 2026 edition ran 24–29 June)", and FAQ "a late-August international festival running since the early 1960s" → "a summer international festival running since the early 1960s (traditionally late August; 24–29 June in 2026)". On /things-to-do/festivals: heading "Struga Poetry Evenings — late August" → "Struga Poetry Evenings — summer (late June in 2026)". On /north-macedonia-travel-guide: "Struga Poetry Evenings (late August)" → "(traditionally late August; late June in 2026)". Sources: https://svp.org.mk/en/program/programme-of-the-65th-struga-poetry-evenings-2026 (official programme, 24–29 June 2026), https://pretsedatel.mk/en/svp2026_24062026-2/ (President's opening address, 24 June 2026); earlier late-August editions: https://mia.mk/story/2025-struga-poetry-evenings-opens (21 Aug 2025)

## 2026-12-17 — weekly audit

- **Samuel's Fortress admission (4 strings)** — "120 MKD" → "150 MKD" for foreign visitors, on /ohrid/samuel-fortress (intro "entrance fee of about 120 MKD" and FAQ "Around 120 MKD (roughly €2–3) for foreign visitors"), /ohrid ("Samuel's Fortress ~120 MKD (€2–3)") and /itineraries/3-days ("Samuel's Fortress (~120 MKD, the view…"). 120 MKD is the price for Macedonian citizens; foreign visitors pay 150 MKD. €2–3 range left unchanged (150 MKD ≈ €2.45). Sources: https://muzejohrid.mk/ (NI Institute and Museum Ohrid tariff: domestic 120 den, foreign 150 den; accessed 2026-12-17), https://macedoniaguidebook.com/attractions/samuels-fortress-ohrid/ (Sep 2026: 150 MKD)

## 2026-12-10 — affiliate-readiness additions (approved by the site owner)
- /affiliate-disclosure and /contact: added fuller sections via site.json `append` (how affiliate links and tracking cookies work, what commissions don't buy, advertising; what to write about, what we can't help with, privacy). The page was 87 words and the contact page 129. No change to the app bundle. Site contact stays hello@northmacedoniatourism.com.

## 2026-12-03 — weekly audit

- **/culture/mother-teresa** — "Opened in 2010 on Macedonia Street" → "Opened in 2009 on Macedonia Street". The Memorial House opened on 30 January 2009. Sources: https://balkaninsight.com/2009/01/30/macedonia-opens-mother-teresa-house/ (via https://en.wikipedia.org/wiki/Memorial_House_of_Mother_Teresa), https://www.euronews.com/travel/2015/12/07/skopje-remembers-mother-teresa
- **Skopje–Ohrid bus fare and frequency (12 strings)** — "€8–14" → "€14–16" and "16–20 / up to 20 / 16–18 departures daily" → "around 10 (direct) departures daily", on /ohrid (hub stat, getting-there paragraph, FAQ), /north-macedonia-travel-guide, /plan, /plan/getting-around, /plan/costs-budget, /itineraries and /itineraries/3-days. Now consistent with the site's own /plan/skopje-to-ohrid page (Galeb 950 MKD ≈ €15, Classic ≈ €16; 10 scheduled direct departures). Sources: https://www.obilet.com/en/bus-ticket/skopje-ohrid, https://macedoniaguidebook.com/transport/how-to-get-to-ohrid-from-skopje/ (Sep 2026: 850–980 MKD, ~9–10 departures 06:30–19:30), https://travelcoolplaces.com/skopje-to-ohrid/ (Nov 2026)
