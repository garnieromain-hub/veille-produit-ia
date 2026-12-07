# Why Atlassian, Google, AWS and Zendesk Can't Agree on AI Pricing

**Référence** : Mike Belsito, Mind the Product (rubrique « Now Shipping »), 4 décembre 2026, article tiré d'un épisode de podcast (points clés et chapitrage), https://www.mindtheproduct.com/why-atlassian-google-aws-and-zendesk-cant-agree-on-ai-pricing

**Axe** : Investissement tech (Product management)

## 1. L'idée clé
En une semaine, quatre éditeurs ont donné quatre réponses différentes à la question « combien coûte un agent qui fait un travail ». La tarification au résultat est sans doute le modèle le plus honnête, mais quand c'est l'éditeur qui juge le résultat, sans recours ni franchise, il demande beaucoup de confiance au client. Pour un produit vendu au siège, une IA qui marche bien réduit le chiffre d'affaires : l'équipe produit doit choisir son unité de valeur et posséder le compteur.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Monétisation des agents IA et des serveurs MCP : Salesforce serre la vis](2026-12-05-lemagit-salesforce-mcp-monetisation-agents.md) (péage à l'appel, Google cité), la fiche [Amazon Quick et l'IA agentique](2026-12-02-itforbusiness-amazon-quick-bureautique-agentique.md), la fiche [Les DSI ne sont pas convaincus par la tarification au résultat](2026-11-24-cio-tarification-au-resultat-dsi-sceptiques.md) et la fiche [IA : les éditeurs de logiciels face à la question du prix](2026-12-05-jdn-alibert-prix-editeurs-ia.md) (paradoxe du siège).
- **Un juge LLM qui décide de la facture** : chez Atlassian, un LLM décide si une conversation de l'agent de support est « résolue » (1 $ la résolution) ; son verdict devient définitif au bout de 24 heures et l'auteur n'a trouvé aucun moyen de contester. Les fiches précédentes parlaient d'attribution du résultat en théorie ; ici, l'arbitre est un modèle de l'éditeur.
- **« Résolu » n'a pas de définition commune** : Fin compte un client qui cesse simplement de demander de l'aide, Zendesk vérifie qualité et complétude, Atlassian s'en remet à un LLM. Les taux de résolution revendiqués vont de 15 % à 76 %, ce qui rend le budget imprévisible. Cela documente concrètement le litige d'attribution redouté par les DSI.
- **Le péage MCP s'étend aux agents tiers** : chez Atlassian aussi, les requêtes lourdes de Claude ou ChatGPT passant par son serveur MCP consomment des crédits. Après Salesforce et Google, un troisième éditeur fait du serveur MCP un « poste de péage ».
- **Une grille de travail pour le PM** : définir son unité, concevoir l'état « portefeuille vide » (que se passe-t-il quand le budget est épuisé) et décider qui possède le compteur (le produit, pas la finance). Angle opérationnel absent des fiches précédentes, centrées sur l'acheteur ou sur le panorama des modèles.

## 3. Résumé
L'article part de trois questions : que coûte un agent qui fait un travail, qui décide que le travail est fait, et qu'arrive-t-il au chiffre d'affaires d'un produit vendu au siège quand son IA fonctionne. Il rappelle que le PDG d'Atlassian comparait autrefois les crédits IA à des jetons de casino, et qu'Atlassian en vend désormais : à partir de la semaine de publication, les clients Jira et Confluence paient l'IA via trois nouveaux compteurs (crédits Rovo, étapes d'automatisation, résolutions par l'agent IA), facturés depuis le 3 décembre en plus des abonnements par siège, inchangés. Les quatre éditeurs comparés : Google facture l'accès des agents via ses serveurs MCP, AWS intègre l'édition par agents dans les offres Quick existantes sans surcoût, Zendesk supprime les limites de sièges et facture le travail vérifié, Atlassian garde les sièges et ajoute des compteurs. Chez Atlassian, les offres Standard incluent 25 crédits Rovo par utilisateur et par mois ; une question simple au chat en coûte environ 10, soit deux questions et demie avant de payer, et le dépassement est activé par défaut. L'agent de service client n'a aucune franchise : la première résolution coûte 1 $, et le plafond par défaut du paiement à l'usage correspond à 25 000 $ par mois. L'auteur compare ensuite les définitions de « résolu » (15 % à 76 % de résolution revendiqués selon les éditeurs), présente les arguments pour et contre la tarification au résultat, puis un retournement : le vrai sujet serait la capacité plutôt que l'usage, et la question de savoir si un agent occupe un siège. Son avis : bon modèle, arbitre risqué. Il termine par trois exercices pour les équipes produit : définir son unité, concevoir l'état de portefeuille vide, décider qui possède le compteur.

## 4. Citations et noms
**Citations** :
- « Le chiffre le plus révélateur de la tarification d'Atlassian, c'est zéro » (« the most telling number in Atlassian's pricing is zero », Mike Belsito, à propos de l'absence de franchise sur l'agent de service client)

**Noms cités** :
- *Atlassian (Jira, Confluence, Rovo)* : cas principal, sièges conservés et trois compteurs ajoutés, dont 1 $ par ticket résolu.
- *Google* : facture l'accès des agents via ses serveurs MCP.
- *AWS (Quick)* : intègre l'édition par agents dans les offres existantes sans surcoût.
- *Zendesk* : supprime les limites de sièges, facture le travail vérifié (qualité et complétude).
- *Fin* : agent de service client à la définition de « résolu » la plus large.
- *Claude, ChatGPT* : agents tiers dont les requêtes via le serveur MCP d'Atlassian consomment des crédits.
- *Mike Belsito* : responsable de l'évangélisation produit chez Pendo et Mind the Product, auteur.

## 5. Mots-clés
tarification IA, modèle économique, agents IA, mesure de la valeur, interopérabilité, budgets IT

## Lecture CPO
- **Implications** :
  - Pour un éditeur : choisir l'unité de facturation de l'IA dès la conception, et vérifier qu'une IA efficace ne détruit pas le revenu au siège.
  - Concevoir l'expérience « budget épuisé » comme un état produit à part entière, et confier la propriété du compteur au produit plutôt qu'à la finance.
  - Pour un acheteur (DSI) : exiger une définition contractuelle de « résolu », une franchise et une voie de contestation avant d'accepter un prix au résultat ; surveiller le dépassement activé par défaut.
  - Inclure la consommation de crédits par les agents tiers (via MCP) dans le business case des assistants généralistes.
- **Fiabilité** : article d'un praticien (Pendo, Mind the Product), fondé sur les grilles publiques des éditeurs et ses propres essais ; chiffres précis côté Atlassian, mais les taux de résolution (15 à 76 %) sont des revendications d'éditeurs non vérifiées ; l'article est un résumé de podcast, le raisonnement détaillé est dans l'épisode.
- **Maturité** : Tendance émergente : les grands éditeurs convergent vers des compteurs en plus du siège, sans consensus sur l'unité ni sur l'arbitre.
- **Réutilisation** : post LinkedIn « qui juge que l'agent a fait son travail ? » ; présentation DSI comparant siège, crédit, appel MCP et résultat (avec les fiches Salesforce et Amazon Quick) ; atelier produit sur les trois exercices (unité, portefeuille vide, propriété du compteur).
