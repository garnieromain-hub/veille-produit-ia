# Agents IA en production : les trois grandes erreurs à éviter, selon OpenAI

**Référence** : Gaétan Raoul, LeMagIT, 31 décembre 2026, article (conseil), compte rendu de l'intervention de Matthieu Cordet (OpenAI) à l'événement GenerationAI, Paris La Défense, le 1er décembre 2026, https://www.lemagit.fr/conseil/Agents-IA-en-production-les-trois-grandes-erreurs-a-eviter-selon-OpenAI

**Axe** : IA appliquée au produit

## 1. L'idée clé
Les agents en production échouent moins à cause du modèle que de la façon dont on les pilote : consignes contradictoires qui laissent l'agent deviner, prompts et harnais recyclés d'un modèle à l'autre, évaluations négligées ou mal calibrées. La réponse est une discipline d'ingénierie : consignes modulaires et orthogonales, adaptation au modèle, evals construites à partir de la production avec les experts métier, le tout automatisé dans la chaîne de livraison.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Pimp my harness](2026-12-29-octo-pimp-my-harness-agents-md-skills-hooks.md) (AGENTS.md, skills, hooks pour les agents de code), la fiche [Le harnais pour gouverner les agents](2026-12-15-informatiquenews-harnais-gouverner-agents.md) et la fiche [AI Evals de Teresa Torres](2026-10-16-torres-ai-evals-habitude-discovery.md) (les evals comme habitude de discovery).
- **La dette de prompt comme premier mode d'échec** : chaque incident ajoute une règle, les prompts deviennent longs et contradictoires, et l'IA qui rédige désormais ses propres skills aggrave le problème. Le remède proposé est humain et collectif : relire le prompt avec les experts métier pour trancher les conflits.
- **Un prompt n'est pas portable** : les contournements conçus pour un ancien modèle peuvent devenir nuisibles, et un petit modèle (Luna) demande des règles explicites quand un grand (Astra) planifie à partir d'un objectif flou. Cela contredit l'idée répandue qu'on change de modèle comme on change de fournisseur.
- **Les trois pièges des evals** : données non représentatives de la production, saturation des scores après un changement de modèle, juge LLM mal calibré qui préfère l'empathie à l'utilité. Torres posait l'habitude ; ici on a les modes de défaillance.
- **Une méthode de calibration du LLM-as-a-Judge en trois étapes** : échelle discrète de 1 à 5, alignement de la distribution des notes sur les retours humains (y compris par un agent en boucle), test sur des réponses inédites.

## 3. Résumé
Matthieu Cordet, ingénieur IA appliqué chez OpenAI et ancien data scientist du BCG, définit d'abord l'agent : un modèle relié à des outils, exécuté en boucle, avec un harnais (outils, skills, MCP, mémoire, sandbox optionnelle) et un noyau qui vérifie autorisations et risques avant chaque appel d'outil. Constat de départ : sous la pression de livrer vite, avec des modèles qui changent sans cesse, les équipes ajoutent une règle à chaque échec et les prompts deviennent désordonnés. Première erreur : laisser l'agent deviner quelle règle ou quel outil utiliser, ce qui coûte du temps, des tokens et conduit à appliquer la mauvaise procédure, par exemple en suivi client. Il faut relire les consignes à la main, les découper en éléments courts et orthogonaux (chaque élément a un rôle distinct et documenté), et réunir équipes techniques et métier pour repérer et trancher les contradictions avant de tester. Deuxième erreur : changer de modèle sans adapter prompts et harnais. Chaque fournisseur entraîne ses modèles avec ses propres outils ; il faut privilégier les outils natifs et lire la documentation des fournisseurs. Troisième erreur : minimiser les évaluations, sans lesquelles on agit « à l'aveugle ». Cordet en fait la priorité numéro un, tout en pointant trois pièges (représentativité, saturation, juges mal calibrés) et en détaillant la calibration d'un juge LLM en trois étapes. Il ajoute des optimisations (cache, effort de raisonnement, mode WebSocket au-delà de 20 outils) et conclut sur l'automatisation : un hook vérifie à chaque commit que les prompts respectent les standards, les échecs alimentent le ticketing, les retours utilisateurs mettent à jour jeux de test et juges, ce qui forme la base d'une « usine agentique ».

## 4. Citations et noms
**Citations** : propos rapportés au style indirect ; formule reprise de l'intervenant :
- sans évaluations, on agit « à l'aveugle », Matthieu Cordet (OpenAI), rapporté par Gaétan Raoul

**Noms cités** :
- *Matthieu Cordet* : ingénieur IA appliqué chez OpenAI, auteur des recommandations.
- *OpenAI (API Responses, Codex, modèles Luna et Astra)* : contexte technique ; Luna et Astra illustrent des modèles de tailles différentes qui demandent des consignes différentes.
- *BCG* : ancien employeur de Cordet.
- *Anthropic* : sa documentation est citée comme exemple de fragmentation quand skills et prompts se multiplient.
- *GenerationAI* : événement où l'intervention a eu lieu.
- *LLM-as-a-Judge* : technique d'évaluation par un modèle juge, dont l'article détaille la calibration.
- *Usine agentique* : processus semi-supervisé qui relie evals, ticketing et retours utilisateurs.

## 5. Mots-clés
agents IA, evals, harnais agentique, mise en production, qualité, ingénierie du contexte

## Lecture CPO
- **Implications** :
  - Traiter les prompts et skills comme du code : revue, modularité, contrôle automatique à chaque commit, et un responsable produit qui arbitre les règles métier contradictoires.
  - Chiffrer dans chaque changement de modèle un coût d'adaptation (prompts, harnais, evals) au lieu de le présenter comme une simple bascule.
  - Construire les jeux d'évaluation à partir des données de production et des experts métier ; surveiller la saturation des scores et calibrer les juges LLM sur les retours utilisateurs.
  - Le PM a un rôle direct : les contradictions d'un prompt sont souvent des arbitrages métier non faits.
- **Fiabilité** : ingénieur d'OpenAI qui recommande notamment les outils natifs du fournisseur (intérêt commercial) ; conseils de praticien, sans chiffres ni cas client détaillés. Compte rendu journalistique fidèle mais sans recul critique.
- **Maturité** : Pratique établie pour les équipes avancées (evals, prompts modulaires) ; la calibration des juges LLM et l'« usine agentique » restent une tendance émergente.
- **Réutilisation** : article OCTO ou présentation client sur l'industrialisation des agents (trois erreurs, trois remèdes) ; post LinkedIn « Chaque incident ajoute une règle à votre prompt : c'est votre nouvelle dette technique ».
