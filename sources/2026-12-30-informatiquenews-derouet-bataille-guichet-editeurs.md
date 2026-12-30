# SAP, Salesforce, Workday : qui possédera la relation avec l'utilisateur ?

**Référence** : Thierry Derouet, InformatiqueNews, 29 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 27 sur 63, « La bataille du guichet » ; recherche assistée par IA avec vérification humaine, selon le média), https://www.informatiquenews.fr/salesforce-crm-sap-workday-agents-ia-distribution-307900

**Axe** : Portefeuille numérique (Product management)

## 1. L'idée clé
Les éditeurs de logiciels métier se disputent le « guichet », c'est-à-dire le point d'entrée par lequel l'utilisateur accède à leurs services. Salesforce accepte de s'effacer derrière les agents tiers, SAP défend son interface, Workday joue sur les deux tableaux. Pour les DSI, le risque est d'ajouter une quatrième dépendance, celle de l'assistant, aux trois éditeurs : la maîtrise du guichet doit rester à l'entreprise.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [ERP sans écran](2026-12-25-informatiquenews-derouet-erp-sans-ecran-agents.md) (même auteur, l'ERP appelé depuis l'assistant), la fiche [Salesforce et la monétisation MCP](2026-12-05-lemagit-salesforce-mcp-monetisation-agents.md) (facturation des accès agents) et la fiche [Assistants IA et mémoire](2026-12-28-informatiquenews-derouet-assistants-ia-memoire.md) (ce que l'assistant apprend de l'utilisateur).
Synthèse en bonne partie connue (Sana dans Claude, Joule Work, facturation des agents) ; apports :
- **Trois stratégies comparées côte à côte** : Salesforce s'efface (Headless 360, ChatGPTforce, distribution via Legora et Lovable), SAP encadre l'accès agentique par sa politique d'API, Workday pousse Sana tout en ouvrant ses fonctions. Les fiches précédentes traitaient un éditeur ou une facette ; ici, c'est un positionnement de marché.
- **L'aveu produit de Salesforce** : « L'interface utilisateur n'est pas réellement notre produit » (Patrick Stokes, Dreamforce). Le discours éditeur assume que la valeur est dans le moteur et les données, pas dans l'écran.
- **Le partenaire comme canal de distribution** : Legora intègre les fonctions Salesforce dans les outils des juristes, Lovable dans les applications construites par les métiers. Le logiciel métier se distribue à travers les produits des autres.
- **Le double découplage pour 2027** : pouvoir changer d'assistant sans changer d'ERP ou de CRM, et remplacer un logiciel métier sans reconstruire les agents qui l'utilisent. Critère d'architecture plus précis que la seule exigence d'exposer ses fonctions aux agents formulée dans la fiche ERP sans écran.

## 3. Résumé
L'article part de deux gestes de Salesforce : le 13 janvier, l'agent Slackbot lui donne une porte d'entrée propre ; le 15 avril, l'architecture Headless 360 permet à des interfaces concurrentes d'appeler ses services. L'auteur y lit une diversification des canaux. En août, le média s'interrogeait déjà sur les conséquences de Headless 360 ; à Dreamforce en septembre, Patrick Stokes confirme le changement de cap. Le 2 décembre, ChatGPTforce étend la logique au-delà de Claude et Slack ; le 7 décembre, Salesforce ouvre un canal via des partenaires (Legora pour les juristes, Lovable pour les applications métier) et prévoit de facturer le travail des agents autonomes de ses partenaires. SAP, à l'inverse, met en avant son interface Joule Work (octobre) et encadre dès avril les usages agentiques par une nouvelle politique d'accès aux API, précisée à TechEd. Workday pousse son assistant Sana tout en autorisant des accès directs à ses fonctions ; Max Wessel rappelle que les agents ne parlent pas son langage propriétaire, et l'intégration de Sana dans Claude n'était qu'en accès anticipé en octobre. Conclusion : le risque est de remplacer trois dépendances par une quatrième, l'assistant qui connaît les habitudes des salariés et choisit les services à mobiliser ; en 2027, il faudra pouvoir changer d'assistant et de logiciel métier indépendamment.

## 4. Citations et noms
**Citations** :
- « L'interface utilisateur n'est pas réellement notre produit. » (Patrick Stokes, Salesforce)
- « Les agents ne parlent pas le langage propriétaire de Workday » (Max Wessel, Workday)
- « La maîtrise du guichet doit rester à l'entreprise. » (Thierry Derouet)

**Noms cités** :
- *Thierry Derouet* : auteur de la série « Les signaux de 2026 ».
- *Salesforce (Slackbot, Headless 360, ChatGPTforce)* : l'éditeur qui accepte de s'effacer derrière les interfaces tierces.
- *Patrick Stokes* : président des applications et du marketing de Salesforce, confirme le changement de cap à Dreamforce.
- *Legora, Lovable* : partenaires par lesquels Salesforce distribue ses fonctions (outils juridiques, applications créées par les métiers).
- *SAP (Joule Work, TechEd)* : défend son interface et encadre l'accès des agents tiers par sa politique d'API.
- *Workday (Sana)* : pousse son assistant tout en ouvrant ses fonctions.
- *Max Wessel* : responsable produit de Workday.
- *Claude, Slack, ChatGPT* : interfaces tierces par lesquelles les fonctions des éditeurs sont appelées.

## 5. Mots-clés
agents ia, interopérabilité, dépendance fournisseur, distribution, réversibilité

## Lecture CPO
- **Implications** :
  - Dans le portefeuille, distinguer trois couches et leurs contrats : l'assistant (le guichet), les logiciels métier (les moteurs), les agents qui les relient ; viser l'indépendance de chacune.
  - Pour un éditeur ou une équipe produit interne, se demander si l'interface est encore le produit : la valeur peut se déplacer vers les fonctions exposées et leur distribution via les produits des autres.
  - Anticiper la facturation des accès agentiques (Salesforce, SAP) dans les business cases.
  - Ne pas laisser un éditeur d'assistant devenir le point unique où se concentrent habitudes des salariés et choix des services.
- **Fiabilité** : journaliste spécialisé, synthèse de fin d'année fondée sur des annonces d'éditeurs et des articles antérieurs du média, recherche assistée par IA validée par la rédaction. Aucun chiffre d'adoption ; les intégrations citées sont parfois en accès anticipé.
- **Maturité** : Tendance émergente : les trois grands éditeurs ont pris position en 2026, mais les intégrations sont récentes et les usages réels non mesurés.
- **Réutilisation** : article OCTO ou thème « l'agent comme produit » sur « l'interface n'est plus le produit » ; présentation client DSI sur l'architecture assistant / moteurs / agents ; post LinkedIn « qui possédera le guichet ? ».
