# Gemini Agent : la riposte de Google à Claude et ChatGPT dans l'entreprise

**Référence** : Benjamin Polge, Journal du Net, 9 décembre 2026, article (annonce produit de Google), https://www.journaldunet.com/intelligence-artificielle/1560059-gemini-agent-la-riposte-de-google-a-claude-et-chatgpt-dans-l-entreprise/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Google lance dans Workspace un agent autonome « universel » qui travaille sur des buts pendant des heures, et des « minis d'équipe », agents partagés dotés de leur propre compte, e-mail, Drive et agenda. La bataille des suites de travail se joue désormais sur l'agent, vendu au siège et piloté au « coût par résultat » plutôt qu'au prix du token.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Ignite 2026, entreprise agentique](2026-11-26-itforbusiness-ignite-2026-entreprise-agentique.md) (Copilot devient l'environnement de travail), la fiche [Amazon Quick](2026-12-02-itforbusiness-amazon-quick-bureautique-agentique.md) (AWS relance sa bureautique agentique) et la fiche [Copilot Cowork, valeur métier](2026-11-24-silicon-copilot-cowork-valeur-metier.md).
- **L'agent comme collègue avec une identité** : les minis d'équipe ont un compte Workspace, une adresse e-mail, un Drive, un agenda et un ordinateur cloud, ne voient que ce qui leur est partagé et apprennent des retours de l'équipe. Les annonces Microsoft et AWS parlaient d'agents dans la suite ; ici l'agent devient un membre de l'organisation, avec ses droits propres.
- **Une suite ouverte aux modèles concurrents** : les administrateurs peuvent activer Claude Opus 5.5 et Sonnet 5.5 dès le lancement, les modèles d'OpenAI en préversion. Le modèle devient un composant interchangeable de l'agent.
- **Le « coût par résultat atteint »** : Thomas Kurian déplace l'argument commercial du prix du token vers le résultat, alors même que Google double le prix des tokens d'entrée de deux modèles dans son API (de 2 à 4 $ par million). Le discours et la grille tarifaire divergent.
- **Sécurité et exécution intégrées** : machine virtuelle éphémère par tâche, pare-feu agentique (Agent Gateway), filtrage des injections de prompt (Model Armor), traces journalisées, console d'administration unifiée.

## 3. Résumé
L'article part du rattrapage de Google sur l'IA générative grand public avec Gemini 4, salué pour le code, puis présente Gemini Agent, déployé dans le monde entier, France incluse : disponible tout de suite pour les nouveaux clients Workspace, dans les semaines qui viennent pour les autres. L'agent travaille sur des buts, sans solliciter l'utilisateur, plusieurs heures si besoin, avec mémoire, contexte et skills ; il est accessible sur mobile et dans Slack, une application desktop est prévue. Chaque tâche tourne dans une VM éphémère, sous Agent Gateway et Model Armor, avec journalisation. Il est optimisé pour Gemini 4 Neon, route vers Argon ou Hydrogen selon la complexité, et peut utiliser des modèles tiers. Il se connecte à BigQuery, Jira, M365, SharePoint, Teams, Salesforce, ServiceNow, Slack et au protocole MCP.

Viennent ensuite les minis : agents spécialisés configurés en langage naturel pour une tâche récurrente, et minis d'équipe, présentés comme des « collègues de travail numériques » partagés (en préversion). Côté commercial, tout est inclus dans les abonnements Workspace Business et Enterprise et dans deux nouvelles formules, Team Standard et Team Premium, à quotas variables et prix non communiqué. Google revendique plus de 60 % de hausse de l'usage quotidien d'Antigravity et plus de 100 millions de licences d'IA au travail vendues. Bémol : le doublement du prix des tokens d'entrée de Gemini 4 Carbon et Argon, et bientôt de Gemini 3.8 Flash, irrite les développeurs. Sundar Pichai promet enfin « bientôt » un agent personnel grand public.

## 4. Citations et noms
**Citations** :
- L'objectif est d'optimiser le « coût par résultat atteint » plutôt que le prix brut du token (Thomas Kurian, reformulé par le JDN)

**Noms cités** :
- *Google, Gemini Agent, Google Workspace* : éditeur et produit annoncé.
- *Minis, minis d'équipe* : agents spécialisés et agents partagés dotés d'une identité dans Workspace.
- *Thomas Kurian* : CEO de Google Cloud, porte l'argument du coût par résultat.
- *Sundar Pichai* : CEO de Google, annonce une déclinaison grand public.
- *Gemini 4 (Neon, Argon, Hydrogen, Carbon), Gemini 3.8 Flash* : modèles utilisés par l'agent ou concernés par la hausse de prix.
- *Agent Gateway, Model Armor* : briques de sécurité (pare-feu agentique, filtrage des injections).
- *Antigravity* : environnement de développement agentique de Google.
- *OpenAI (ChatGPT), Anthropic (Claude, Claude Opus 5.5, Sonnet 5.5, Cowork)* : concurrents, dont les modèles peuvent être activés dans Gemini Agent.
- *MCP* : protocole d'intégration des outils.

## 5. Mots-clés
agents IA, bureautique agentique, identité des agents, tarification IA, gouvernance des agents

## Lecture CPO
- **Implications** :
  - Les trois grandes suites (Microsoft, Google, AWS) ont désormais leur agent de travail : le choix devient un arbitrage de portefeuille et d'écosystème, plus une expérimentation.
  - L'agent doté d'un compte, d'un e-mail et d'un Drive pose des questions de gestion des identités, des habilitations et de responsabilité qu'il faut trancher avant le déploiement.
  - Pour les équipes produit qui conçoivent des agents : le modèle de référence du marché devient « but, exécution longue, VM éphémère, garde-fous, traces », avec modèles interchangeables.
  - Pour la DSI : la promesse du « coût par résultat » ne dispense pas de suivre le prix unitaire, qui peut monter (doublement des tokens d'entrée).
- **Fiabilité** : article de presse sur une annonce d'éditeur ; chiffres (100 millions de licences, +60 % d'Antigravity) fournis par Google, non vérifiés ; prix des nouvelles formules non communiqués ; le journaliste signale la hausse de prix de l'API.
- **Maturité** : Tendance émergente : produit disponible, mais les minis d'équipe sont en préversion et les usages restent à prouver.
- **Réutilisation** : thème « l'agent comme produit » (l'agent comme collègue doté d'une identité) ; présentation DSI comparant les agents de Microsoft, Google et AWS ; post LinkedIn sur le « coût par résultat » face à la hausse du prix des tokens.
