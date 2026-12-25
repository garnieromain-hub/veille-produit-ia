# ERP : et si les utilisateurs n'avaient bientôt plus besoin de voir leurs logiciels ?

**Référence** : Thierry Derouet, InformatiqueNews, 22 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 6 sur 63), https://www.informatiquenews.fr/erp-sap-agents-ia-joule-work-2027-307792

**Axe** : Portefeuille numérique (IA appliquée au produit)

## 1. L'idée clé
Les agents vont prendre en charge une partie des opérations de gestion (commande, congé, clôture comptable) sans que l'utilisateur ouvre son ERP. Les éditeurs ne remplacent pas pour autant leurs moteurs de gestion : les règles et les circuits d'approbation restent dans l'ERP. Le chantier des DSI en 2027 est donc de rendre ces opérations accessibles aux agents sans contourner les contrôles.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [SAP Autonomous Enterprise](2026-11-23-cio-sap-autonomous-enterprise-caio.md) (la vision de SAP vue par son Chief AI Officer), la fiche [McCormick sur l'ERP et l'IA agentique](2026-12-05-cio-mccormick-erp-ia-agentique.md) (faut-il attendre les agents pour remplacer son ERP), la fiche [SAP et Pigment](2026-12-23-informatiquenews-derouet-sap-pigment-planification.md) (même auteur : Pigment simule, Joule exécute) et le discours éditeur selon lequel les agents rendraient l'ERP obsolète.
- **L'ERP devient un moteur sans interface** : Workday accepte que le salarié n'ouvre jamais son application, en intégrant son agent Sana dans Claude, Copilot ou Gemini Enterprise. Les fiches précédentes voyaient l'agent dans l'ERP ; ici, l'ERP est appelé depuis l'assistant généraliste de l'entreprise.
- **MCP comme frontière entre agent et règles de gestion** : selon Max Wessel (Workday), inutile de reconstruire la paie pour les agents ; ceux-ci appellent les fonctions autorisées via MCP, et Workday garde ses règles et approbations. La thèse de la SaaSpocalypse est retournée : le moteur reste, l'écran disparaît.
- **Un panorama des quatre éditeurs en un an** : Oracle (22 applications agentiques dans Fusion), SAP (Joule Work, interface unique de demande, octobre), Workday (Rising, octobre), IFS (IFS Intelligence disponible le 11 décembre, exécution validée par un humain en mode Cowork, agents en arrière-plan annoncés pour le premier semestre 2027).
- **Le rappel à la réalité des usages** : selon l'enquête USF-Verian (octobre), 9 % seulement des répondants avaient mis en œuvre des cas d'usage d'IA dans leurs solutions SAP au printemps. L'écart entre feuille de route et adoption est chiffré.

## 3. Résumé
L'article pose la question d'une gestion sans écran, où des agents traitent une partie des opérations. Il rappelle qu'en février Tarang Puranik (Infosys) défendait dans le média le principe du « clean core » (limiter les modifications du cœur de l'ERP), puis que, quelques semaines plus tard, Oracle annonçait 22 applications agentiques pour Fusion : le logiciel ne guiderait plus l'utilisateur d'écran en écran, il prendrait en charge une partie du processus. SAP présente en mai à Sapphire sa vision de l'entreprise autonome, qui prend forme en octobre avec Joule Work : on formule une demande et le système mobilise agents et applications. Workday va plus loin à Rising, en octobre, en intégrant Sana dans Claude, Copilot ou Gemini Enterprise (calendriers distincts) ; Max Wessel explique que les agents sollicitent les fonctions autorisées via MCP, pendant que Workday conserve règles et circuits d'approbation. IFS rend disponible le 11 décembre IFS Intelligence : un technicien interroge à voix haute l'historique des défauts d'un équipement et prépare une action, que l'humain valide en mode Cowork ; les workflows confiés à des agents en arrière-plan sont annoncés pour le premier semestre 2027. L'auteur distingue ensuite feuille de route et usage réel, avec l'enquête USF-Verian (9 %). Il conclut que les écrans pourront disparaître pour certaines tâches, mais pas la fonction comptable.

## 4. Citations et noms
**Citations** :
- « L'entreprise, elle, ne pourra pas se passer de sa comptabilité. », Thierry Derouet

**Noms cités** :
- *Thierry Derouet* : auteur, signe la série « Les signaux de 2026 ».
- *Tarang Puranik (Infosys)* : défenseur du « clean core », point de départ de l'article.
- *Max Wessel (Workday)* : responsable produit, explique l'accès des agents aux fonctions autorisées via MCP.
- *SAP (Sapphire, Joule Work)* : vision de l'entreprise autonome et interface unique de demande.
- *Oracle (Fusion)* : 22 applications agentiques.
- *Workday (Rising, Sana)* : agent intégré aux assistants généralistes.
- *IFS (IFS Intelligence, mode Cowork)* : agent vocal pour les techniciens, validation humaine avant exécution.
- *Claude, Copilot, Gemini Enterprise* : assistants généralistes dans lesquels Workday intègre Sana.
- *MCP (Model Context Protocol)* : protocole ouvert qui expose aux agents les fonctions autorisées d'un logiciel.
- *Enquête USF-Verian* : association des utilisateurs SAP francophones, mesure l'adoption réelle de l'IA dans SAP.
- *Clean core* : principe consistant à limiter les développements spécifiques dans le cœur de l'ERP.

## 5. Mots-clés
modernisation ERP, agents IA, interopérabilité, humain dans la boucle, rationalisation applicative

## Lecture CPO
- **Implications** :
  - Dans le portefeuille applicatif, évaluer les ERP et logiciels métier sur leur capacité à exposer leurs fonctions aux agents (MCP, API, droits), pas seulement sur leur interface.
  - Le clean core devient une condition de l'agentique : les développements spécifiques non exposés seront contournés ou bloqueront les agents.
  - Pour les équipes produit internes, l'expérience utilisateur se déplace de l'écran vers l'assistant de l'entreprise : concevoir des fonctions appelables et contrôlées, pas seulement des parcours.
  - Garder les contrôles et approbations dans le système de gestion, pas dans l'agent.
- **Fiabilité** : journaliste, analyse de synthèse fondée sur les annonces des éditeurs, rédigée avec une recherche assistée par IA validée par la rédaction. Seul chiffre d'usage indépendant : l'enquête USF-Verian. Les feuilles de route citées sont des annonces, avec des calendriers parfois distincts selon les plateformes.
- **Maturité** : Signal faible : tous les grands éditeurs l'annoncent, mais l'adoption réelle reste marginale (9 % chez les utilisateurs SAP interrogés).
- **Réutilisation** : article OCTO sur « l'ERP sans écran » et l'agent comme nouvelle interface du système d'information ; présentation client DSI sur la rationalisation applicative à l'ère des agents ; alimente le thème « l'agent comme produit ».
