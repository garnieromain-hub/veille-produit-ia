# Mistral AI victime d'une intrusion dans les environnements de travail de son agent Vibe

**Référence** : Guillaume Perissat, IT for Business, 28 décembre 2026, article d'actualité, https://www.itforbusiness.fr/intrusion-mistral-ai-agent-vibe-111539

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Un tiers a accédé début novembre à des environnements d'exécution (« sandboxes ») de l'agent de code Vibe de Mistral AI, où se trouvaient code source, historiques d'échanges et jetons GitHub. Mistral a prévenu ses clients sept semaines plus tard, quand les journaux Git, conservés sept jours, avaient disparu : il ne sait pas précisément ce qui a été copié.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Palo Alto, les agents IA et l'accès au cloud](2026-11-30-lmi-palo-alto-agents-ia-acces-cloud.md) (agents agissant sous l'identité des développeurs, actions impossibles à reconstituer), la fiche [Databricks, npm et les agents](2026-11-26-itsocial-databricks-npm-agents.md) (risque de chaîne d'approvisionnement) et les fiches Mistral centrées sur la souveraineté ([Crédit Agricole](2026-12-05-itforbusiness-credit-agricole-gajda-mistral.md), [CMA CGM](2026-12-15-lemagit-cma-cgm-flotte-agents.md)).
- **Un incident réel chez un éditeur d'agent, pas un scénario** : les fiches précédentes décrivaient le risque en théorie ou par enquête ; ici l'environnement d'exécution hébergé par l'éditeur est la cible.
- **Le jeton GitHub comme actif exposé** : il permet de cloner, lire, pousser et ouvrir des pull requests, dans la limite des droits de l'utilisateur et de l'application GitHub de Mistral, droits souvent plus larges que nécessaire.
- **La rétention des journaux comme angle mort** : sept jours de journaux Git contre sept semaines avant notification ; la traçabilité promise par les fiches de gouvernance des agents dépend d'un réglage de rétention.
- **Un coup pour le récit souverain** : l'incident touche un acteur qui vend la confiance à l'État et à des industriels (BMW, Airbus, CMA CGM).

## 3. Résumé
Le 24 décembre, Mistral AI informe certains utilisateurs qu'un tiers non identifié a accédé sans autorisation à un nombre limité d'environnements de travail de Vibe, son agent. L'intrusion date des 3 et 4 novembre et touche les sandboxes, espaces temporaires dans le cloud où l'agent exécute ses tâches. Peuvent avoir été exposés le code source tiré de dépôts GitHub, des fichiers téléversés, les historiques d'échanges avec l'agent et des données d'authentification, dont des jetons GitHub. L'auteur détaille ce que ces jetons permettent et note que leurs droits, bornés à ceux de l'utilisateur et de l'application Mistral, sont souvent trop larges. Les journaux Git n'étant conservés que sept jours, les traces avaient disparu à la notification. Mistral dit avoir contenu l'incident « en quelques heures », révoqué les identifiants, coupé les environnements concernés, notifié les clients et mené une enquête indépendante avec des autorités non nommées. Restent inconnus la date de découverte, le mode opératoire, le nombre de clients touchés et les données exfiltrées. L'article replace l'incident dans le positionnement souverain de Mistral et ses partenariats publics et industriels. Sources citées : The Hacker News, notes de version de Mistral, cyberattaque.org.

## 4. Citations et noms
**Citations** :
- Mistral affirme avoir contenu l'incident « en quelques heures » (Mistral AI, cité par IT for Business)

**Noms cités** :
- *Mistral AI, Vibe* : éditeur et agent de code dont les sandboxes ont été visées.
- *GitHub* : plateforme dont les jetons d'accès ont pu être dérobés.
- *The Hacker News, AFP, cyberattaque.org* : sources de l'information.
- *BMW, Airbus, CMA CGM* : clients industriels cités pour le contexte de confiance.

## 5. Mots-clés
sécurité, agents IA, identité des agents, souveraineté, gestion des incidents

## Lecture CPO
- **Implications** :
  - Avant de brancher un agent de code hébergé sur les dépôts : jetons à droits minimaux et à durée courte, dépôts sensibles exclus, application GitHub restreinte.
  - Ajouter aux exigences fournisseur la durée de rétention des journaux et le délai de notification : sept jours de journaux ne permettent pas d'enquêter sur un incident découvert tard.
  - Pour un PM qui conçoit un produit agentique : l'environnement d'exécution et les secrets qu'il contient font partie du produit et de sa promesse de confiance.
- **Fiabilité** : journaliste ; faits issus de la communication de Mistral et de The Hacker News, nombreuses zones d'ombre reconnues par l'article ; pas d'enquête propre.
- **Maturité** : Signal faible : premier incident public de ce type chez un éditeur européen d'agents ; il annonce une catégorie de risques qui va se répéter.
- **Réutilisation** : exemple concret en présentation client (gouvernance des agents de code, choix d'un agent hébergé) ; table ronde souveraineté : souverain ne veut pas dire sûr ; thème « l'agent comme produit » (la sandbox comme composant du produit).
