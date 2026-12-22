# Journal des cas — `dsi-fpt`

> Matière première de l'amélioration du skill. Une entrée par cas significatif :
> lacune constatée, erreur produite, cas nouveau non couvert, écrit récurrent à
> modéliser.
>
> **Règle stricte — aucune donnée nominative, aucun secret, aucun détail
> d'architecture réelle.** Ni agent, ni élu, ni usager, ni nom de collectivité,
> ni prestataire identifiable, ni adresse, ni plan de réseau, ni configuration.
> Anonymiser à l'écriture, pas après.
>
> Les entrées traitées remontent vers `CHANGELOG.md` à la montée de version.

## Format d'une entrée

```
### AAAA-MM-JJ — [titre court]

- **Type** : lacune | erreur | cas nouveau | écrit récurrent
- **Branche** : [fichier de references/ ou objets/ concerné]
- **Contexte (anonymisé)** : [situation, sans aucun élément identifiant]
- **Constat** : [ce que le skill a fait, ou n'a pas su faire]
- **Action proposée** : [modification envisagée, et où]
- **Statut** : à traiter | intégré vX.Y.Z
```

---

## Entrées

### 2026-12-22 — Outil hébergé avec IA : doctrine ANSSI absente

- **Type** : lacune
- **Branche** : `references/ia-donnees.md`, `references/cloud-hebergement.md`
- **Contexte (anonymisé)** : question sur la prise en compte des préconisations
  de l'ANSSI pour des outils hébergés ou intégrant de l'IA.
- **Constat** : aucun guide ANSSI sur l'IA générative n'était cité ; rien sur le
  modèle appelé en SaaS par un outil hébergé en interne.
- **Action proposée** : trois guides au registre avec leur champ, points de
  contrôle par situation, sans créer d'obligation pour les collectivités.
- **Statut** : intégré v0.3.1 ; non mesuré. Restent à lire : la fiche ANSSI sur
  l'IA agentique et l'état de la transposition de NIS2.

### 2026-12-07 — Agent qui enregistre ou filme : aucun skill ne s'activait

- **Type** : lacune
- **Branche** : `SKILL.md` §1, §5.6 (garde-fou §5.3 inchangé)
- **Contexte (anonymisé)** : une direction soupçonne un agent d'enregistrer des
  collègues avec un objet connecté et veut encadrer ces usages.
- **Constat** : le garde-fou ne visait que la surveillance par l'employeur ;
  aucun routage pour l'agent qui enregistre ni pour l'encadrement technique.
- **Action proposée** : routage seul vers `dpo-ct`, `drh-fpt` et
  `recherche-juridique`, volet technique conservé.
- **Statut** : intégré v0.3.0 (ADR-0004) ; non mesuré.

### 2026-11-03 — Veille juridique mensuelle

- **Type** : lacune
- **Branche** : registre des références et cache des valeurs
- **Contexte (anonymisé)** : contrôle périodique des sources après un mois.
- **Constat** : dates de version du CCP, art. L. 2192-5, non portées au registre ;
  date du règlement IA attribuée à l'art. 5 sans confirmation à la source ;
  statut du projet NIS2 non daté.
- **Action proposée** : dater, retirer l'affirmation non confirmée, relire
  l'art. 113 sur EUR-Lex (non rendu par l'outil) et l'édition du catalogue ANSSI.
- **Statut** : intégré v0.2.2 ; art. 113 et catalogue encore à confirmer.

### 2026-10-06 — Portage de la campagne vers le poste de mesure

- **Type** : lacune
- **Branche** : outillage de mesure
- **Contexte (anonymisé)** : CLI connectée mais bloquée avant appel modèle
  dans l'environnement de préparation ; mesure locale demandée.
- **Constat** : un kit doit préserver les entrées séparées, figer le runtime
  et permettre la reprise sans mélanger modèles ou preuves.
- **Action proposée** : exporter un kit Claude/Codex avec lanceur séquentiel,
  traces brutes et preuves contrôlées ; documenter les limites d'isolation.
- **Statut** : intégré à l'outillage v0.2.0 ; aucune mesure réelle exécutée.

### 2026-10-05 — Reprise de rédaction et séparation des preuves

- **Type** : lacune
- **Branche** : ensemble du skill et outillage de mesure
- **Contexte (anonymisé)** : rédaction interrompue après le routeur ; aucun
  contenu métier complet ni campagne de mesure disponible.
- **Constat** : un dossier préparé ou un score logiciel ne doit pas être
  présenté comme mesure comportementale ; le titre de version seul ne
  rattache pas la preuve aux branches effectivement lues.
- **Action proposée** : achever les fichiers du cadrage, empreinter le runtime,
  figer le barème et relier chaque jugement à sa réponse ; séparer seuil,
  relecture praticien et publication.
- **Statut** : intégré v0.2.0 ; mesure et revue encore à conduire.

### 2026-10-05 — Création du skill

- **Type** : cas nouveau
- **Branche** : ensemble du skill
- **Contexte (anonymisé)** : la famille `collectivite-territoriale` n'avait
  aucun skill pour la mise en œuvre technique du SI ; `dpo-ct` renvoyait déjà
  vers un « futur skill DSI ».
- **Constat** : risque principal identifié au cadrage, importer comme
  obligations des collectivités des textes et doctrines qui visent l'État.
- **Action proposée** : colonne d'applicabilité dans le socle, réflexe
  « applicabilité d'abord », cas de test critique dédié.
- **Statut** : intégré v0.1.0
