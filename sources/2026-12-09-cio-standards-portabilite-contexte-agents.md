# OpenAI, Microsoft, Nvidia push standards to let enterprises switch AI agents more easily

**Référence** : Prasanth Aby Thomas, CIO.com, 8 décembre 2026, article d'actualité avec analystes, https://www.cio.com/article/4257901/openai-microsoft-nvidia-push-standards-to-let-enterprises-switch-ai-agents-more-easily.html

**Axe** : IA appliquée au produit (Portefeuille numérique)

## 1. L'idée clé
OpenAI, Microsoft, Nvidia et Notion s'engagent, par une lettre ouverte, à rendre le contexte des agents (connaissances, instructions, workflows) transférable d'une plateforme à l'autre, en s'appuyant sur MCP, AGENTS.md et Agent Skills. Pour les analystes, c'est la couche de contexte, plus que le modèle, qui devient le facteur de différenciation et de dépendance ; la portabilité restera partielle et exige une gouvernance des permissions.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Orchestration agentique et DSI](2026-11-20-itsocial-orchestration-agentique-dsi.md) (MCP et AGENTS.md vus comme couches ouvertes, la dépendance se loge plus haut), la fiche [Clair, harnais et souveraineté](2026-11-26-jdn-clair-harnais-souverainete-ia.md) (un protocole gère la plomberie, pas la responsabilité) et la fiche [Sacolick, couche de contexte](2026-12-02-cio-sacolick-couche-contexte-ia.md).
- **Un engagement commun des grands fournisseurs sur la portabilité du contexte** : jusqu'ici les standards réglaient l'accès aux outils ; ici l'objet est de réutiliser une même base de connaissances et des mêmes instructions chez des agents de fournisseurs différents.
- **Ce qui ne sera pas portable, dit d'emblée** : historiques de conversation, mémoire accumulée, informations techniques propriétaires ; pas de calendrier ni de priorités. La mémoire de l'agent devient le nouveau verrou.
- **Le risque d'extensions propriétaires** : selon Neil Shah et Anand Joshi, des fonctions pourraient dépendre de métadonnées propres à chaque modèle, comme pour les standards précédents.
- **La gouvernance du contexte comme infrastructure** : les données échangées doivent porter leur origine et leurs droits d'accès, et le système qui les reçoit doit vérifier les permissions (Sumit Agarwal, Gartner).

## 3. Résumé
L'article présente l'initiative : OpenAI, Microsoft, Nvidia et Notion soutiennent l'interopérabilité des agents, formalisée par une lettre ouverte mise à jour le 7 décembre, pour que les entreprises transfèrent le contexte d'une plateforme à l'autre au lieu de le recréer. Concrètement, une base de connaissances serait partagée entre agents de fournisseurs différents, sur la base de MCP, AGENTS.md et Agent Skills, que les signataires s'engagent à étendre en invitant d'autres acteurs à leur groupe de travail. Premières limites : tout ne sera pas transférable (historiques, mémoire, secrets techniques) et la lettre ne fixe ni calendrier ni priorités. Les analystes donnent ensuite l'argument économique : pour Neil Shah (Counterpoint), le contexte différencie quand les modèles se banalisent ; pour Anand Joshi (JP Data), on pourra choisir l'agent selon la tâche ; pour Lian Jye Su (Omdia), la fragmentation des données freine les déploiements et l'interopérabilité réduirait l'intégration sur mesure ; pour Sumit Agarwal (Gartner), la plupart des agents restent enfermés dans une plateforme et leur extension exigera des cas d'usage à forte valeur. Viennent les risques d'enfermement résiduel (extensions propriétaires, mémoire difficile à transférer), puis la gouvernance : la frontière de sécurité s'estompe quand le contexte circule, il faut traiter contexte et permissions comme une infrastructure IT centrale, faire porter aux données leur origine et leurs droits, et étendre un cadre commun aux données, modèles et agents avec un suivi pendant l'exécution.

## 4. Citations et noms
**Citations** :
- Standardiser la couche de contexte permet aux DSI de changer d'agent aussi vite que de meilleurs arrivent sur le marché, Neil Shah, Counterpoint Research (« Standardizing the context layer lets CIOs swap out agents as fast as better ones hit the market »)

**Noms cités** :
- *OpenAI, Microsoft, Nvidia, Notion* : signataires de la lettre ouverte.
- *MCP (Model Context Protocol), AGENTS.md, Agent Skills* : standards existants sur lesquels s'appuie l'initiative.
- *Neil Shah (Counterpoint Research)* : le contexte comme différenciation, la gouvernance du contexte comme infrastructure.
- *Anand Joshi (JP Data)* : choix de l'agent par tâche, risque de métadonnées propriétaires.
- *Lian Jye Su (Omdia)* : fragmentation des données comme frein, cadre de gouvernance commun.
- *Sumit Agarwal (Gartner)* : agents cantonnés à une plateforme, provenance et contrôles d'accès nécessaires.

## 5. Mots-clés
agents IA, interopérabilité, dépendance fournisseur, gouvernance IA, couche de contexte

## Lecture CPO
- **Implications** :
  - Traiter le contexte des agents (instructions, skills, bases de connaissances) comme un actif de l'entreprise, rédigé dans des formats ouverts (AGENTS.md, skills) plutôt que dans la configuration d'un fournisseur.
  - Dans le pilotage du portefeuille d'agents, évaluer le coût de sortie de chaque plateforme sur la mémoire et l'historique, que la lettre exclut de la portabilité.
  - Pour un éditeur, l'enfermement par le format de contexte s'affaiblit : la différenciation doit venir de la qualité d'exécution et de la mémoire utile, pas du verrou.
  - Ajouter provenance et droits d'accès aux exigences de toute donnée exposée à des agents.
- **Fiabilité** : article d'actualité d'un journaliste, appuyé sur une lettre ouverte et quatre analystes de cabinets ; pas de chiffres ; l'engagement des signataires n'a ni calendrier ni contenu technique.
- **Maturité** : Tendance émergente : les standards cités sont déjà adoptés, mais la portabilité du contexte n'est qu'un engagement.
- **Réutilisation** : post LinkedIn « le verrou passe du modèle à la mémoire de l'agent » ; présentation client DSI sur la stratégie de sortie des plateformes agentiques, avec la fiche Orchestration agentique ; table ronde sur la gouvernance du contexte.
