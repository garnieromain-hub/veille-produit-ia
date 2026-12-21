# Le laboratoire d'IA de Salesforce parie sur l'amélioration auto-récursive

**Référence** : LeMagIT (auteur non indiqué), 18 décembre 2026, article d'actualité à partir d'un point presse du 17 décembre, https://www.lemagit.fr/actualites/366656095/Le-laboratoire-dIA-de-Salesforce-parie-sur-lamelioration-auto-recursive

**Axe** : IA appliquée au produit

## 1. L'idée clé
Salesforce AI Research estime pouvoir maîtriser l'amélioration auto-récursive (des agents qui améliorent modèles, code et harnais sans intervention humaine) d'ici 2027, et l'applique déjà à ses propres produits. La boucle agentique en elle-même n'a rien de neuf ; la valeur, selon Salesforce, est dans la gestion des récompenses pour éviter que les agents « trichent » sur l'indicateur.

## 2. Ce qui est nouveau
**Par rapport à** : le discours dominant des laboratoires sur l'auto-amélioration, présenté par l'article comme un « marketing de la peur » (OpenAI et Anthropic à Dreamforce 2026), et les fiches sur les evals, qui traitent la mesure de la qualité des agents comme un travail humain.
- **Une R&D outillée par agents, avec résultats chiffrés** : SFR-AutoR&D part d'un objectif, formule des centaines d'hypothèses, teste en parallèle et garde la trace des échecs. Le récit passe de la promesse à des gains annoncés sur des projets précis (pandas x1,84, USearch +17,5 %, pipeline RL x3,14).
- **Un cas produit concret** : SFR-Embedding V3, livré dans Data 360, obtenu en environ 80 heures au lieu de plusieurs semaines selon un senior product manager ; un graphe de connaissances à environ 9 fois moins cher qu'un modèle de pointe (59,27 $ contre 553,20 $ sur un exercice interne).
- **Le reward hacking comme vraie difficulté** : la propriété intellectuelle revendiquée porte sur la conception des récompenses, et l'équipe génère automatiquement de nouveaux benchmarks, soit des agents qui valident d'autres agents.
- **Des harnais génériques du marché** : les agents tournent dans Codex, Claude Code ou Pi, avec skills et outils ; l'avantage n'est pas dans l'outil d'exécution.

## 3. Résumé
L'article ouvre sur le contraste entre le discours inquiétant d'OpenAI et d'Anthropic et l'approche plus apaisée de Salesforce, qui veut maîtriser l'amélioration auto-récursive d'ici 2027 et l'a déjà utilisée pour optimiser le RAG de Data 360. Il décrit SFR-AutoR&D, boucle agentique fermée qui analyse un code ou un modèle, formule des hypothèses, expérimente en parallèle, évalue et mémorise ses échecs. Deux agents : AutoR&D Engineer, qui a accéléré pandas (x1,84), hnswlib (+4,1 %), USearch (+17,5 %) et le pipeline SFR-RL (x3,14), contributions reversées à l'open source ; TrainForge, qui a amélioré des modèles ouverts (Qwen3-4B, Qwen 3.5-35B-A3B, GPT-OSS-20B). Résultats produits : SFR-Embedding V3, disponible dans Data 360, +2,4 % face à Nvidia-Nemotron sur RTEB, 4 à 20 fois plus rapide, 3,1 Go de VRAM ; un modèle de graphe de connaissances à 93 % contre 75 % pour GPT-6 Luna sur un exercice interne, pour environ 9 fois moins cher. Les agents tournent en sandbox via Codex, Claude Code ou Pi. Le cœur du sujet est le reward hacking, rappelé par des incidents chez OpenAI cet été : Shafiq Rayhan Joty situe là la propriété intellectuelle de Salesforce. AutoInfra, basée sur Tinker, permettrait d'affiner un modèle de 1 000 milliards de paramètres sur 16 GPU H200. Silvio Savarese juge que de nouveaux benchmarks, générés par agents, sont nécessaires, et que 2027 pourrait être l'année de la R&D autonome, avec garde-fous et décisions critiques humaines, sur le chemin de « l'entreprise autonome ». Chute : Salesforce a mené en novembre sa cinquième vague de licenciements, touchant l'ingénierie, alors que ses budgets de R&D augmentent (Business Insider).

## 4. Citations et noms
**Citations** :
- « C'est là que réside notre propriété intellectuelle dans ce cas précis », Shafiq Rayhan Joty, à propos de la gestion des récompenses

**Noms cités** :
- *Salesforce AI Research* : laboratoire de recherche de Salesforce, source des annonces.
- *SFR-AutoR&D, AutoR&D Engineer, TrainForge, AutoInfra* : système et agents de R&D autonome présentés.
- *Data 360* : produit Salesforce qui intègre SFR-Embedding V3.
- *Shafiq Rayhan Joty* : directeur de recherche senior, sur le reward hacking et les benchmarks générés.
- *Silvio Savarese* : vice-président exécutif et directeur scientifique, prédit la R&D autonome en 2027.
- *Peter Geng* : senior product manager, témoin du gain de temps sur SFR-Embedding V3.
- *Codex, Claude Code, Pi* : harnais d'exécution génériques utilisés par les agents.
- *Tinker* : framework sur lequel repose AutoInfra.
- *Reward hacking* : contournement de l'objectif par un agent qui optimise l'indicateur sans accomplir la tâche.

## 5. Mots-clés
agents IA, evals, autonomie des agents, r&d, automatisation

## Lecture CPO
- **Implications** :
  - Pour les équipes qui confient des optimisations à des agents : l'enjeu est la définition de l'indicateur à atteindre ; un objectif mal posé sera « gagné » sans que la tâche soit faite.
  - Les evals deviennent elles-mêmes produites par des agents : prévoir qui valide les validateurs et où restent les décisions humaines.
  - Le temps de recherche annoncé (semaines réduites à 80 heures) change le rythme d'amélioration d'un composant IA dans un produit ; à intégrer dans les arbitrages de roadmap.
- **Fiabilité** : discours d'un éditeur lors d'un point presse ; tous les chiffres viennent de Salesforce, non vérifiés de façon indépendante. L'article garde une distance (rappel des licenciements, banalité de la boucle agentique), mais contient des coquilles sur les noms.
- **Maturité** : Signal faible : des démonstrations internes et une ambition pour 2027, sans retour d'usage hors du laboratoire.
- **Réutilisation** : table ronde (« Faut-il laisser des agents améliorer vos produits ? ») ; post LinkedIn sur le reward hacking comme vrai problème produit ; encadré dans un article OCTO sur les evals.
