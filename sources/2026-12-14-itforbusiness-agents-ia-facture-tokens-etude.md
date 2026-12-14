# IA agentique : la facture augmente ? On sait désormais pourquoi !

**Référence** : Laurent Delattre, IT for Business, 11 décembre 2026, article de vulgarisation d'une étude, https://www.itforbusiness.fr/agents-ia-facture-tokens-etude-111089. Étude source : Longju Bai, Jiaxin Pei, Erik Brynjolfsson, Alex Pentland, Rada Mihalcea et al. (Michigan, Stanford, MIT, Google DeepMind, Microsoft AI, All Hands AI), « How Do AI Agents Spend Your Money? Analyzing and Predicting Token Consumption in Agentic Coding Tasks », arXiv, v1 du 24 avril 2026, v4 du 10 décembre 2026, https://arxiv.org/abs/2604.22750

**Axe** : Investissement tech (IA appliquée au produit)

## 1. L'idée clé
La facture des agents IA grimpe parce qu'un agent relit sans cesse son propre historique : ce sont les tokens ingérés (surtout servis depuis le cache), pas les réponses, qui coûtent. La consommation varie énormément d'un modèle et d'une exécution à l'autre, sans lien avec la réussite, et les agents sont incapables d'estimer leur coût : il faut donc piloter le coût par tâche réussie et plafonner l'exécution, plutôt que choisir un modèle sur son prix au token.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Mota, le vrai coût des tâches IA](2026-12-09-cio-mota-doit-cout-par-tache-ia.md), qui citait déjà « environ 1 000 fois plus de tokens que le chat de code » et « jusqu'à 30 fois d'écart » (très probablement la même étude, alors de seconde main), la fiche [Uber et le budget IA des agents de code](2026-11-20-uber-budget-ia-reglages-agents-code.md) et la fiche [VentureBeat, Fable contre Opus](2026-11-24-venturebeat-test-correction-bugs-fable-opus.md) (coût par tentative réussie).
- **La source primaire, avec sa méthode** : 8 modèles, 500 tickets réels de SWE-bench Verified, 16 000 exécutions sur le harnais OpenHands. Les chiffres qui circulaient dans les fiches précédentes ont désormais une origine vérifiable et des auteurs identifiés (dont Brynjolfsson).
- **Le ratio 154 tokens entrants pour 1 sortant** : la « boule de neige » contextuelle explique la facture ; d'où le conseil concret de négocier le prix des lectures en cache, pas seulement celui des tokens d'entrée.
- **Les échecs coûtent le plus cher** : Kimi-K2 consomme environ 2 millions de tokens de plus sur les tâches ratées, contre moins d'un demi-million pour GPT-5 et GPT-5.2 ; près d'une action sur deux sur les fichiers est une répétition chez trois modèles. Argument pour apprendre aux agents à renoncer tôt.
- **L'auto-estimation du coût ne marche pas** : corrélation plafonnée à 0,39, sous-estimation systématique, et pour Sonnet 3.7 et 4 l'estimation coûte deux fois plus cher que le travail. D'où la thèse de Jiaxin Pei : la facturation au résultat bute sur cette imprévisibilité.
- **Un écart entre l'article et l'étude actualisée** : la v4 de l'étude couvre jusqu'à 12 modèles et plusieurs environnements, montre que le choix du harnais peut changer la consommation de plusieurs facteurs et l'ordre des modèles, et chiffre à environ 31 % le coût évitable grâce à une prédiction préalable (l'agent explore le dépôt avant d'estimer). L'article décrit plutôt la version initiale et ne reprend pas ce dernier résultat.

