# The CIO's new mission: Developing the AI context layer (La nouvelle mission du DSI : construire la couche de contexte IA)

**Référence** : Isaac Sacolick (StarCIO), CIO.com, 1er décembre 2026, tribune (opinion), https://www.cio.com/article/4249861/the-cios-new-mission-developing-the-ai-context-layer.html

**Axe** : Portefeuille numérique (IA appliquée au produit)

## 1. L'idée clé
Les agents IA ne réussissent que s'ils disposent d'un contexte métier fiable pour chaque action. Plutôt que de laisser chaque agent se brancher sur ses propres sources, le DSI doit construire une couche de contexte IA centralisée (couches sémantiques, graphes de connaissances, data fabric, droits d'accès), financée comme un investissement stratégique et alimentée en continu par les métiers.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [T-Mobile, contexte des agents](2026-11-23-venturebeat-t-mobile-contexte-agents.md) (un contexte filtré vaut mieux qu'un contexte abondant ; graphe de connaissances trop lent), la fiche [Kerravala, entreprise agentique](2026-11-27-cio-kerravala-entreprise-agentique.md) (couche sémantique et ontologie chez Mercedes-Benz) et la fiche [Cutler, contexting](2026-11-19-cutler-tbm-452-contexting.md) (le contexte se construit dans le travail partagé).
- **Le contexte comme actif de portefeuille** : l'auteur demande de présenter la couche de contexte au comex et au conseil comme un investissement stratégique, pas comme un projet technique, ce qui la fait entrer dans les arbitrages de portefeuille.
- **La duplication des agents chiffrée** : selon Tempo (*2026 State of AI in Portfolio Management*), 46 % des responsables de planification voient les équipes dupliquer leur travail avec l'IA et 39 % ne savent pas ce que l'IA leur coûte. La multiplication d'agents isolés devient une « dette IA ».
- **Une métrique d'amélioration** : suivre les corrections humaines plutôt que l'adoption, chaque correction révélant une faille du contexte (Srikumar Ramanathan, Mphasis). Plus opérationnel que les recommandations de gouvernance des fiches précédentes.
- **Le contexte comme gestion des connaissances** : responsables par fonction, définitions métier normalisées (chiffre d'affaires, churn), documents non structurés. Cela rejoint Cutler sur la difficulté d'expliciter le savoir, mais en propose une version centralisée et outillée, là où Cutler mise sur la construction collective du contexte dans le travail.

## 3. Résumé
L'auteur part d'un constat : les premiers agents sont souvent créés en silo, chacun avec ses sources, ses garde-fous et ses connexions. Pour passer à des milliers d'agents, il faut une couche de contexte centralisée qui respecte les droits d'accès de chaque agent, accélère le développement et facilite la gouvernance. Le DSI doit la porter avec les responsables données et sécurité et le DAF. Il propose cinq étapes :
1. **Obtenir l'adhésion du comex et du conseil**, en la présentant comme un investissement : selon Kyndryl, les entreprises dont les données ne sont pas prêtes ont deux fois plus de risques d'échec de leurs investissements IA, et 46 % disent que les silos les empêchent de passer à l'échelle ; selon Gartner, seuls 13 % des DSI tirent une valeur significative de l'IA.
2. **Mettre en place une gestion des connaissances continue**, avec des responsables par fonction, des définitions métier partagées et le traitement des documents non structurés (Reducto conserve les liens entre tableaux, figures et texte).
3. **Unifier l'architecture** : des agents branchés chacun sur leurs données donnent des réponses contradictoires, de la dette IA et des coûts croissants ; Deloitte relève que 72 % des dirigeants citent le manque de données unifiées comme obstacle à l'agentique.
4. **Centraliser la gouvernance des accès**, en transformant les politiques en contrôles appliqués au moment de la requête, la responsabilité restant humaine.
5. **Améliorer par le retour d'expérience** : observabilité, suivi de la précision, analyse des corrections humaines. Tempo indique que 43 % citent la qualité et la supervision des sorties IA comme premier défi.
Les exemples vont de l'agent marketing de Typeface qui respecte la voix de marque à l'agent de Mphasis qui retrouve une politique de prêt mais doit aussi savoir comment elle a été appliquée à un client. L'auteur conclut que le changement organisationnel compte plus que la technologie : sans lui, les salariés contourneront la couche et recréeront des silos. Le DSI pilote, mais ce qui y circule relève des métiers.

## 4. Citations et noms
**Citations** :
- « Le vrai travail du DSI est d'amener ces groupes à s'accorder sur des définitions communes et à les tenir à jour » (« The CIO's real job is getting those groups to agree on shared definitions and keep them current »), Todd Blaschka, Graphwise
- « Surveillez les corrections, pas l'adoption : chaque correction humaine montre où votre contexte est cassé » (« Watch for overrides, not adoption, because every human correction shows where your context is broken »), Srikumar Ramanathan, Mphasis
- « La responsabilité doit reposer sur les humains derrière les agents, pas sur les agents eux-mêmes » (« Accountability has to rest with the humans behind the agents, not with the agents themselves »), Felix Van de Maele, Collibra

**Noms cités** :
- *Isaac Sacolick* : président de StarCIO, auteur de la tribune.
- *Kyndryl, 2026-27 Readiness Report* : lien entre données prêtes et réussite des investissements IA.
- *Deloitte, AI readiness gap survey* : 72 % citent le manque de données unifiées.
- *Gartner, 2027 CIO and Technology Executive Agenda* : 13 % des DSI tirent une valeur significative de l'IA.
- *Tempo, 2026 State of AI in Portfolio Management* : duplication du travail, coût de l'IA invisible, qualité des sorties.
- *Rajesh Arora (Principal Financial Group)* : Chief Data & Analytics Officer, témoin côté entreprise utilisatrice.
- *Satya Krishnaswamy (Typeface)* : exemple de l'agent marketing respectant la voix de marque.
- *Adit Abraham (Reducto)* : conversion des documents non structurés.
- *Todd Blaschka (Graphwise)* : rôle du DSI dans l'accord sur les définitions métier.
- *Kapil Chhabra (WisdomAI), Marc Sanfaçon (Coveo), Eric Tschetter (Imply), Molham Aref (RelationalAI), Garrett Boss (Laserfiche)* : dirigeants d'éditeurs de données, de recherche et de gestion documentaire, témoins de la tribune.
- *Felix Van de Maele (Collibra)* : gouvernance et responsabilité humaine.
- *Srikumar Ramanathan (Mphasis)* : exemple de la politique de prêt et métrique des corrections.

## 5. Mots-clés
ingénierie du contexte, agents IA, gouvernance des données, gouvernance IA, gestion des connaissances, arbitrage de portefeuille

## Lecture CPO
- **Implications** :
  - Inscrire la couche de contexte (définitions, données, droits) au portefeuille comme un produit de plateforme avec un financement durable, plutôt que de laisser chaque projet d'agent payer sa propre intégration.
  - Recenser les agents existants pour repérer les doublons et les coûts cachés avant d'en lancer de nouveaux.
  - Suivre le taux de corrections humaines des agents comme indicateur produit, à côté de l'adoption.
  - Confier la définition des termes métier (chiffre d'affaires, churn) à des responsables nommés dans chaque fonction.
- **Fiabilité** : tribune d'un consultant (StarCIO) ; presque tous les témoins sont des dirigeants d'éditeurs qui vendent des briques de cette couche (Collibra, Coveo, Graphwise, Reducto, Typeface…). Les chiffres sont sourcés (Kyndryl, Deloitte, Gartner, Tempo) mais viennent d'enquêtes d'acteurs intéressés, méthodologie non détaillée.
- **Maturité** : Tendance émergente : la notion de couche de contexte se diffuse dans le discours des DSI et des éditeurs, mais les mises en œuvre centralisées à grande échelle restent rares.
- **Réutilisation** : présentation client sur le financement du contexte comme actif de portefeuille ; post LinkedIn « surveillez les corrections, pas l'adoption » ; table ronde DSI et data sur qui possède les définitions métier.
