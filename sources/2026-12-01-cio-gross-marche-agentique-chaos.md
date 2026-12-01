# Who will dominate the agentic AI market? Early signs point to chaos

**Référence** : Grant Gross, CIO.com, 30 novembre 2026, article (enquête auprès d'analystes), https://www.cio.com/article/4248684/who-will-dominate-the-agentic-ai-market-early-signs-point-to-chaos.html

**Axe** : IA appliquée au produit (Portefeuille numérique)

## 1. L'idée clé
Aucun acteur ne dominera rapidement le marché des plateformes d'agents IA : chaque fonction de l'entreprise veut sa propre plateforme, la prolifération sera la norme comme pour le tableur ou le SaaS, et les DSI devront la cadrer plutôt qu'attendre un vainqueur. Le marché se fragmente en trois couches (modèles, espaces de travail, orchestration), dont la dernière reste la plus disputée.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [IT Social sur l'orchestration agentique](2026-11-20-itsocial-orchestration-agentique-dsi.md) (projets ouverts contre consoles d'éditeurs), la fiche [Jain sur les plateformes SAP et ServiceNow](2026-11-24-cio-jain-agents-plateformes-sap-servicenow.md) (tour des offres d'agents des grands éditeurs) et la fiche [IT Social sur la recomposition de l'intégration](2026-11-30-itsocial-integration-recomposition-agentique.md).
- **La prolifération est vue comme inévitable, pas comme une erreur à corriger** : ISG la compare aux tableurs, aux data marts et au SaaS ; la réponse n'est pas de choisir une plateforme unique mais d'exiger la visibilité de chacune depuis l'outil de gestion des agents.
- **La « dérive des agents » comme risque d'exploitation** : un changement de modèle, de données, d'API ou de serveur MCP peut modifier le comportement d'un agent déjà en production (Gartner), ce qui en fait un sujet de suivi continu.
- **Une lecture en trois couches du marché** : modèles (Anthropic devant OpenAI et Google en entreprise), espaces de travail (Microsoft et Google avec M365 et Gemini Enterprise), orchestration (Azure AI Foundry, Google et A2A, AWS Bedrock et Strands, OpenAI Frontier) où la bataille reste ouverte.
- **L'humain reste dans la boucle** : selon ISG, 93 % du travail assisté par IA implique des humains, et encore 87 % fin 2027, d'où l'avantage des plateformes intégrées à Slack ou Teams. Pour le reste, redite des fiches précédentes sur les éditeurs en lice.

## 3. Résumé
L'article part de la course entre Google, Microsoft, Anthropic, OpenAI et d'autres pour devenir le fournisseur d'agents de référence des DSI, alors que des dizaines d'entreprises proposent déjà des plateformes agentiques. Tom Coshow (Gartner) explique que la demande explose dès que les services adoptent les agents, et que chaque équipe (marketing, développement, ventes, opérations) veut sa propre plateforme, certaines accessibles aux non-techniciens, d'autres spécialisées par fonction. Pour limiter la prolifération, certains DSI n'autorisent une plateforme que si elle est visible depuis leur outil de gestion des agents ; Coshow pointe aussi la dérive des agents, quand un changement de modèle, de données, d'API ou de serveur MCP modifie leur comportement. Une enquête Deloitte d'août donne l'ampleur : 42 % des dirigeants disent avoir testé ou déployé des agents, 74 % attendent que près de la moitié de leurs processus soient repensés autour des agents d'ici quatre ans. David Menninger (ISG) ne voit pas de domination à court terme et compare la situation aux tableurs, data marts et SaaS ; les gagnants offriront des capacités multiplateformes, et comme 93 % du travail assisté par IA implique des humains (87 % fin 2027), l'intégration à Slack, Teams, Salesforce, ServiceNow ou SAP comptera. D'autres observateurs jugent Microsoft, Google, Anthropic, Salesforce et ServiceNow bien placés. Gary Hayslip (Zenity) conclut sur une fragmentation en trois couches, la couche orchestration étant une « guerre totale ». L'article termine sur un marché confus pour un bon moment et une forte pression sur les DSI pour cadrer la prolifération.

## 4. Citations et noms
**Citations** :
- « Mon équipe marketing ne veut pas construire sur la même plateforme que mes développeurs ou mon équipe commerciale » (« And my marketing team doesn't want to build on the same platform as my coders do or my sales team does »), Tom Coshow, Gartner
- « Les changements de paradigme s'accompagnent souvent d'une prolifération incontrôlée des nouvelles capacités » (« Paradigm shifts are often accompanied by unchecked proliferation of the new capabilities »), David Menninger, ISG
- « C'est sur cette couche que se joue, selon moi, une guerre totale, très disputée par tous les acteurs » (« This layer is where I feel it's all-out warfare and is highly contested by all players »), Gary Hayslip, Zenity

**Noms cités** :
- *Grant Gross* : journaliste senior de CIO.com, auteur.
- *Tom Coshow, Gartner* : analyste spécialiste de l'IA agentique, sur la demande par fonction et la dérive des agents.
- *David Menninger, ISG* : directeur de la recherche logicielle, sur la prolifération et la place des humains.
- *Gary Hayslip, Zenity* : RSSI terrain d'un éditeur de sécurité des agents, sur la fragmentation en trois couches.
- *Deloitte* : enquête d'août sur l'adoption des agents (42 %, 74 %).
- *Google, Microsoft, Anthropic, OpenAI, AWS, Salesforce, ServiceNow, SAP* : éditeurs en lice ; offres citées : Gemini Enterprise, M365, Azure AI Foundry, protocole A2A, AWS Bedrock et framework Strands, OpenAI Frontier.
- *MCP* : protocole dont les changements de serveur peuvent faire dériver un agent.
- *Slack, Teams* : outils de collaboration où l'intégration des agents devient un atout.

## 5. Mots-clés
agents IA, gouvernance IA, dépendance fournisseur, concentration du marché, rationalisation applicative

## Lecture CPO
- **Implications** :
  - Ne pas attendre un standard de plateforme d'agents : poser dès maintenant une règle d'admission (toute plateforme visible depuis un outil central de gestion des agents) dans la gouvernance du portefeuille.
  - Prévoir la rationalisation : la prolifération d'agents rejouera celle du SaaS, avec les mêmes besoins d'inventaire et de retrait.
  - Inscrire la dérive des agents dans l'exploitation des produits IA : evals et surveillance à chaque changement de modèle, de données ou de serveur MCP.
  - Pour les choix d'architecture, garder la couche orchestration interchangeable, c'est la moins stabilisée.
- **Fiabilité** : article de presse qui croise trois analystes (Gartner, ISG) et un éditeur de sécurité des agents (Zenity, qui a intérêt à décrire un marché fragmenté à sécuriser) ; chiffres attribués (Deloitte, ISG) sans méthodologie détaillée.
- **Maturité** : Tendance émergente : la prolifération est constatée et partagée par plusieurs analystes, mais la structuration du marché et les pratiques de cadrage ne sont pas établies.
- **Réutilisation** : table ronde DSI « faut-il choisir une plateforme d'agents ? » ; article OCTO sur la gouvernance de portefeuille face à la prolifération des agents (parallèle avec le SaaS) ; schéma des trois couches du marché en présentation client.
