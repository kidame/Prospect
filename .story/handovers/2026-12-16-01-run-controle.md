# Handover - Run controle - 2026-12-16 (Europe/Zurich)

## Resume
- Ramassage via la vue "Machine - Mails V3" (0 SQL, 2 vues) : 18 fiches V3 Draft pret, 4 avec "Controle" vide.
- Fiches controlees : 4 (1 reprise zone avec site, 1 piste B sans site, 2 piste D formation x VD) -> 2 vert / 0 orange / 2 rouge.
- Rouge 1 (reprise, IDEE) : l'idee du mail existe deja sur la page citee (la page PAC liste deja une selection des realisations). Ecart du Portrait faux, alors que la page est en HTML servi (pas un cas Wix/script).
- Rouge 2 (piste D) : fait officiel sur-etendu, la liste des villes du formulaire de contact a ete prise pour les centres de la rentree datee (2 villes reelles sur 5 citees).
- Verts : 1 sans site (detail = fiche local.ch), 1 piste D (dates futures precises verifiees, idee absente du site).
- Piste D : 2 controlees cette nuit, 1 vert, 1 rouge. Pilote actif jusqu'au 25.12.
- Champ "Controle" verifie rempli sur les 4 fiches (relecture de la vue, ISS-023 OK).
- Ancienne section "## Controle" V2 de la reprise remplacee, pas empilee.
- File "Mails V3" : 3 rouges ISS-021 toujours en attente de decision Thomas.
- Cout : 0 DataForSEO, 0 Apify. Sites ouverts : 3 (curl), 1 via WebFetch (proxy coupe en curl).

## Observations systeme
- Deux rouges de "fait/ecart non verifie sur la page" la meme nuit, mais de nature differente : pas encore un pattern, pas d'issue. A surveiller : si une idee repose encore sur une absence fausse sur une page HTML servie, ouvrir une issue (pendant de ISS-019).

## Prochain run
- Controler les reecritures de la reprise (2 rouges de cette nuit) et la production du 17.12.
