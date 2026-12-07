# AWS re:Invent 2026 : Amazon érige sa tour de contrôle des agents

**Référence** : Laurent Delattre, IT for Business, 4 décembre 2026, compte rendu d'événement (AWS re:Invent 2026, keynote du 1er décembre), https://www.itforbusiness.fr/aws-reinvent-2026-tour-de-controle-agents-ia-110774

**Axe** : IA appliquée au produit (Investissement tech)

## 1. L'idée clé
Après avoir présenté en 2025 une « chaîne de montage » d'agents, AWS construit en 2026 la couche de contrôle qui les encadre : règles déterministes, identité de chaque agent, plafonds de dépenses, passerelle multi-modèles et modèle maison bon marché. Là où Microsoft attaque par le poste de travail et Google par l'intégration verticale, AWS part de l'infrastructure et se veut neutre vis-à-vis des modèles et des clouds ; mais la dépendance se déplace alors vers la gouvernance elle-même.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Ignite 2026 du même auteur](2026-11-26-itforbusiness-ignite-2026-entreprise-agentique.md) (Agent 365, console de gouvernance par le haut), la fiche [Amazon Quick](2026-12-02-itforbusiness-amazon-quick-bureautique-agentique.md) (volet bureautique de re:Invent, déjà fiché) et la fiche [Orchestration agentique et DSI](2026-11-20-itsocial-orchestration-agentique-dsi.md) (le verrouillage passe du modèle à la console).
- **Une gouvernance des agents par règles déterministes** : AWS Greenlight traduit des règles écrites en langage naturel en logique appliquée par un moteur extérieur à l'agent, et fonctionne avec Kiro, Claude Code et Codex. C'est un garde-fou hors du modèle, là où Agent 365 misait sur l'inventaire et le score de risque.
- **Une passerelle qui choisit le modèle le moins cher** : Amazon Bedrock Gateway centralise les appels vers Bedrock et d'autres fournisseurs, journalise qui appelle, plafonne les dépenses par utilisateur, équipe ou application et peut router automatiquement. Le FinOps IA devient une brique de la plateforme, ce qui menace les spécialistes (OpenRouter, Portkey, Azure AI Gateway).
- **Un modèle à poids ouverts présenté par le coût par tâche réussie** : Amazon Ergo (MoE, 1 100 milliards de paramètres, 55 milliards actifs) à 1 $ / 3 $ le million de jetons ; selon le banc d'essai interne d'AWS, il reste derrière Claude Opus 5.5 mais coûte dix fois moins par tâche réussie et va 3,5 fois plus vite.
- **Des briques pour faire travailler les agents sur des données réelles sans risque** : « branches » Aurora (copie isolée de la production par agent), graphe métier AWS Context gratuit, dialecte SQL de DuckDB généralisé après le rachat de DuckLabs.
- **Un constat d'échec en creux** : selon une enquête auprès de plus de 2 000 DSI citée par AWS, les cas d'usage ont quadruplé sans que le taux de réussite progresse.

## 3. Résumé
L'article part du changement de discours d'AWS : passer de la fabrication d'agents à leur encadrement. Matt Garman ouvre la keynote en citant les freins (confidentialité, sécurité, coûts imprévisibles, fiabilité) et une enquête auprès de plus de 2 000 DSI : les cas d'usage ont quadruplé, pas le taux de réussite. Il qualifie les agents de « nouveaux super-utilisateurs » des services AWS. Premier bloc, la gouvernance : Greenlight (règles déterministes), IAM for Agents (une identité par agent et sous-agent, tracée dans CloudTrail), AWS Assurance (preuves pour NIS2 et DORA), Continuum Security for Agents (contrôle des paquets et serveurs MCP, détection d'agents sur les trois clouds), Bedrock Guardrails qui vérifie les actions avant exécution ; l'auteur met chaque brique en regard de son équivalent Microsoft ou Google. Deuxième bloc, les coûts : le modèle Ergo, nettement moins cher que GPT-6.2 Sol et Claude Opus 5.5, face à Mistral Large 4 ; Matt Wood affirme qu'aucun modèle ouvert américain n'est compétitif, ce que l'auteur nuance (Meta, OpenAI) ; puis Bedrock Gateway, que JPMorgan voit comme un risque pour les spécialistes de la passerelle IA. Bedrock accueille aussi Claude Managed Agents et GPT-6 Cyber. Troisième bloc, les données : Aurora « agent-ready », AWS Context, DuckDB. Quatrième bloc, le silicium : Graviton5, Trainium3SR, Trainium4 en 2027 (dont la conception a été optimisée par un essaim d'agents, +30 % d'efficacité énergétique en moins d'une semaine selon Ron Diamant), instances Nvidia Vera Rubin et Claude On-Premises. Cinquième bloc, le poste de travail : Quick et Kiro (équipages d'agents partagés avec budget d'inférence, langage de gouvernance qui peut désactiver le mode « YOLO », export OpenTelemetry), avec une licence groupée envisagée à 20 $ par mois. L'auteur conclut sur les trois stratégies des hyperscalers et sur les limites : beaucoup de préversions, Trainium4 pas avant 2027, Ergo optimisé pour les puces Amazon, et la question de ce que la « tour de contrôle » prélèvera sur chaque requête.

