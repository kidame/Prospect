# Piste D — signaux commerciaux (pilote Suisse romande)

Activation : ACTIVE
Fenêtre du pilote (Europe/Zurich) : du 2026-12-12 au 2026-12-25 inclus.
Hors de cette fenêtre, interpréter ACTIVE comme INACTIVE dans toutes les étapes.
Ne pas prolonger sans validation. Sur un run tardif après la fenêtre, ne pas
rattraper des recherches ou dépôts D non exécutés.

Ce fichier régit seulement les fiches dont le champ Segment commence exactement par
`signal commercial x `. Ne jamais classifier une ancienne fiche par déduction.
Une valeur d'activation absente, illisible ou autre que ACTIVE suspend la piste D :
pas de recherche D, de nouvelle fiche, de correction, de contrôle ni de nouveau
dépôt de mail 1 D. Ne modifie ni ne supprime de fiche ni de brouillon pour désactiver
D. Le constat des envois, réponses, retours et le cycle normal des mails déjà
envoyés restent valables. La Thaïlande et la 3D ne sont pas concernées.

## Recherche quotidienne supplémentaire

- Passe à D après les travaux historiques de recherche, de reprise, de Zone Large
  et les réponses chaudes. Même passage Claude, même espace Contacts, mêmes
  horaires. Le stock historique de 20 ne bloque pas D et les fiches D ne comptent
  dans aucun des seuils, rotations ou quotas de reprise A/B/C et Zone Large.
- En pilote actif : viser huit à dix entreprises examinées si les sources sont
  suffisantes (maximum dix), en retenir zéro à trois par nuit. Ne pas compléter la
  liste artificiellement. Budget additionnel Apify/DataForSEO : zéro. Pas de nouveau connecteur.
  Utiliser les sources web gratuites disponibles dans la routine. Si le temps,
  la source, le contrôle anti-doublon ou la couverture Notion manque, arrêter D
  sans retarder l'historique. Noter le blocage, distinct de « 0 qualifié ».
- Priorité Romandie francophone, proximité en cas d'égalité. E-commerce spécialisé,
  distribution et équipement B2B, design et showrooms, organismes de formation
  qui ouvrent des inscriptions. Ces secteurs sont des graines, pas une permission.
  Garder toutes les exclusions et exigences nominatives de CLAUDE.md. Ne pas
  transformer une ouverture en demande explicite ni présumer un budget. Pour un
  groupe, viser une seule fois l'entité qui pilote réellement le site ou l'offre.
- Demande de prestataire ouverte et freelance explicitement admis : mention
  séparée dans le récap avec URL, date limite si publiée et canal officiel.
  Pas de fiche D, de brouillon de prospection ni de candidature automatique pour
  ce type. Un poste salarié seul ne constitue jamais un signal D.
- Retenir seulement avec (1) un lancement/une gamme/un point de vente/une
  inscription en cours, documenté par une annonce primaire datée de 90 jours
  au plus, ou une date future précise confirmée, (2) une page actuelle qui montre
  la prestation et un parcours commercial vérifiable, (3) une recherche
  plausible liée à achat, devis, inscription ou rendez-vous, (4) une adresse pro publiée et
  reliée à l'activité. « Nouveau » sans date vérifiable, site vieilli seul,
  référencement supposé mauvais et calendrier fini sont insuffisants. Si la date
  a changé, retenir la source officielle la plus récente ou écarter si conflit.
- Avant toute fiche : dédupliquer entreprise, enseigne/groupe si même décideur,
  domaine, email, UID / Place ID si disponibles, y compris dans les Envoyés,
  Brouillons et les refus ou retours connus. Inclure les envois manuels et le lot
  historique du jour. Grouper les identités dans le contrôle Notion existant
  si possible ; jamais une requête SQL de plus par candidat ni dépasser le quota
  du run. Si le résultat est tronqué, incomplet ou non vérifiable, ne crée pas
  de fiche D. Ne deviner ni Place ID, ni email, ni volume de recherche.
- Les non retenus et exclus restent dans le récap agrégé, pas de fiche Ancien D
  créée. Aucun mail générique quand il manque une preuve.

## Fiche et mail 1

Champ Segment : `signal commercial x <secteur> x <canton>` (champ texte existant).
Appliquer les statuts et champs existants de Contacts, sans nouvelle propriété ni
option. Hors zone historique, ajouter aussi la mention `ZONE LARGE` aux Notes
pour conserver la protection du cycle de relance ; D reste hors des compteurs et
quotas Zone Large historiques. Utiliser seulement une valeur existante d'Offre
KUMO adaptée, sinon laisser vide. Ne pas renseigner de métrique non mesurée.
Conserver les marqueurs `REDACTION V3` et `IDEE : <angle bref>`. Jamais
`MAIL SIMPLE` pour D. Dans `## Diagnostic` et son bloc `### Portrait et idees`,
noter la source du déclencheur avec date, la page et le parcours observé, la
recherche plausible, l'action (achat/devis/inscription/RDV) et la source de l'adresse.
Noter les preuves de dédoublonnage dans le compte rendu, sans données personnelles
dans le dépôt. Écrire le mail dans `## Email (brouillon)` puis cocher Draft pret.
Laisser Controle vide jusqu'au passage indépendant. Aucun dépôt depuis la recherche.

Le premier mail D garde Bonjour neutre, présentation, services (variante Zone
Large si le marqueur existe), porte unique et signature canonique. Son paragraphe
propre relie le fait officiel à une piste de visibilité Google et à une action
commerciale. Il ne prétend pas connaître leur classement, leur manque de trafic,
leurs ventes, leur budget ou l'urgence. Pas de prix, concurrent, rendez-vous
sollicité ni chiffre ; le rendez-vous comme action de leur propre client est permis.
Pas de changement aux relances.

## Mesure et arrêt

Dans les récapitulatifs existants, distinguer D : exécutée/bloquée, candidats lus,
retenus, dédoublonnés, rejetés, en contrôle, verts, déposés et envois réels constatés.
Ne pas confondre zéro qualifié avec un blocage. Suivre réponses intéressées,
rendez-vous, devis et signatures sur les premiers mails réellement envoyés par
Thomas, à fenêtre de réponse égale. Faire un bilan après deux semaines ; ne pas
déduire de taux fiable si peu d'envois ont mûri. Désactiver en remettant Activation
à INACTIVE ; ni suppression ni relance nouvelle pour un mail 1 D non envoyé.
