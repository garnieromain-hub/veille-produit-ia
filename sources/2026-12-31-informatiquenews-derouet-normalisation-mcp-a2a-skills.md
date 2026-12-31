# MCP, A2A, Agent Skills : l'année où l'IA a commencé à se normaliser

**Référence** : Thierry Derouet, InformatiqueNews, 30 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 29 sur 63), https://www.informatiquenews.fr/agent-skills-mcp-a2a-ia-normalisation-307895

**Axe** : IA appliquée au produit (Portefeuille numérique)

**Avertissement** : cette fiche a été rédigée par un modèle d'IA développé par Anthropic, à l'origine de MCP et d'Agent Skills, deux des standards dont il est question. Les faits sont repris de l'article, sans interprétation ajoutée ; Romain doit les relire avant toute réutilisation publique.

## 1. L'idée clé
En 2026, les concurrents de l'IA se sont accordés sur la façon de brancher les agents aux logiciels (MCP), de les faire dialoguer (A2A) et de leur transmettre des compétences (Agent Skills), sous l'égide de l'Agentic AI Foundation. Mais la normalisation reste inégale selon les fournisseurs, et le vrai test sera de pouvoir changer de fournisseur sans réapprendre aux machines comment fonctionne l'entreprise.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [OpenAI, Microsoft, Nvidia push standards](2026-12-09-cio-standards-portabilite-contexte-agents.md) et la fiche [Contexte interopérable](2026-12-16-jdn-khchiche-contexte-interoperable.md) (lettre sur le contexte interopérable), la fiche [Skills over MCP](2026-11-26-venturebeat-skills-over-mcp.md) et la fiche [Orchestration agentique et DSI](2026-11-20-itsocial-orchestration-agentique-dsi.md) (l'AAIF comme couche de normes).
Récapitulatif d'année, en partie redite ; apports :
- **Une chronologie consolidée** : AAIF créée le 9 décembre 2025 avec trois projets (MCP, AGENTS.md, goose), MCP sans session le 28 juillet 2026, arrivée d'A2A le 17 août, quatre projets de plus le 22 octobre (dont Agent Skills et Open Responses). Bilan : dix projets et 310 organisations membres. Les fiches précédentes ne voyaient qu'un épisode.
- **Le décalage de versions mesuré** : AWS, SAP et Red Hat maintiennent plusieurs versions du protocole quand le MCP Gateway de Microsoft exige déjà celle de juillet ; chez Apify, environ un client sur huit utilisait la nouvelle révision trois semaines après sa sortie. « Supporte MCP » ne suffit donc pas comme critère d'achat.
- **La différenciation se déplace vers le harnais** : le cadre d'exécution des agents reste propre à chaque fournisseur, et une compétence portable n'est pas exécutée partout de la même façon.
- **Deux consignes d'achat pour 2027** : exiger les versions précises des standards supportées, et tester les mêmes procédures sur deux agents concurrents.

## 3. Résumé
L'article ouvre sur un bilan : en un an, l'Agentic AI Foundation est passée de trois à dix projets et compte 310 organisations membres. Il rappelle sa création le 9 décembre 2025 sous l'égide de la Linux Foundation, avec MCP (Anthropic), AGENTS.md (OpenAI) et goose (Block), et l'arrivée de MCP dans les outils de cybersécurité de Google en mars 2026. Puis il déroule la normalisation : le 28 juillet, MCP permet de traiter chaque requête indépendamment, sans session maintenue dans le cœur du protocole ; le 17 août, A2A, conçu par Google, rejoint la fondation (MCP sert à appeler un outil, A2A à confier une tâche à un autre agent) ; le 22 octobre, quatre projets entrent, dont Agent Skills (Anthropic, pour partager des procédures métier) et Open Responses (OpenAI, pour uniformiser les échanges avec les modèles). Vient ensuite la limite : une enquête de la rédaction du 30 novembre montre des écarts de versions entre fournisseurs (AWS, SAP, Red Hat d'un côté, Microsoft de l'autre) et une adoption lente chez Apify. Le 7 décembre, OpenAI, Microsoft, Nvidia et Notion publient une lettre pour un contexte interopérable, sans calendrier, sans nouvelle spécification ni garantie de portabilité des mémoires. Le harnais reste différenciant et les questions de sécurité soulevées par Check Point persistent. L'auteur conclut par des conseils pour 2027 : exiger les versions des standards, tester les procédures sur deux agents, et juger l'interopérabilité à la capacité de changer de fournisseur.

## 4. Citations et noms
**Citations** :
- « Le harnais qui encadre l'exécution des agents reste lui aussi un facteur de différenciation. », Thierry Derouet
- « Une compétence portable n'est pas nécessairement exécutée de la même façon. », Thierry Derouet
- « pouvoir changer de fournisseur sans réapprendre aux machines comment fonctionne l'entreprise », Thierry Derouet

**Noms cités** :
- *Thierry Derouet* : auteur, série « Les signaux de 2026 ».
- *Agentic AI Foundation (Linux Foundation)* : fondation qui héberge les standards agentiques.
- *MCP (Anthropic)* : protocole de connexion des agents aux outils, devenu sans session en juillet.
- *AGENTS.md (OpenAI), goose (Block)* : projets fondateurs de l'AAIF.
- *A2A (Google)* : protocole de délégation de tâches entre agents.
- *Agent Skills (Anthropic), Open Responses (OpenAI)* : projets entrés en octobre 2026.
- *AWS, SAP, Red Hat, Microsoft (MCP Gateway)* : exemples d'écarts de versions.
- *Apify* : mesure d'adoption de la nouvelle révision de MCP.
- *OpenAI, Microsoft, Nvidia, Notion* : signataires de la lettre sur le contexte interopérable.
- *Check Point* : questions de sécurité sur les agents.

## 5. Mots-clés
standards agentiques, interopérabilité, portabilité du contexte, harnais, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Dans les appels d'offres d'agents ou de plateformes, demander les versions exactes de MCP, A2A et Agent Skills supportées, pas une simple mention.
  - Garder les procédures métier dans des formats ouverts (skills, AGENTS.md) et les tester sur deux agents concurrents pour vérifier leur portabilité réelle.
  - Pour les équipes produit qui exposent leur produit aux agents, suivre le rythme des révisions MCP : une partie des clients restera longtemps sur l'ancienne version.
- **Fiabilité** : journaliste, récapitulatif d'année fondé sur les annonces publiques et sur une enquête de la rédaction ; chiffres de membres et de projets issus de la fondation, chiffre Apify ponctuel.
- **Maturité** : Tendance émergente : les standards sont adoptés par tous les grands acteurs, mais l'interopérabilité réelle (versions, exécution, mémoire) reste à prouver.
- **Réutilisation** : article OCTO « l'agent comme produit » sur la portabilité des compétences ; présentation client DSI sur les critères d'achat d'agents ; post LinkedIn « Supporter MCP ne veut rien dire sans numéro de version ».