## 4. Citations et noms
**Citations** :
- Les agents sont les « nouveaux super-utilisateurs » des services AWS, Matt Garman
- Le risque de dépendance se déplace vers la gouvernance : reste à savoir ce que la tour de contrôle prélèvera sur chaque requête, Laurent Delattre (paraphrase de la conclusion)

**Noms cités** :
- *Matt Garman* : PDG d'AWS, ouvre la keynote sur les freins à l'adoption des agents.
- *Matt Wood* : directeur IA et technologie d'AWS, affirme l'absence de modèle ouvert américain compétitif.
- *Ron Diamant* : source sur la conception de Trainium4 optimisée par des agents.
- *AWS Greenlight, IAM for Agents, AWS Assurance, Continuum Security for Agents, Bedrock Guardrails* : briques de gouvernance et de sécurité des agents.
- *Amazon Ergo* : premier modèle maison à poids ouverts d'Amazon, orienté code et tâches agentiques longues.
- *Amazon Bedrock Gateway* : passerelle multi-fournisseurs avec plafonds de dépenses et routage par coût.
- *AWS Context, Aurora, DuckDB (DuckLabs)* : briques de données pour les agents.
- *Kiro (Shared Kiro Crews, Kiro Governance Language), Quick* : outils de développement et bureautique agentique.
- *Microsoft (Ignite, Agent 365, Entra Agent ID, Microsoft IQ), Google Cloud (NEXT, Agent Identity, Knowledge Catalog)* : équivalents concurrents.
- *Mistral Large 4, GPT-6.2 Sol, Claude Opus 5.5, Muse Spark Open, GPT-OSS* : modèles de comparaison.
- *OpenRouter, Vercel, Requesty, Portkey, Azure AI Gateway* : spécialistes de la passerelle IA menacés.
- *JPMorgan* : analystes qui voient un risque pour ces spécialistes.

## 5. Mots-clés
agents IA, gouvernance IA, FinOps, routage de modèles, dépendance fournisseur, modèles ouverts

## Lecture CPO
- **Implications** :
  - Pour un produit à base d'agents, prévoir dès la conception l'identité de l'agent, des règles vérifiables hors du modèle et des plafonds de coût : les trois hyperscalers en font désormais des briques standard, les clients les exigeront.
  - Raisonner en coût par tâche réussie plutôt qu'en prix du jeton pour arbitrer entre modèles, mais refaire la mesure sur ses propres tâches : les chiffres d'Ergo viennent du banc d'essai d'AWS.
  - Au niveau portefeuille, le choix d'une « tour de contrôle » des agents (AWS, Microsoft, Google) engage plus durablement que le choix d'un modèle : le traiter comme une décision d'architecture, avec une stratégie de sortie.
  - Les produits qui vendent de la passerelle ou du routage IA voient leur différenciation absorbée par la plateforme.
- **Fiabilité** : annonces d'éditeur relayées par une rédaction qui les compare aux concurrents et liste les limites ; l'enquête auprès de 2 000 DSI et les performances d'Ergo sont des chiffres d'AWS sans méthodologie publiée.
- **Maturité** : Tendance émergente : la couche de contrôle des agents s'installe chez les trois hyperscalers, mais la plupart des briques sont en préversion.
- **Réutilisation** : présentation client comparant les trois stratégies (par le haut, vertical, par le bas) avec la fiche Ignite ; post LinkedIn « la dépendance se déplace du modèle vers la gouvernance » ; table ronde DSI sur le coût par tâche réussie.
