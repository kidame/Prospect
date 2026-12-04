# Handover - Run controle - 2026-12-04 (Europe/Zurich)

## Resume
- Ramassage via la vue "Machine - Mails V3" (0 SQL, quota epargne) : 36 fiches, 5 avec champ Controle vide, toutes "Lead froid" + REDACTION V3 du 2026-12-04.
- 5 fiches controlees : 2 vert / 0 orange / 3 rouge.
  - Vert : 1 sans site ZONE LARGE (VS) + 1 reprise hors zone (FR) : 7 controles OK, faits verifies (fiche Google / accueil du site), idee absente du site.
  - Rouge "A trancher" : 3 reprises hors zone a contenu conforme (faits et idees verifies sur les sites, blocs mot pour mot, accents, signature 078 930 81 00) mais bloquees par l'alerte "Email a confirmer" de l'asterisque search.ch (ISS-021) : decision de Thomas, rien a corriger cote recherche.
- Methode ISS-023 appliquee : champ pose seul (update_properties, synchrone) puis section ; relecture de la vue : 36/36 champs non vides.
- 4 anciennes sections "## Controle" (mails V2 perimes) remplacees, pas empilees.
- Cout : 0 DataForSEO, 0 Apify ; 1 rendu Playwright (carte image). Notion : 0 SQL, 2 lectures de vue.

## Defaut dominant
- Asterisque annuaire vs email publie sur le site : regle non tranchee, 3 mails sur 5 bloques (ISS-021 mise a jour, cote controle C6 non prevu).
- Sections Controle perimees laissees par la reprise (ISS-017 mise a jour).

## Prochain run
- Controler les fiches du run 1h du 05.12 ; si Thomas tranche ISS-021, les 3 rouges peuvent passer au vert apres retrait de l'alerte.
