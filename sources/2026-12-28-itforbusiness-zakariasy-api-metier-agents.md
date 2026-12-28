# Ketty Zakariasy (SO-API Consulting) : « L'avantage des API, c'est qu'elles ne vont pas mentir »

**Référence** : Laurent Delattre, IT for Business, 25 décembre 2026, entretien (enregistré sur le plateau d'IT for Business au salon FOST 2026, début décembre), https://www.itforbusiness.fr/ketty-zakariasy-so-api-api-metier-agents-ia-111504

**Axe** : IA appliquée au produit (Portefeuille numérique)

## 1. L'idée clé
Les agents IA ne passeront pas à l'échelle sans un accès fiable aux données et aux règles métier du système d'information. Or la plupart des API existantes sont conçues « IT for IT » : il faut les repenser du point de vue des métiers et sortir des écrans les règles qui y sont enfouies pour rendre le SI « AI-ready ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [ERP sans écran](2026-12-25-informatiquenews-derouet-erp-sans-ecran-agents.md) (les éditeurs exposent leurs fonctions aux agents via MCP et gardent leurs règles), la fiche [Talbot, vibe coding et décisions cachées](2026-10-16-talbot-vibe-coding-decisions-cachees.md) et le discours dominant, qui présente les protocoles (MCP) comme la clé de l'accès des agents au SI.
- **Le problème est la conception, pas le protocole** : des API existent déjà, mais conçues au fil des projets techniques, sans les métiers. Là où la fiche ERP décrit des éditeurs qui ont déjà un moteur de règles, ici c'est le SI maison qui doit le reconstruire.
- **Les règles métier vivent dans les écrans** : par exemple dans les étapes d'un onboarding. Les faire reproduire par des agents serait coûteux et opaque ; il faut les rapatrier dans des API métier.
- **Le nommage comme acte métier** : chaque nom de champ est validé avec un interlocuteur métier, car un « customer ID » peut ne rien dire à un gestionnaire.
- **Une répartition du temps assumée** : environ 60 % de conception et 30 % de développement dans son équipe, le développement se faisant sans IA ; et un client qui utilise déjà des agents pour concevoir les API avec les métiers.

## 3. Résumé
L'entretien part d'un constat : les entreprises ont beaucoup d'API, mais conçues « IT for IT », au fil des projets techniques et sans les métiers ; Ketty Zakariasy reconnaît en avoir conçu elle-même. L'arrivée des agents pousse les métiers à s'y intéresser, car un agent ne peut rien faire sans accès aux données. Premier levier, le nommage : elle valide désormais chaque champ avec un métier. Elle décrit ensuite un projet bancaire qui unifie l'environnement des gestionnaires de clientèle grâce à des API transverses, exposant des données fraîches et fiables ; les API limitent selon elle le risque d'hallucination, car elles renvoient la donnée telle qu'elle est. Historiquement, les règles métier vivaient dans les écrans ; les sortir dans des API métier rend le SI exploitable par les agents. Le coût réel est la conception : les informaticiens doivent se concentrer sur la complexité technique, avec un spécialiste fonctionnel qui traduit le besoin. Sur le vibe coding, elle propose de l'étendre à la conception des API plutôt que de le combattre : un client a mis en place des agents qui travaillent le design avec les métiers. Elle admet un risque économique (moins de personnes sur ces sujets) mais y voit un moyen d'offrir une expertise à des métiers qui ne peuvent pas financer plusieurs designers. L'auteur conclut : les DSI qui formaliseront leurs règles métier avec les métiers sauront ce que les agents peuvent faire, les autres le découvriront en production.

## 4. Citations et noms
**Citations** :
- « L'avantage des API, c'est qu'elles ne vont pas mentir », Ketty Zakariasy
- « Le vrai problème, c'est que la plupart des API… sont des API IT for IT », Ketty Zakariasy
- « Si j'utilise un "customer ID" qui ne veut rien dire pour lui, mon API ne fonctionnera pas pour son usage. », Ketty Zakariasy

**Noms cités** :
- *Ketty Zakariasy* : cofondatrice et consultante principale de SO-API Consulting, interviewée.
- *Laurent Delattre* : journaliste, auteur de l'entretien et de sa conclusion.
- *FOST 2026* : salon où l'entretien a été enregistré.
- *Vibe coding* : pratique qu'elle propose d'étendre à la conception d'API.

## 5. Mots-clés
agents IA, interopérabilité, règles métier, conception d'api, vibe coding

## Lecture CPO
- **Implications** :
  - Traiter les API internes comme des produits conçus avec les métiers (nommage, règles, fraîcheur des données), condition pour que les agents de l'entreprise soient utiles.
  - Cartographier dans le portefeuille les règles métier enfouies dans les interfaces : ce sont elles qui bloqueront ou fausseront les agents.
  - Prévoir un rôle fonctionnel (PO, analyste) dans les équipes API, la conception pesant plus que le développement.
  - Tester des agents de conception d'API avec les métiers, comme le client cité, plutôt que de laisser le vibe coding contourner le SI.
- **Fiabilité** : consultante qui vend précisément ce conseil en conception d'API, entretien sans données externes ; les seuls chiffres sont la répartition de temps de son équipe. Exemple bancaire non nommé.
- **Maturité** : Tendance émergente : le besoin de données et de règles accessibles aux agents est largement reconnu, mais la refonte des API autour des métiers reste un chantier à démarrer pour la plupart des DSI.
- **Réutilisation** : article OCTO sur « l'API métier comme produit, préalable aux agents » ; présentation client DSI sur la préparation du SI aux agents ; post LinkedIn à partir de la citation sur le « customer ID ».
