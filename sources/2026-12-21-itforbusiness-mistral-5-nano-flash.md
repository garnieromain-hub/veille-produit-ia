# Avec Mistral 5, l'Europe remonte sur le podium des modèles ouverts

**Référence** : Laurent Delattre, IT for Business, 18 décembre 2026, article d'actualité (analyse d'annonce), https://www.itforbusiness.fr/mistral-5-nano-flash-modeles-ouverts-111323

**Axe** : IA appliquée au produit (Investissement tech)

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude ; Claude Opus 5.5 figure parmi les modèles fermés de comparaison. Les chiffres sont repris tels que publiés par l'article.

## 1. L'idée clé
Avec Nano et Flash, premiers modèles de la famille Mistral 5, Mistral revient dans le trio de tête des modèles ouverts, jusque-là dominé par les laboratoires chinois. Il y parvient avec des modèles sobres (peu de paramètres actifs, peu de GPU) et nettement meilleurs en mode agentique que Large 4. Le podium est reconquis pour la fin 2026, le tenir en 2027 sera « une autre affaire ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Databricks sur la fidélité aux modèles](2026-11-20-bdm-databricks-fidelite-modeles-ia.md) (modèles ouverts dominés par les fournisseurs chinois, Mistral Large 4 absent), la fiche [baromètre OpenRouter](2026-12-10-silicon-openrouter-barometre-usages-ia.md) (DeepSeek a remplacé Mistral et Llama dans les usages), la fiche [dette de 229 millions de Mistral auprès de Bpifrance](2026-12-16-maddyness-mistral-dette-229-millions-bpifrance.md) et la fiche [Cédric O sur le retard financier européen](2026-12-10-itforbusiness-cedric-o-retard-europe-ia-financier.md).
- **Un retour chiffré au niveau des meilleurs modèles ouverts** : Flash obtient 40,4 points à l'indice Artificial Analysis, troisième sur 39 modèles ouverts de plus de 150 milliards de paramètres, juste derrière DeepSeek V4.1 Flash (40,6) et Kimi K3.1 Pro. Les fiches précédentes décrivaient un Mistral décroché des usages réels.
- **Un saut agentique** : sur 200 pull requests réelles, 6 % résolues par Devstral 2 il y a un an, 60 % par Large 4 en octobre, 77 % par Flash. Sur 301 tâches multi-tours internes, Flash fait 72,1 % contre 59,3 % pour DeepSeek V4.1 Flash et 75,5 % à 82,9 % pour les modèles fermés de pointe. L'écart avec les modèles fermés se réduit.
- **La sobriété comme argument produit** : 24 milliards de paramètres actifs sur 422 pour Flash, moins de 7 sur 95 pour Nano. Nano tourne sur un seul H100 ou H200, Flash sur huit H100 ou deux B200. Flash coûte 0,21 $ par million de tokens en entrée, Nano deux fois moins. Cela rend crédible l'hébergement interne d'un modèle performant.
- **Une licence qui fait payer les grands comptes** : MIT modifiée, avec accord commercial obligatoire au-delà d'un milliard de dollars de chiffre d'affaires annuel et pour les hébergeurs qui revendent le modèle « as a service ». « Ouvert » ne veut donc pas dire gratuit pour un grand groupe.
- **Un préentraînement avec Nvidia** : le modèle a été entraîné à partir de zéro avec les équipes Nemotron de Nvidia. Selon la fiche de Flash, les données viennent à 91,31 % de Mistral et à 8,69 % de Nvidia. Un point à intégrer au discours sur la souveraineté.

