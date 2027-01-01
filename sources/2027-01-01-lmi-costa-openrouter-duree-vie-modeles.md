# IA générative : les nouveaux modèles perdent rapidement du terrain face à leurs successeurs

**Référence** : Louise Costa, Le Monde Informatique, 31 décembre 2026, article de données (lecture du rapport « State of AI 2026 » d'OpenRouter), https://www.lemondeinformatique.fr/donnees-ia/ia-generative-les-nouveaux-modeles-perdent-rapidement-du-terrain-face-a-leurs-successeurs

**Axe** : IA appliquée au produit (Portefeuille numérique)

## 1. L'idée clé
La durée de vie commerciale d'un modèle d'IA générative se compte désormais en semaines : 82 % des tokens vont à des modèles sortis depuis moins de trois mois, et un lancement peut perdre la moitié de sa part en quinze jours. La fidélité se porte sur le fournisseur, pas sur le modèle, et les éditeurs se font concurrence à eux-mêmes en multipliant les versions.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Silicon, OpenRouter mini-baromètre des usages IA](2026-12-10-silicon-openrouter-barometre-usages-ia.md) (même rapport ; le chiffre de 82 % y figurait déjà), la fiche [JDN, la folle année de l'IA en quatre graphiques](2026-12-22-jdn-polge-openrouter-annee-ia-graphiques.md) et la fiche [Databricks, la fidélité aux modèles ne dure que quelques semaines](2026-11-20-bdm-databricks-fidelite-modeles-ia.md) (volatilité mesurée en entreprise).
Le constat du renouvellement rapide est une redite de Silicon et de Databricks ; apports propres :
- **La courbe d'obsolescence dans le temps** : 82 % des tokens vers des modèles de moins de trois mois en octobre 2026 contre 52 % en novembre 2025 ; 43 % vers des modèles de moins d'un mois ; les modèles de plus de six mois passent de 19 % à 6 % en onze mois. Silicon donnait le point d'arrivée, pas l'évolution.
- **Des lancements éclipsés en deux semaines, y compris par le même éditeur** : GPT-5.6 Luna de 18 % à moins de 9 % des tokens ; DeepSeek V4.1 Flash de 28 % à environ 10 %, pendant que sa propre version suivante monte à près de 20 %.
- **La rétention au niveau du fournisseur** : DeepSeek 41 % à six mois, Google 38 %, Anthropic 37 %. Databricks mesurait la volatilité des parts ; ici, on mesure qui garde ses clients malgré le changement de modèle.
- **Les premiers adoptants sont plus fidèles** : pour GPT-5.6 Luna, 34 % des utilisateurs de la première semaine sont encore là quatre semaines après, contre 11 % des arrivants plus tardifs.
- **Sur le code, volume et dépense divergent** : 14 modèles se succèdent en tête des volumes en 52 semaines (Xiaomi MiMo V2.5 onze semaines, Grok Code Fast neuf), mais les modèles Claude dominent les dépenses 44 semaines sur 52.

## 3. Résumé
L'article pose d'emblée la thèse : la performance ne suffit plus à garder une position, car les utilisateurs migrent dès qu'une version plus récente arrive. Il s'appuie sur les données d'OpenRouter (rapport « State of AI 2026 »), mesurées en tokens consommés. Premier constat : 82 % des tokens vont en octobre 2026 à des modèles de moins de trois mois (52 % un an plus tôt), 43 % à des modèles de moins d'un mois, et les modèles de plus de six mois tombent de 19 % à 6 %. Deuxième : les lancements s'effacent vite, avec GPT-5.6 Luna (18 % des tokens la semaine du 7 septembre, moins de 9 % deux semaines plus tard) et DeepSeek V4.1 Flash (28 % le 5 octobre, environ 10 % quinze jours après, supplanté par sa version 1017). L'auteure en conclut que les éditeurs se concurrencent eux-mêmes et doivent tenir un rythme soutenu. Troisième : dans le développement logiciel, 14 modèles se relaient en tête des volumes sur l'année, alors que Claude domine les dépenses 44 semaines sur 52. Dernier point, la fidélisation : mesurée sur les comptes dépassant 100 000 tokens par mois chez un fournisseur, elle atteint 41 % à six mois chez DeepSeek, devant Google et Anthropic, et profite au fournisseur plus qu'au modèle ; les premiers adoptants restent plus longtemps.

## 4. Citations et noms
**Citations** : rien de notable (article de données, sans citation).

**Noms cités** :
- *OpenRouter* : plateforme d'accès aux modèles, source de toutes les données (rapport « State of AI 2026 »).
- *GPT-5.6 Luna (OpenAI)* : exemple de lancement éclipsé en deux semaines, et de fidélité plus forte des premiers adoptants.
- *DeepSeek V4.1 Flash et V4.1 Flash 1017* : exemple d'un éditeur qui se cannibalise ; DeepSeek a aussi la meilleure rétention à six mois.
- *Xiaomi MiMo V2.5, Grok Code Fast (xAI)* : modèles restés le plus longtemps en tête des volumes sur le code.
- *Anthropic (Claude)* : domine les dépenses sur le code ; troisième en rétention.
- *Google* : deuxième en rétention à six mois.

## 5. Mots-clés
routage de modèles, dépendance fournisseur, données d'usage, choix de modèle, rétention

## Lecture CPO
- **Implications** :
  - Concevoir les produits IA pour changer de modèle tous les trimestres : couche d'abstraction, evals de non-régression et budget de requalification à prévoir dès la conception.
  - Dans le portefeuille, ne pas amortir un investissement sur un modèle précis : la durée de vie utile se compte en semaines, la relation fournisseur en mois.
  - Pour un éditeur de produit IA, la rétention se joue à la première semaine : soigner l'onboarding des premiers adoptants, qui restent trois fois plus.
  - Sur le code, distinguer volume et dépense : le modèle le plus utilisé n'est pas celui qui coûte le plus, ce qui plaide pour un routage par tâche.
- **Fiabilité** : données d'un agrégateur qui a intérêt à montrer la volatilité des modèles et l'utilité du routage ; clientèle surtout composée de développeurs et de PME (limite signalée dans les fiches précédentes, pas dans l'article). Méthodologie partiellement décrite (seuil de 100 000 tokens, onze modèles suivis pour la rétention), sans taille d'échantillon. Les fiches Silicon et JDN restent la référence sur le rapport.
- **Maturité** : Tendance émergente : le renouvellement rapide est confirmé par deux sources de données indépendantes (OpenRouter, Databricks), mais sur des canaux encore peu représentatifs des grandes entreprises.
- **Réutilisation** : post LinkedIn « Un modèle d'IA vit trois mois : 82 % des tokens vont à des modèles qui n'existaient pas au trimestre précédent » ; présentation client sur l'architecture produit multi-modèles ; article OCTO sur l'agent comme produit (la fidélité au fournisseur plutôt qu'au modèle).
