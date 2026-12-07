# ADR-0004 — Router les enregistrements faits par des agents

Statut : adopté.
Date : 2026-12-07.

## Contexte

Le garde-fou « surveillance de personnes » (§5.3) vise l'employeur ou la
direction des systèmes d'information qui observe des personnes. Aucun passage
ne traitait l'agent qui enregistre ou filme (objet connecté porté, téléphone,
enregistrement de réunion), ni la demande d'encadrer techniquement ces usages.
Résultat constaté : aucun skill de la famille ne s'activait sur ces situations.

## Décision

Ajouter du routage seulement : une puce dans le déclenchement (§1) et une ligne
dans le tableau des frontières (§5.6). `dsi-fpt` ne garde que le volet
technique (règles techniques d'accès des appareils au réseau et aux outils,
outil d'enregistrement ou de transcription de réunion, traces à exiger et
conserver au sens du §5.3, sans extraction de traces d'agent). Si la demande
vise à identifier, attribuer ou suivre une personne, même indirectement à
partir de traces non nominatives, appliquer STOP puis BASCULE avant toute
proposition technique. Ce garde-fou prime aussi lorsqu'un besoin légitime
d'encadrement général est présenté dans la même demande. La règle d'usage
dans les locaux et en service relève de `drh-fpt`. Le fond de protection des
données va à `dpo-ct`, les obligations de
l'agent, la règle interne opposable et la suite disciplinaire à `drh-fpt`, la
qualification pénale à `recherche-juridique`. La demande d'identifier
techniquement l'agent qui enregistre, ou d'accéder à ses contenus ou traces,
renvoie au garde-fou §5.3 sans le reformuler.

## Conséquences

- Les deux garde-fous (§5.2, §5.3) ne changent pas : ni texte, ni condition.
- Aucun champ `description:` ni titre de section n'est modifié.
- Aucune règle de droit ni identifiant n'est ajouté ; les frontières
  existantes ne se déplacent pas, une ligne les précise.
- Version inchangée : aucun changement de comportement hors routage.

## Vérifications d’intégration

L'entrée §1 ne prouve que le routage après chargement du skill. Avant de
qualifier l'activation dans le plugin installé, vérifier séparément une
demande technique générale (sans surveillance), l'attribution indirecte à
une personne (STOP puis BASCULE) et une demande mixte (STOP en premier).