## 3. Résumé
L'article part du contexte de 2026 : les modèles ouverts chinois (DeepSeek, Kimi, GLM, Qwen) dominent les classements, et Mistral Large 4, sorti en octobre avec mille milliards de paramètres, peine à suivre. Le 17 décembre, Mistral présente Nano et Flash, deux modèles ouverts et sobres. L'auteur déroule d'abord les performances. À l'indice Artificial Analysis, Flash est troisième des modèles ouverts, et devant tous les modèles ouverts américains selon Mistral. En connaissances et raisonnement (HLE-Diamond), Nano fait 24,6 % et Flash 32,7 %, contre 17,3 % pour Large 4. Flash atteint 53,5 % en physique de recherche (CritPt v2) et 27 % en raisonnement sur documents professionnels (GDP.pdf). Le gain le plus net est agentique : de 6 % (Devstral 2) à 77 % (Flash) de pull requests résolues en un an. Vient ensuite l'architecture : un « mixture of experts » à 512 experts, dont dix activés par token plus un expert partagé, une attention hybride linéaire pour un contexte d'un million de tokens, et la prédiction de trois tokens à la fois. L'article détaille le matériel nécessaire et le prix de l'API. Pour l'entraînement, Flash a vu 30 000 milliards de tokens et Nano 21 000 milliards ; le préentraînement a été mené avec Nvidia sur la plateforme DSX AI Factory, le post-entraînement par Mistral seul. Suivent la licence MIT modifiée et les taux de refus des requêtes cyber malveillantes (97,7 % à 100 %, évaluations préliminaires). L'article conclut que les deux modèles sont en preview, que la famille va s'étoffer, et que le podium reconquis reste à défendre en 2027.

## 4. Citations et noms
**Citations** :
- Le podium est « reconquis en cette fin 2026 », mais le tenir en 2027 sera « une autre affaire », Laurent Delattre

**Noms cités** :
- *Mistral AI (Mistral 5 Nano et Flash, Large 4, Devstral 2)* : éditeur des modèles annoncés et de leurs points de comparaison internes.
- *DeepSeek (V4.1 Flash), Moonshot (Kimi K3.1 Pro), GLM, Qwen* : modèles ouverts chinois qui dominaient les classements.
- *Claude Opus 5.5, GPT-6.1 Sol* : modèles fermés de pointe, bornes basse et haute du test agentique multi-tours.
- *Artificial Analysis* : indice de référence pour le classement des modèles ouverts.
- *HLE-Diamond, CritPt v2, GDP.pdf* : benchmarks de raisonnement, de physique et de documents professionnels.
- *Nvidia (équipes Nemotron, DSX AI Factory)* : partenaire du préentraînement et fournisseur d'une partie des données.

## 5. Mots-clés
modèles ouverts, souveraineté, coûts des tokens, agents IA, dépendance fournisseur, infrastructure IA

## Lecture CPO
- **Implications** :
  - Rouvrir l'arbitrage entre modèle fermé et modèle ouvert hébergé pour les usages agentiques : à 72 % contre 75,5 % à 82,9 % sur le test multi-tours, l'écart devient un sujet de coût et de contrôle plus que de capacité.
  - Pour un produit qui embarque un modèle, Nano sur un seul GPU ouvre des déploiements locaux ou sur site (données sensibles, latence) qui étaient hors de portée avec Large 4.
  - Faire lire la licence par les achats : au-delà d'un milliard de dollars de chiffre d'affaires, il faut un accord commercial, ce qui change le calcul du coût total.
  - Ne pas confondre « européen » et « souverain » : préentraînement avec Nvidia, une partie des données fournie par Nvidia.
- **Fiabilité** : article de presse spécialisée qui reprend surtout les chiffres de Mistral (fiches de modèles, tests internes de 301 tâches) et un indice tiers (Artificial Analysis). Les tests agentiques sont en partie internes à l'éditeur, les évaluations cyber sont dites préliminaires et les modèles sont en preview.
- **Maturité** : Tendance émergente : la remontée des modèles ouverts au niveau des fermés est nette sur les benchmarks, mais les modèles sont en preview et pas encore éprouvés en production.
- **Réutilisation** : table ronde sur la souveraineté et le choix des modèles (à croiser avec OpenRouter et Databricks) ; présentation client DSI sur l'arbitrage fermé ou ouvert pour les agents ; post LinkedIn (« de 6 % à 77 % de pull requests résolues en un an »).
