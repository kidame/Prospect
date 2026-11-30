# Handover - Run controle - 2026-11-30 (lundi), sprint jour 7

## Resume
- Fiches a controler (vue "Machine - Mails V3", 0 SQL) : 7, toutes ZONE LARGE, mails a idee reecrits le 2026-11-28 (stock detail plat + reserve hors zone). 29 autres fiches de la vue deja au vert.
- Verdicts : 6 vert / 0 orange / 1 rouge.
- Rouge : fait non etaye dans le paragraphe idee (le mail attribue un materiau aux photos d'une page qui ne le dit pas ; le materiau n'est atteste que par un temoignage client). Correction proposee : partir du temoignage.
- 2 fiches portaient encore une section Controle de l'ancien mail V2 (orange perime) : remplacee.
- Verification : 1 a 2 pages par fiche (navigateur headless + curl), 0 DataForSEO, 0 Apify. Cout 0 CHF. Notion : 0 SQL, 1 vue, 7 lectures, 9 ecritures.

## Observations systeme
- Variete (skill writing) : sur le lot du 28.11, l'annonce "J'y verrais bien" revient 3 fois, dont 2 mails a deux carreleurs du meme canton (GE), et la famille "montrer un chantier en photos" revient 4 fois. Hors des 7 controles, non bloquant ; a surveiller, pas d'issue (un seul lot).
- 2 sites ont repondu 502 au premier passage navigateur puis 200 en curl : reessayer avant de conclure "controle incomplet".

## Prochain run
- Controler les reecritures et la correction de la fiche rouge produites par la run 1h.
