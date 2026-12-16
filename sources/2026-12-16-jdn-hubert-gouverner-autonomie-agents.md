# En 2027, le véritable défi des DSI ne sera plus de déployer des agents IA, mais de les gouverner

**Référence** : Michel Hubert (Planète-IT), Journal du Net, 15 décembre 2026, chronique, https://www.journaldunet.com/intelligence-artificielle/1560419-en-2027-le-veritable-defi-des-dsi-ne-sera-plus-de-deployer-des-agents-ia-mais-de-les-gouverner/

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Avec les agents, l'entreprise ne se contente plus d'automatiser : elle délègue. L'objet de la gouvernance n'est donc plus l'outil mais l'autonomie elle-même, accordée à chaque agent par un mandat opérationnel révocable. L'humain passe de l'exécution (« Human Operated ») à la définition des règles de délégation (« Human Governed »), et la maturité se mesure à la pertinence de l'intervention humaine, non à son absence.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Harnais d'IA pour gouverner les agents](2026-12-15-informatiquenews-harnais-gouverner-agents.md) (identité, privilèges, révocation appliqués dans le harnais), la fiche [Capgemini TechnoVision, autonomie en 2027](2026-12-15-lmi-capgemini-technovision-autonomie-ia.md) (superviser à plusieurs niveaux, confiner un agent qui dérive), la fiche [CMA CGM et sa flotte d'agents](2026-12-15-lemagit-cma-cgm-flotte-agents.md) (gouvernance graduée selon le risque) et la fiche [Overby, rôle du DSI en 2027](2026-12-15-cio-overby-role-dsi-2027.md) (gouvernance des agents du lancement au retrait). Le discours dominant est déjà là : l'autonomie se gradue selon le risque et il faut pouvoir couper un agent.
- **Le mandat opérationnel comme objet formel** : cinq rubriques par agent (mission et objectifs, accès aux données et outils, décisions prises seul, seuils de risque déclenchant l'humain, traçabilité, arrêt et réversibilité). Les fiches précédentes listaient des garde-fous techniques ; ici, c'est un document de délégation de pouvoir, réévaluable et révocable, proche d'une fiche produit d'agent.
- **« Human Operated » vers « Human Governed »** : formulation nette du déplacement du rôle humain, avec une liste de compétences associées (politiques d'autonomie, évaluation des comportements agentiques, ingénierie du contexte, gestion des risques, supervision multi-agents) et le DSI en « architecte de la délégation numérique ».
- **Des indicateurs de maîtrise plutôt que de volume** : fiabilité des décisions, fréquence des interventions humaines, coût réel, part d'actions réversibles, conséquences des erreurs. Les fiches du 15/12 ne proposaient pas de tableau de bord ; celle-ci écarte explicitement le nombre d'agents et les heures économisées.
- **Le « shadow AI agentique »** : la prolifération d'agents vue comme plus dangereuse que le shadow IT, parce qu'elle porte sur des capacités d'action et pas seulement sur des données. Le reste (plan de contrôle, limiter le rayon d'impact, suspendre un agent) est une redite.

## 3. Résumé
L'auteur part du passage de l'assistance à la délégation : la première vague d'IA générative laissait la décision à l'humain, l'agent interprète, planifie, agit et s'adapte, comme un agent de supervision d'infrastructure qui détecte, corrige et vérifie seul. Il montre ensuite que les principes classiques de gouvernance (séparation des responsabilités, identités, contrôle des changements, auditabilité) restent valables, mais que leurs modalités ne tiennent plus : qui valide un changement initié par un agent, comment auditer une chaîne de décisions entre agents, à qui attribuer la responsabilité ? La tension centrale : valider chaque action recrée des goulets, ne rien valider crée des risques. Sa réponse : faire de l'autonomie un objet de gouvernance, graduée selon le risque, de la recommandation à l'exécution autonome dans un périmètre maîtrisé, et formalisée dans un mandat opérationnel par agent. Il décrit ensuite le « plan de contrôle agentique » que la DSI doit tenir (identités, permissions, interactions, coûts, actions, détection d'anomalies, suspension) pour éviter un shadow AI agentique. Il décrit le passage de « Human Operated » à « Human Governed » et les compétences qui en découlent. Il propose enfin des indicateurs de maîtrise et conclut que la différenciation viendra de l'intégration au SI, d'un contexte fiable et de la maîtrise des effets, pas du nombre d'agents créés.

## 4. Citations et noms
**Citations** :
- « L'entreprise ne se contente plus d'automatiser. Elle commence à déléguer. », Michel Hubert
- « L'entreprise agentique ne sera pas celle qui aura supprimé l'humain de ses processus. », Michel Hubert

**Noms cités** :
- *Michel Hubert (Planète-IT)* : chroniqueur, auteur de la thèse ; sa fonction n'est pas précisée.
- *Mandat opérationnel* : document de délégation par agent, en cinq rubriques.
- *Plan de contrôle agentique* : couche de supervision des identités, permissions, coûts et actions des agents.
- *Shadow AI agentique* : prolifération d'agents non maîtrisés, comparée au shadow IT.
- *Human Operated / Human Governed* : passage de l'humain exécutant à l'humain qui fixe les règles.

## 5. Mots-clés
gouvernance des agents, autonomie des agents, supervision humaine, rôle du dsi, shadow ia, mesure de la valeur

## Lecture CPO
- **Implications** :
  - Adopter le mandat d'agent comme livrable obligatoire avant mise en production : il se rapproche d'une fiche produit (mission, périmètre, seuils, sortie) et donne au propriétaire de l'agent un objet à faire évoluer.
  - Revoir les tableaux de bord des initiatives agentiques : remplacer « nombre d'agents » et « heures gagnées » par fréquence d'intervention humaine, part d'actions réversibles et coût réel.
  - Intégrer les compétences « Human Governed » (politiques d'autonomie, évaluation des comportements) aux plans de montée en compétences des PM et des équipes run.
- **Fiabilité** : chronique d'opinion, sans chiffres ni exemples d'entreprises ; l'auteur n'est pas présenté (fonction inconnue). Construction claire mais purement argumentative.
- **Maturité** : Tendance émergente : le vocabulaire (mandat, plan de contrôle, gradation de l'autonomie) converge entre plusieurs sources de la même semaine, sans retour d'expérience mesuré.
- **Réutilisation** : article OCTO « l'agent comme produit » (le mandat comme fiche produit de l'agent) ; post LinkedIn « de Human Operated à Human Governed » ; présentation client DSI avec la grille des cinq indicateurs de maîtrise, à croiser avec les chiffres Gravitee de la fiche harnais.
