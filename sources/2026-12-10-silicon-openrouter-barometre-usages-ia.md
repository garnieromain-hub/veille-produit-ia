# Moins de Mistral, plus de DeepSeek... OpenRouter, un mini-baromètre des usages IA

**Référence** : Clément Bohic, Silicon.fr, 9 décembre 2026, article d'analyse (lecture commentée du rapport « State of AI 2026 » d'OpenRouter, décembre 2025 à novembre 2026), https://www.silicon.fr/data-ia-1372/openrouter-usages-ia-230999

**Axe** : IA appliquée au produit (Investissement tech)

## 1. L'idée clé
Sur la plateforme OpenRouter, l'usage de l'IA est devenu majoritairement agentique et majoritairement open-weight en un an. Le prix moyen du token a chuté de 84 %, mais les volumes ont été multipliés par 52 et les dépenses par 8,4. L'effet Jevons est désormais mesuré, et DeepSeek a remplacé Mistral et Llama parmi les modèles ouverts.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Menlo, State of Enterprise AI](2026-11-13-menlo-state-of-enterprise-ai-2026.md) (80 % des tokens agentiques sur OpenRouter, chiffre repris sans détail), la fiche [IT Social, jetons moins chers, facture plus salée](2026-11-24-itsocial-jetons-moins-chers-facture-ia.md) (le paradoxe mesuré sur un mois par Ramp) et la fiche [Databricks, fidélité aux modèles](2026-11-20-bdm-databricks-fidelite-modeles-ia.md).
- **L'effet Jevons chiffré sur un an et décomposé** : prix -84 %, volume ×52, dépenses ×8,4. La baisse vient d'abord du cache des prompts (33 %), puis du passage aux modèles ouverts (28 %) et du ratio entrées/sorties (16 %). Les baisses de prix entre versions de modèles n'en expliquent qu'environ 3 %. Les fiches précédentes donnaient le paradoxe, pas sa décomposition.
- **Le basculement agentique daté** : les clés agentiques dépassent les clés humaines en volume de tokens le 6 février 2026. Elles atteignent 79 % des tokens et 54 % des dépenses en novembre, avec 26 fois plus de tokens par requête qu'une requête humaine (contre 11 fois un an plus tôt).
- **Mistral quasi absent de l'usage mesuré** : Mistral passe de 17 % à 20 % du volume open-weight (fin 2024, début 2025) à moins de 1 % depuis août. Llama tombe sous 0,1 %, et DeepSeek atteint 65 %. C'est un contrepoint au discours sur le champion européen, au moins sur ce canal.
- **Un renouvellement très rapide des modèles** : 82 % du trafic va vers des modèles qui n'existaient pas trois mois plus tôt. Toute architecture produit doit donc supposer des changements de modèle fréquents.
- **Des garde-fous d'entreprise mesurés** : plafonds budgétaires (49 %), règles de conservation des données (37 %), listes de modèles autorisés (27 %) et de fournisseurs (25 %), filtrage des données sensibles (24 %).

## 3. Résumé
L'auteur prévient d'abord que l'échantillon est modeste : 3,1 billiards de tokens, « une goutte d'eau » à l'échelle de l'inférence mondiale. Il ouvre sur le recul des modèles ouverts occidentaux (Mistral, Llama) au profit de DeepSeek, devant GLM (Z.ai). Il décrit ensuite l'essor de l'agentique : la part des clés agentiques passe de 6,8 % à 42 %, celle des tokens de 19 % à 79 %, celle des dépenses de 20 % à 54 %. Il indique le mois où chaque fournisseur a franchi la barre des 50 % d'usage agentique (Anthropic dès janvier, OpenAI en août ; Google encore en dessous fin novembre). Les modèles ouverts passent de 28 % à 78 % des tokens, mais seulement à 25 à 30 % des dépenses. Moonshot AI pèse 4,1 % des tokens ouverts et 20,8 % des dépenses. Côté propriétaire, la part d'Anthropic dans les dépenses recule de 60 % à 44 % au profit d'OpenAI (de 10 % à 27 %). Par catégorie, le logiciel représente 48 % des tokens et 46 % des dépenses. DeepSeek V4.1 Flash est le plus utilisé, tandis que Claude Opus 5.5 est jugé le plus rentable sur la plupart des tâches logicielles et data. L'article traite ensuite de la fidélité (les utilisateurs de la semaine de lancement restent plus souvent), puis des prix. C'est là qu'apparaît l'effet Jevons et sa décomposition, avec un ratio entrées/sorties passé de 11,5:1 à 45,7:1. L'image et la vidéo pèsent 1 % des tokens mais 12 % des dépenses. L'article termine sur les garde-fous mis en place par les grandes entreprises, comparables à ceux des start-up.

## 4. Citations et noms
**Citations** :
- « une goutte d'eau dans l'océan de l'inférence », Clément Bohic, à propos de la représentativité des données d'OpenRouter

**Noms cités** :
- *OpenRouter* : agrégateur d'accès aux modèles, auteur du rapport « State of AI 2026 » et source de toutes les données.
- *DeepSeek* : 65 % du trafic open-weight, 46,1 % des tokens ouverts sur la période, modèle V4.1 Flash dominant en codage.
- *Mistral, Meta (Llama)* : modèles ouverts occidentaux en chute libre sur la plateforme.
- *Z.ai (GLM), Moonshot AI, Xiaomi (MiMo), Alibaba* : autres fournisseurs de modèles ouverts, surtout chinois.
- *Anthropic, OpenAI, Google, x.AI, NVIDIA* : fournisseurs dont la part agentique et la part des dépenses sont suivies.
- *Effet Jevons* : la baisse du prix unitaire entraîne une hausse plus forte de la consommation.

## 5. Mots-clés
coûts des tokens, modèles ouverts, agents IA, routage de modèles, données d'usage, FinOps

## Lecture CPO
- **Implications** :
  - Prévoir dans le produit le routage et le changement de modèle comme une fonction de base : avec 82 % du trafic sur des modèles de moins de trois mois, un produit attaché à un seul modèle vieillit vite.
  - Le cache des prompts est le premier levier de baisse du coût (un tiers de la baisse) : c'est un choix de conception à exiger de l'équipe, pas seulement une optimisation d'infrastructure.
  - Un produit agentique consomme 26 fois plus de tokens par requête : son business case doit raisonner en coût par tâche, pas en prix du token.
  - Le discours sur la souveraineté par Mistral doit être confronté aux usages réels : sur ce canal, les modèles ouverts utilisés sont chinois.
- **Fiabilité** : données publiées par OpenRouter, qui a intérêt à montrer la diversité des modèles et l'intérêt du routage. L'échantillon est biaisé vers les développeurs et les start-up qui passent par un agrégateur. Les grands comptes et les accès directs aux API sont absents, ce qui explique probablement la faiblesse de Mistral. L'analyse du journaliste est prudente sur la représentativité. Méthodologie de classification (agentique ou humain, catégories) non détaillée dans l'article.
- **Maturité** : Tendance émergente : le basculement agentique et la montée des modèles ouverts sont nets sur ce canal, mais pas encore confirmés par des données d'entreprises.
- **Réutilisation** : post LinkedIn (« le token -84 %, la facture ×8 : l'effet Jevons enfin chiffré ») ; présentation client DSI sur le FinOps de l'IA (décomposition de la baisse des coûts) ; table ronde sur la souveraineté et les modèles ouverts.
