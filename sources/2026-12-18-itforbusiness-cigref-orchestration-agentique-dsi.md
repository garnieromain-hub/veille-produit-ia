# IA agentique : les grandes DSI tentent de garder la main sur l'orchestration

**Référence** : Reynald Fléchaux, IT for Business, 17 décembre 2026, article (présentation du rapport du Cigref *Déploiement des IA agentiques à l'échelle*, avec les cas LVMH, Veolia, SNCF et InVivo), https://www.itforbusiness.fr/orchestration-agentique-dsi-cigref-111239

**Axe** : Transformation des entreprises (Portefeuille numérique)

## 1. L'idée clé
Face à SAP, Salesforce et Oracle, qui se servent de leurs agents pour étendre leur emprise sur le SI, les grandes DSI françaises du Cigref construisent leur propre couche d'orchestration transverse, découplée des modèles et des applications : les éditeurs y deviennent des fournisseurs d'agents spécialisés, pas les chefs d'orchestre. Cette couche ne supprime pas la dépendance, elle la déplace : il faut la mesurer, et ne passer à l'agentique que là où la complexité, le rapport gains-risques et la réversibilité le justifient.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [IT Social sur l'orchestration agentique](2026-11-20-itsocial-orchestration-agentique-dsi.md) (pile en couches, l'ouvert s'arrête aux couches basses, la console reste aux éditeurs), la fiche [CMA CGM et sa flotte d'agents](2026-12-15-lemagit-cma-cgm-flotte-agents.md) (gouvernance graduée, Fleet Agent Manager) et la fiche [Couqui, automatisation ou agent](2026-12-16-jdn-couqui-automatisation-vs-agent.md) (arbre de décision pour les PME).
- **La réponse des DSI, pas des éditeurs** : IT Social décrivait l'offre (Enclave, Agent 365, Falcon) et concluait que le plan de contrôle reste propriétaire ; ici, des DSI du CAC 40 construisent ce plan de contrôle elles-mêmes, et le rapport du Cigref en fait une doctrine collective.
- **Trois architectures concrètes** : LVMH à trois niveaux (personae, orchestrateurs, agents de tâche) avec un Agent Hub côté métiers et un Agent Registry côté exploitation ; Veolia avec une marketplace interne alimentée par 43 business units (94 000 inscrits, 40 000 actifs par jour) ; SNCF avec une AI Gateway qui mutualise la conformité derrière une API unique. CMA CGM était un cas isolé ; on a maintenant trois modèles à comparer.
- **Un score de lock-in** : une entreprise du groupe calcule la dépendance en intégrant coûts de migration technique, de réentraînement, de réorganisation et de formation. Le Cigref ajoute que MCP et A2A facilitent le découplage sans garantir la portabilité, et que « même Open Source », une plateforme recrée de la dépendance. C'est un outil de mesure là où les fiches précédentes ne faisaient que constater le verrouillage.
- **Trois filtres avant l'agentique (InVivo)** : complexité, rapport gains-risques, réversibilité, avec une supervision humaine obligatoire (« human-over-the-loop ») pour les actions difficiles à annuler. Couqui proposait un arbre comparable pour les PME ; ici, c'est un grand groupe qui l'applique, et la réversibilité devient un critère explicite.
- **Une distinction de maturité** : le Cigref sépare les cas d'usage industrialisés (supervision formelle, engagements de service) de ceux simplement intégrés à un processus, et note un décalage entre ambitions et capacités de gouvernance, alors que certains membres ont déjà plusieurs milliers d'agents en production.

## 3. Résumé
L'article part d'un rapport de force : SAP (Joule), Salesforce (Agentforce) et Oracle (agents de Fusion Applications) veulent étendre leur influence sur le SI grâce à l'agentique, alors que plusieurs grandes DSI préfèrent une couche d'orchestration transverse qu'elles pilotent. C'est la thèse du rapport du Cigref *Déploiement des IA agentiques à l'échelle*, piloté par Samir Hatim (Vinci) et Franck Le Moal (LVMH), qui décrit des environnements mutualisés, découplés des modèles et des applications métier. Premier cas, LVMH : des orchestrateurs associés à des profils d'utilisateurs gèrent planification, contexte, mémoire et routage, et appellent des agents spécialisés réutilisables (rendez-vous, stocks, rapprochement de factures) branchés de façon standard sur Salesforce, SAP ou ServiceNow ; trois piliers (données en temps réel, actions via API ou MCP, contrôle continu) et deux outils, l'Agent Hub et l'Agent Registry. Deuxième cas, Veolia : la plateforme d'IA générative de 2023 est devenue un environnement agentique commun, avec une marketplace pour découvrir les agents, demander des droits et copier des configurations ; objectifs : économies, visibilité sur les filiales et lutte contre la shadow AI. Troisième cas, la SNCF : une AI Gateway mutualise l'analyse préalable des modèles, la traçabilité et le suivi des consommations, ce qui permet aux petites équipes d'accéder à une IA industrialisée sans gros investissement. L'article tempère ensuite : la maturité reste naissante, et la couche transverse crée ses propres dépendances (LLM, connecteurs, plateforme d'orchestration, environnement d'exécution), d'où le score de lock-in. Il conclut sur les trois filtres d'InVivo avant de recourir à un agent.

## 4. Citations et noms
**Citations** :
- « Les plateformes, même Open Source, peuvent recréer une dépendance », rapport du Cigref.
- « Human-over-the-loop » : nom donné par InVivo à la supervision humaine minimale exigée pour les actions difficilement réversibles.

**Noms cités** :
- *Cigref* : association des grandes entreprises utilisatrices du numérique, auteur du rapport.
- *Samir Hatim (Vinci), Franck Le Moal (LVMH)* : DSI groupe qui ont piloté le rapport.
- *David Darmon (LVMH)* : architecte d'entreprise, décrit la connexion standard des agents aux outils métier.
- *Noémie Sayada (Veolia)* : responsable de la plateforme agentique et de l'accélérateur IA, donne les chiffres d'usage.
- *Alexandre Richard (SNCF)* : présente l'AI Gateway comme accès à une IA industrialisée pour les petites équipes.
- *InVivo* : groupe coopératif agricole, auteur des trois filtres.
- *SAP (Joule), Salesforce (Agentforce), Oracle (Fusion Applications), ServiceNow* : éditeurs dont les offres agentiques motivent la couche transverse.
- *MCP, A2A (Agent2Agent)* : protocoles ouverts qui facilitent le découplage sans garantir la portabilité.
- *Agent Hub, Agent Registry, AI Gateway* : outils internes de LVMH et de la SNCF.

## 5. Mots-clés
agents IA, gouvernance des agents, plateforme IA, dépendance fournisseur, mutualisation, réversibilité

## Lecture CPO
- **Implications** :
  - Traiter la plateforme agentique interne comme un produit, avec ses utilisateurs (métiers, filiales), sa vitrine (hub, marketplace) et ses métriques d'usage : le cas Veolia est un modèle de produit de plateforme.
  - Arbitrer au portefeuille la frontière entre agents fournis par les éditeurs et agents de tâche réutilisables : c'est un choix d'architecture qui engage la dépendance sur plusieurs années.
  - Introduire un score de dépendance (migration, réentraînement, réorganisation, formation) dans les business cases agentiques, comme on le ferait pour un ERP.
  - Reprendre les trois filtres d'InVivo comme grille de qualification des cas d'usage avant tout développement d'agent.
- **Fiabilité** : média IT spécialisé, sans intérêt commercial apparent ; rapport d'une association d'utilisateurs, donc vue des grands groupes, pas des éditeurs. Chiffres d'usage déclarés par les entreprises (Veolia) ; « plusieurs milliers d'agents en production » non attribué à une entreprise précise ; détail du score de lock-in non publié.
- **Maturité** : Tendance émergente : plusieurs grands groupes ont des plateformes en production, mais le Cigref lui-même constate l'écart entre ambitions et capacités de gouvernance.
- **Réutilisation** : présentation client DSI sur l'architecture agentique (orchestration interne contre agents d'éditeurs, avec les trois cas) ; article OCTO « la plateforme agentique comme produit interne » ; table ronde sur la dépendance, avec le score de lock-in et la citation du Cigref sur l'Open Source.