## 3. Résumé
L'article part du constat que la facture de l'IA agentique augmente et s'appuie sur une étude arXiv publiée au printemps puis actualisée, menée sur OpenHands avec huit modèles (trois générations de Claude Sonnet, GPT-5, GPT-5.2, Gemini 3 Pro, Kimi-K2, Qwen3-Coder) et 16 000 exécutions. Il en tire cinq enseignements. Un : une tâche agentique consomme environ 1 200 fois plus de tokens qu'une conversation de programmation, et la facture moyenne passe d'environ 2,3 centimes à 1,86 dollar ; le cache amortit sans supprimer. Les auteurs conseillent de co-développer avec un chatbot plutôt que de tout déléguer et de préserver l'apprentissage des juniors. Deux : 154 tokens entrants pour un sortant, l'essentiel venant des lectures en cache. Trois : les modèles consomment très différemment (GPT-5 environ 1 million de tokens pour 60 % de réussite, Sonnet 4.5 2,8 millions pour 72 %, Kimi-K2 plus de 3 millions pour moins de 55 %), jusqu'à un facteur 3 sur les mêmes problèmes résolus ; l'entreprise « n'achète pas de la réussite au token ». Quatre : une même tâche peut coûter jusqu'à 30 fois plus d'une exécution à l'autre, la performance plafonne et les échecs sont les plus coûteux. Cinq : les agents ne savent pas estimer leur coût. L'article en déduit quatre recommandations : une culture FinOps de l'agentique (coût par tâche réussie, plafonds d'itérations, détection des boucles, orchestration multi-modèles), des contrôles à l'exécution (budgets de tokens, limitation de l'historique renvoyé, jugée le levier le plus prometteur), la facturation à la consommation plutôt qu'au résultat avec le risque d'échec dans les contrats, et une gouvernance des agents comme menaces internes potentielles. Il conclut que les outils de Microsoft (Agent 365) et d'AWS (Bedrock Gateway, Strands Stash) plafonnent la dépense mais ne mesurent pas l'efficacité, et qu'aucun des deux ne publie de coût par tâche réussie.

## 4. Citations et noms
**Citations** :
- L'entreprise « n'achète pas de la réussite au token » (formule de l'article, Laurent Delattre).
- L'imprévisibilité de la consommation est le « goulet d'étranglement » de la facturation au résultat (propos de Jiaxin Pei rapportés par l'article).

**Noms cités** :
- *How Do AI Agents Spend Your Money?* : étude arXiv (2604.22750), source de tous les chiffres.
- *Jiaxin Pei* : co-auteur, cité sur la facturation au résultat et le paradoxe de Moravec.
- *Erik Brynjolfsson* : Digital Economy Lab de Stanford, co-auteur.
- *All Hands AI / OpenHands* : éditeur et framework open source servant de banc d'essai.
- *SWE-bench Verified* : 500 tickets réels de projets open source.
- *GPT-5, GPT-5.2, Claude Sonnet 3.7 / 4 / 4.5, Gemini 3 Pro, Kimi-K2, Qwen3-Coder* : modèles comparés (générations anciennes, ce que les auteurs reconnaissent).
- *Paradoxe de Moravec* : ce qui est simple pour un humain peut être difficile pour un agent.
- *Gartner, Forrester* : anticipent le FinOps de l'agentique pour 2027.
- *Microsoft Agent 365, AWS Bedrock Gateway, Strands Stash* : outils de plafonnement et d'allègement du contexte.

## 5. Mots-clés
coûts des tokens, finops, coût par tâche, agents IA, routage de modèles, tarification au résultat

## Lecture CPO
- **Implications** :
  - Pour un produit agentique, mesurer le coût par tâche réussie (échecs inclus) et le faire rejouer sur ses propres cas à chaque nouveau modèle : les classements publics ne transposent pas.
  - Concevoir des garde-fous dans le produit : plafond d'itérations, détection des boucles, abandon précoce, historique tronqué. Ce sont des choix de conception, pas seulement de l'exploitation.
  - Prudence sur la tarification au résultat de ses propres produits IA : si le coût d'une tâche varie de 1 à 30, la marge devient imprévisible.
  - Côté achats, négocier le prix des lectures en cache et intégrer le risque d'échec dans les contrats.
- **Fiabilité** : étude académique publique, méthodologie décrite, auteurs reconnus ; un co-auteur appartient à All Hands AI, dont le framework sert de banc d'essai. Modèles déjà anciens, tâches limitées au code. L'article est un bon relais mais s'appuie surtout sur une version antérieure de l'étude (la v4 nuance certains chiffres et ajoute l'effet du harnais).
- **Maturité** : Tendance émergente : le FinOps de l'agentique et le coût par tâche réussie s'installent dans le discours (plusieurs fiches récentes), et cette étude leur donne enfin une base mesurée.
- **Réutilisation** : présentation client DSI ou CFO (les cinq constats en une diapositive, avec le ratio 154 pour 1) ; article OCTO sur l'agent comme produit et son économie unitaire ; post LinkedIn « Votre agent paie surtout pour relire ce qu'il a déjà lu ».
