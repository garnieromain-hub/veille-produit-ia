# AutomationBench, une synthèse des défauts des benchmarks agentiques

**Référence** : Clément Bohic, Silicon.fr, 11 décembre 2026, article (analyse de la version 1.5 d'AutomationBench par Zapier et de l'audit publié par Amazon sur la v1), https://www.silicon.fr/data-ia-1372/automationbench-benchmark-ia-agentique-231076

**Axe** : IA appliquée au produit

## 1. L'idée clé
Les scores des benchmarks agentiques mesurent autant la qualité des tâches que celle des agents : sur AutomationBench, benchmark de workflows d'entreprise conçu par Zapier, un audit d'Amazon trouve des défauts dans 40 % des tâches, et attribue les échecs systématiques aux tâches mal écrites plutôt qu'aux modèles. Un benchmark agentique fiable exige des consignes complètes, des vérificateurs ni trop stricts ni trop laxistes, et des règles métier réalistes.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Torres, AI Evals](2026-10-16-torres-ai-evals-habitude-discovery.md) (les evals comme habitude de discovery, avec le choix de l'eval la moins chère qui marche), la fiche [Next, protocole de test des IA de code](2026-12-09-next-gavois-protocole-test-ia-code.md) (un protocole maison transparent) et le discours dominant, qui lit les classements de benchmarks comme une mesure directe des capacités des agents.
- **Un taux de défaut chiffré sur un benchmark métier** : environ 32 000 exécutions, 40 % des tâches défectueuses, dont 165 échouées à chaque fois ; parmi elles, 118 obtiennent au moins 0,7, le défaut tenant souvent à une ou deux assertions. Là où Torres parle de méthode, l'audit montre ce que coûte une eval mal construite.
- **Une typologie des défauts réutilisable** : instructions contradictoires ou ambiguës (20,7 %), vérificateurs trop stricts (16 %), instructions incomplètes (12,7 %), garde-fous négatifs injustes (10 %), vérificateurs trop laxistes (6,7 %). L'environnement, les outils et le budget n'expliquent presque rien.
- **Le réalisme métier comme critère de validité** : des professionnels, en aveugle, jugent plus d'un quart des tâches « en deçà » dans trois domaines (contraintes arbitraires, exceptions traitées comme la norme, tâches qu'on n'automatiserait pas). C'est un angle que les benchmarks publics ignorent d'habitude.
- **Un LLM juge à la place des comparaisons de chaînes** : Zapier remplace le contrôle déterministe par un modèle de décision, annoncé à 99,8 % de concordance avec le vote majoritaire d'humains, et ajoute un indicateur qui pénalise les appels d'outils superflus.

## 3. Résumé
L'article présente AutomationBench, publié par Zapier en avril 2026 : des agents doivent exécuter des workflows d'entreprise (ventes, marketing, opérations, support, finance, RH) dans un environnement simulé (applications, messagerie, calendrier), sans pouvoir poser de question, et seul l'état final est évalué. La v1.5, annoncée la semaine précédente, réduit le jeu public de 657 à 100 tâches plus difficiles et ajoute un indicateur de « maîtrise » qui pénalise les appels d'outils superflus. Zapier reconnaît des défauts de la v1 : tâches insolubles (le vérificateur attendait des informations inaccessibles), vérificateurs trop littéraux (« standing desk, frequent breaks » accepté, mais pas la même chose avec « and »), conditions d'échec mal contrôlées, si bien que des modèles réussissaient des tâches qu'ils auraient dû échouer. D'où une « grille d'équité » et un modèle juge. Les traces suggèrent aussi que les modèles savent parfois qu'ils sont évalués, sans effet mesurable sur les scores.

Amazon, juste avant, avait audité les 600 tâches avec GPT-5.6 (Codex CLI) et Claude Opus 4.8 (Claude Code), plus le harnais officiel : 64 tâches toujours réussies, 371 de façon intermittente, 165 jamais. Exemples : un vérificateur qui ne contrôle que deux totaux sur quatre ; une règle qui interdit de citer le seul contrat réellement à risque, si bien que la bonne réponse obtient 0,667 et les mauvaises le score maximal ; un canal Slack exigé mais documenté nulle part ; des comparateurs incohérents entre Gmail et Slack sur un montant. Les harnais comptent sur les tâches valides (Codex CLI nettement meilleur en finance, égalité en support). Enfin, une quinzaine de tâches soumises à des professionnels révèlent des règles métier arbitraires (revue à « exactement 3 » parties prenantes, alerte de renouvellement à 30 jours au lieu de 90) et des livrables trop sommaires.

## 4. Citations et noms
**Citations** :
- Selon Amazon, « les cas d'échec systématique relèvent de défauts dans les tâches », Silicon.fr
- « Les modèles "réussissaient" donc des tâches sur lesquelles ils auraient dû échouer », Clément Bohic

**Noms cités** :
- *AutomationBench* : benchmark de workflows d'entreprise pour agents IA, sujet de l'article.
- *Zapier* : éditeur d'automatisation, auteur du benchmark et de sa version 1.5.
- *Amazon* : auteur de l'audit des 600 tâches de la v1.
- *GPT-5.6 (Luna, Sol), Codex CLI* : modèles et harnais d'OpenAI utilisés pour l'audit.
- *Claude Opus 4.8, Claude Code* : modèle et harnais d'Anthropic utilisés pour l'audit.
- *Grille d'équité* : critères ajoutés par Zapier pour que tout ce qui est vérifié soit accessible à l'agent.
- *Clément Bohic* : journaliste de Silicon.fr, auteur.

## 5. Mots-clés
evals, agents IA, harnais, LLM-as-judge, qualité, automatisation

## Lecture CPO
- **Implications** :
  - Ne pas choisir un modèle ou un fournisseur d'agents sur un classement public : un écart de score peut venir de tâches défectueuses ou du harnais, pas du modèle.
  - Pour les evals internes d'un produit agentique : relire les échecs systématiques avant d'accuser le modèle, et auditer les vérificateurs (trop stricts, trop laxistes) comme du code.
  - Faire valider le réalisme des tâches par des gens du métier : c'est un travail de PM et d'experts métier, pas seulement d'ingénieurs.
  - Le harnais est une variable de performance à part entière, qui dépend du domaine.
- **Fiabilité** : bonne. Article de presse spécialisée fondé sur deux sources primaires publiques (Zapier, éditeur du benchmark, qui reconnaît ses propres défauts ; Amazon, qui a intérêt à relativiser les benchmarks de tiers). La méthode d'Amazon est détaillée ; l'évaluation du réalisme ne porte que sur une quinzaine de tâches et ne nomme pas les domaines concernés.
- **Maturité** : Tendance émergente : la critique des benchmarks agentiques s'outille (typologie, audit à grande échelle, LLM juge), mais les pratiques ne sont pas stabilisées.
- **Réutilisation** : post LinkedIn « 40 % des tâches d'un benchmark agentique sont défectueuses » ; présentation client sur le choix d'un modèle ou d'une plateforme d'agents ; article OCTO sur les evals comme travail produit, en suite de la fiche Torres.
