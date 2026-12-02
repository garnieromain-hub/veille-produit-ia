# RPA ou agent IA ? Quelle technologie choisir pour automatiser quelle tâche ?

**Référence** : Sophonie Koboude (responsable du Centre de compétences RPA et IA d'Enedis), LeMagIT, 1er décembre 2026, article de conseil (tribune d'expert), https://www.lemagit.fr/conseil/RPA-ou-agent-IA-Quelle-technologie-choisir-pour-automatiser-quelle-tache

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Une seule question distingue un robot d'un agent : qui choisit la prochaine action ? Si l'on peut dessiner le workflow à l'avance, un robot (éventuellement doté d'un LLM pour une étape) suffit, coûte moins cher et reste auditable. L'agent ne se justifie que quand le chemin ne peut pas être tracé, et l'avenir est une architecture hybride, pas le tout-agentique.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [What CIOs use to build an agentic enterprise](2026-11-27-cio-kerravala-entreprise-agentique.md) (l'entreprise agentique vue par les briques techniques) et le discours dominant, qui présente l'agent comme le successeur naturel du RPA.
- **Un critère de distinction simple et opératoire** : qui choisit la prochaine action, le développeur ou le modèle. Un workflow « bardé d'IA » reste un robot tant que le modèle ne décide pas de la suite. Ce critère coupe court à l'« agent washing ».
- **Un test avant de coder** : tenter de dessiner le workflow complet. S'il se dessine, un robot suffit.
- **Cinq questions de cadrage** (étapes listables, arbre de décision, contraintes de volume, de coût ou de délai, exigence d'audit, robot avec LLM testé d'abord) : un « oui » franc aux questions de contrainte ou d'audit tranche pour le robot.
- **L'arithmétique de la fiabilité** : à 95 % de réussite par étape, une chaîne de dix étapes n'aboutit qu'environ 6 fois sur 10 ; à 99 %, environ 9 fois sur 10. Combinée aux chiffres de consommation (agent environ 4 fois plus de tokens qu'une conversation, multi-agents environ 15 fois, selon Anthropic), elle donne un argument chiffré contre l'agent par défaut.

## 3. Résumé
L'autrice part de l'« agent washing » dénoncé par Gartner en juin 2025 : sur des milliers de fournisseurs qui se disent agentiques, environ 130 le seraient vraiment. Le mot « agent » est devenu un argument commercial. Elle propose un critère unique : qui choisit la prochaine action ? Dans un robot, le développeur fixe étapes, embranchements et arrêts, même si un LLM intervient dans une étape ; dans un agent, le modèle décide en cours de route quoi faire, quel outil appeler et quand s'arrêter (l'image du train sur ses rails contre le taxi qui adapte son itinéraire). Test pratique : dessiner le workflow avant de coder. Elle chiffre ensuite le prix de l'autonomie : environ 4 fois plus de tokens pour un agent et 15 fois plus pour un système multi-agents (chiffres Anthropic), un coût peu prévisible, une latence plus forte, et une fiabilité qui s'érode à chaque étape (95 % par étape donnent environ 60 % de réussite sur dix étapes). Viennent cinq questions de cadrage, puis cinq cas : remboursement e-commerce, extraction de clauses et FAQ à fort volume relèvent du robot (avec LLM ou routage) ; diagnostic de panne en production (chaque résultat détermine la requête suivante) et réclamation atypique (agent encadré derrière un routage, avec validation humaine) relèvent de l'agent. Conclusion : l'automatisation de demain est hybride.

## 4. Citations et noms
**Citations** :
- La question qui distingue robot et agent : « qui choisit la prochaine action ? », Sophonie Koboude.
- Un robot doté de LLM est « presque toujours le bon point de départ », Sophonie Koboude (cinquième question de cadrage).

**Noms cités** :
- *Sophonie Koboude* : autrice, responsable du Centre de compétences RPA et IA d'Enedis.
- *Gartner* : étude de juin 2025 sur l'« agent washing » (environ 130 fournisseurs authentiquement agentiques).
- *Anthropic* : source des multiplicateurs de consommation de tokens (4 fois pour un agent, 15 fois pour du multi-agents).
- *Agent washing* : rebaptiser « agent » un chatbot ou un robot RPA.
- *RPA* (automatisation robotisée des processus) : la technologie de référence face aux agents.

## 5. Mots-clés
agents IA, automatisation, autonomie des agents, coûts des tokens, gouvernance IA, conception de produits IA

## Lecture CPO
- **Implications** :
  - Dans le cadrage d'une fonctionnalité « agentique », poser la question « qui choisit la prochaine action ? » et faire le test du workflow dessinable avant de choisir l'architecture.
  - Intégrer le calcul de fiabilité composée (taux par étape puissance nombre d'étapes) dans les evals et les critères de mise en production.
  - Pour un portefeuille d'automatisations, garder le RPA là où l'audit exige des parcours identiques ; réserver les agents aux tâches à chemin imprévisible, derrière un routage.
  - Face aux éditeurs, utiliser le critère pour démasquer l'agent washing en achat.
- **Fiabilité** : praticienne d'un grand groupe (Enedis), sans produit à vendre ; propos pédagogique. Chiffres repris de sources tierces (Gartner, Anthropic) sans détail de méthode ; le calcul de fiabilité composée est arithmétique et vérifiable.
- **Maturité** : Pratique établie : la combinaison RPA plus LLM et le recours ciblé aux agents sont déjà la norme dans les centres d'excellence d'automatisation des grands groupes.
- **Réutilisation** : grille de décision en présentation client (les cinq questions) ; post LinkedIn « le train ou le taxi » avec le calcul 0,95 puissance 10 ; atelier de cadrage avec une équipe produit tentée par le tout-agentique.
