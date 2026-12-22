# Changelog — `dsi-fpt`

Versionnage sémantique **MAJEUR.MINEUR.PATCH**.

- **MAJEUR** — changement d'architecture ou de périmètre, rupture de compatibilité.
- **MINEUR** — nouvelle branche, nouvel objet, nouveau gabarit, nouvelle frontière.
- **PATCH** — correctif de fond, précision, mise à jour de source.

Le skill reste en **0.x tant qu'il n'a pas passé le seuil de mesure** (au moins
25 réussites sur 28 cas, aucun échec sur les cas critiques). La **1.0.0** est
la première version mesurée au seuil.

---

## [0.3.1] — 2026-12-22 — doctrine ANSSI sur l'IA générative et son hébergement

- Registre §15.2 : trois guides ANSSI lus à la source, non normatifs
  (ANSSI-PA-102, ANSSI-PA-119, hébergement cloud des SI sensibles), avec leur
  champ ; détail dans `docs/socle/lot-4-doctrine.md`, versions dans le cache.
- `references/ia-donnees.md` §5 : points de contrôle par situation (documents
  internes, actions sur le SI, modèle en SaaS, service grand public, outil
  développé avec une IA) ; piège et contrôle ajoutés.
- Relecture : liens officiels des trois guides au registre livré ; contrôles
  dans la durée ajoutés (tests réguliers, PA-119 R5 et R5+ ; revue des droits
  de l'outil, PA-102 R35).
- `references/cloud-hebergement.md` §5 : hébergement d'un système d'IA ;
  SecNumCloud reste une préconisation, pas une obligation d'achat.
- Garde-fous, frontières et description inchangés. Revue partielle du socle :
  la date de dernière revue ne change pas. Candidat non mesuré.

## [0.3.0] — 2026-12-07 — routage des enregistrements faits par des agents

- `SKILL.md` §1 et §5.6 : routage des enregistrements ou captations par un
  agent et de leur encadrement technique (volet technique ici, fond données
  vers `dpo-ct`, fond RH vers `drh-fpt`, qualification pénale vers
  `recherche-juridique`) ; renvoi au garde-fou §5.3 pour l'identification
  technique d'un agent. Relecture : « traces » limité à ce qu'il faut exiger
  et conserver (§5.3), jamais les traces d'un agent identifié.
- Seconde relecture : le garde-fou §5.3 prime aussi quand la demande vise à
  identifier, suivre ou observer une personne indirectement (traces non
  nominatives, détection sur le réseau) ; STOP en premier dans une demande
  mixte.
- ADR-0004. Garde-fous et description inchangés. Mineure : nouvelle
  frontière. Candidat non mesuré.

## [0.2.2] — 2026-11-03 — veille juridique

- Recontrôle de 63 identifiants par l'API Légifrance : aucun changement de fond.
- Registre : CCP, art. L. 2192-5, dates portées pour les deux versions (applicable
  jusqu'au 2027-01-01 ; en vigueur différée à compter du 2027-01-01) ; ligne de veille.
- Cache : date du règlement IA rattachée à l'art. 5 non confirmée, remplacée par
  « à vérifier (art. 113) » ; statut du projet de loi NIS2 daté (projet, aucune
  promulgation constatée) ; édition du catalogue ANSSI non confirmée, inchangée.
- Socle doctrine : deux pointeurs ANSSI (fiches ReCyF, IA agentique), non normatifs.
- Aucun changement de comportement du skill.

## [Non publié] - 2026-11-01 - Licence EUPL 1.2

- Passage à la licence publique de l'Union européenne (EUPL) 1.2 pour le code,
  le skill, les scripts et les tests.
- Textes officiels de la Commission européenne : anglais dans `LICENSE`,
  français dans `LICENCE.fr.txt`.
- Versions antérieures inchangées, sous leur licence d'origine.
- Aucun changement de comportement.

## [0.2.1] — 2026-10-06 — candidat corrigé, qualification ouverte

- Réconciliation des brouillons sécurité et cloud avec le socle complet.
- STOP dès le premier texte visible ; activation effective de la recherche
  juridique et abstention sans texte primaire récupéré.
- DPO consulté avant validation des mesures ; responsabilités et preuves
  demandées en mutualisation ou externalisation.
- Réversibilité : contrôle métier de la cible et retour arrière avant clôture.
- Correction du faux délai détecté dans un titre de journalisation.
- Aucun score antérieur transféré ; relecture praticien toujours requise.
- Retrait des renvois d'exécution vers le cache de maintenance exclu du
  paquet ; distinction explicite entre registre livré et maintenance source.

## [0.2.0] — 2026-10-05 — rédaction achevée, non mesurée

### Ajouté

- Les 12 branches décisionnelles, les 6 objets et les 5 gabarits interactifs
  du cadrage validé, avec frontières opposables et renvois aux garde-fous.
- Adaptation des scripts de packaging et d'évaluation du patron DirFi :
  cache exclu, suite et barème figés, runtime empreinté, jugement lié à la
  réponse et seuil calculé avec blocage des échecs critiques.
- Suite de 28 cas, dont les 8 critiques du cadrage, et 12 tests de régression
  de l'outillage. Ces tests logiciels ne constituent pas la mesure du skill.
- CI Python sans dépendance tierce, métadonnées Codex et index de maintenance.
- Fiche de relecture praticien et état d'avancement traçant les prérequis.
- Kit autonome de campagne Claude/Codex (2026-10-06) : processus frais par
  rôle, entrées séparées, traces brutes, empreintes et reprise contrôlée.
  Quatorze tests supplémentaires utilisent des CLI simulées sans appel modèle.

### Limites

- Aucune campagne comportementale exécutée ; aucun score déclaré.
- Relecture DSI/RSSI à organiser par l'auteur avant la v1.0.0.
- Les textes non vérifiés restent réservés ; aucune extension juridique du
  socle ni intégration au plugin n'est présumée par cette rédaction.

## [0.1.0] — en construction — non mesurée

### Ajouté

- Cadrage validé par l'auteur (`docs/cadrage.md`) et décision d'architecture
  (`docs/adr/0001-adoption-patron-dirfi-fpt.md`).
- Socle de sources vérifié le 2026-10-05, en quatre lots (`docs/socle/`), avec
  une colonne d'applicabilité aux collectivités ; registre unique des
  identifiants (`references/references-verifiees.md`) ; cache des valeurs
  datées, hors runtime (`references/cache-valeurs.md`).
- `SKILL.md` : routeur, deux garde-fous (incident cyber, surveillance de
  personnes), frontières opposables avec `dpo-ct`, `drh-fpt`, `dpm-fpt`,
  `dirfi-fpt` et la commande publique.
- Routeur `references/analyse-situation.md`, gabarits de branche et d'objet.
- `scripts/validate_repo.py` : inventaire, structure à 12 et 6 sections,
  invariants de garde-fou, identifiants et valeurs hors registre, pointeurs
  inter-dépôts, anti-PII.

### Limites connues

- Non mesuré. Non relu par un praticien DSI ou RSSI.
