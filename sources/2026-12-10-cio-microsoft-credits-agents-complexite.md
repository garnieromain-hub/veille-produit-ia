# AI agents are breaking the software pricing model; Microsoft is adjusting its meter

**Référence** : Taryn Plumb, CIO.com, 9 décembre 2026, article d'actualité avec avis d'analystes, https://www.cio.com/article/4258893/ai-agents-are-breaking-the-software-pricing-model-microsoft-is-adjusting-its-meter.html

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
La licence par utilisateur cède la place à une facturation au travail effectué par les agents. À partir de janvier 2027, Microsoft fera varier les crédits Copilot consommés par les agents Dynamics 365 selon la complexité de chaque tâche. Le principe est jugé équitable, mais c'est l'éditeur qui définit et mesure la complexité : le budget devient difficile à prévoir et le contrat doit encadrer le compteur.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [IT for Business, métriques de facturation de l'IA](2026-11-24-itforbusiness-metriques-facturation-ia-dsi.md) (crédits Copilot et Flex Credits de Salesforce, clauses contractuelles), la fiche [Salesforce et la monétisation MCP](2026-12-05-lemagit-salesforce-mcp-monetisation-agents.md), la fiche [Belsito, tarification IA d'Atlassian](2026-12-07-mtp-belsito-tarification-ia-atlassian.md) (un LLM de l'éditeur qui décide de la facture) et la fiche [DSI sceptiques sur la tarification au résultat](2026-11-24-cio-tarification-au-resultat-dsi-sceptiques.md).
- **Le prix d'une même tâche varie d'un facteur quatre** : l'agent Payables consomme 70 à 75 crédits pour une facture simple d'un fournisseur connu et 150 à 300 pour une facture longue ou désordonnée, soit 0,70 à 3 $. L'agent Sales Research consomme de 60 à 450 crédits par tâche. Les fiches précédentes donnaient des prix par action fixes, ici le prix dépend de la tâche.
- **« L'éditeur possède le compteur »** : Microsoft définit les niveaux léger, moyen et lourd et mesure lui-même la complexité. C'est la même asymétrie que le juge LLM d'Atlassian, appliquée à l'ERP.
- **Le risque d'arrêt en fin de mois** : les agents sont désactivés quand un tenant atteint 125 % de sa capacité prépayée. Les crédits mensuels non utilisés ne sont pas reportés. Un plafond budgétaire sur un agent de comptabilité fournisseurs peut donc devenir une panne de clôture.
- **La qualité des données réduit la facture** : un numéro de commande absent ou une référence vague font basculer la tâche dans le niveau lourd. Selon Frank Dickson, corriger les données peut réduire la facture IA davantage que la négociation.
- **Une liste d'achat concrète** : fixer au contrat le barème de crédits, exiger un préavis et un droit de sortie, vérifier si les échecs et les reprises consomment des crédits, demander le partage des gains quand l'éditeur passe à des modèles moins chers, et obtenir le report des crédits.

## 3. Résumé
L'article part d'un constat : la licence par utilisateur recule devant une tarification au travail des agents. Aujourd'hui, chaque action d'un agent Dynamics 365 consomme un nombre fixe de crédits, quelle que soit sa difficulté. À partir de janvier 2027, la consommation variera selon la complexité, en commençant par Business Central et Dynamics 365 ERP. La documentation de Microsoft décrit des scénarios léger, moyen et lourd par produit (Business Central, ERP, Supply Chain, CRM, service client, ventes), avec les exemples des agents Payables et Sales Research. L'article replace l'annonce, faite lors de la dernière présentation de résultats, dans le mouvement du marché. Salesforce est passé d'un forfait à 2 $ par conversation à des Flex Credits par action. Quatre analystes réagissent ensuite. Frank Dickson juge le principe équitable et appelé à se généraliser, mais rappelle que l'éditeur tient le compteur et que les écarts d'estimation sont larges. Carmi Levy oppose la prévisibilité de la licence par siège à l'incertitude des coûts agentiques : sans transparence ni contrôle, c'est un « énorme signal d'alarme ». Zach Nagle (Gartner) observe que les modèles (token, action, résultat, conversation, hybride) sont difficiles à comparer. Un prix unitaire bas ne garantit pas un coût total bas : il faut évaluer le coût de bout en bout d'un processus métier. Scott Bickley (Infotech) détaille les clauses à obtenir et les leviers techniques (bac à sable, suivi en quasi temps réel, routage vers des modèles moins chers, cache, compression des prompts, crédits mutualisés). L'article finit sur les risques : désactivation à 125 % de la capacité, crédits non reportables, alternative d'un forfait par utilisateur sans compteur proposée par Salesforce, et poids de la qualité des données.

## 4. Citations et noms
**Citations** :
- « L'éditeur possède le compteur » (« the vendor owns the meter »), Frank Dickson, Dickson Research
- Sans transparence, suivi ni contrôles, la tarification à l'usage est un « énorme signal d'alarme » (« giant red flag »), Carmi Levy, analyste indépendant

**Noms cités** :
- *Microsoft (Dynamics 365, Business Central, Copilot Credits)* : éditeur qui passe à une consommation de crédits selon la complexité.
- *Salesforce (Agentforce, Flex Credits)* : précédent, du forfait par conversation aux crédits par action, puis forfait par utilisateur sans compteur.
- *Frank Dickson, Dickson Research* : analyste, compteur détenu par l'éditeur, risque d'arrêt en fin de mois, poids des données.
- *Carmi Levy* : analyste indépendant, perte de prévisibilité par rapport à la licence par siège.
- *Zach Nagle, Gartner* : comparabilité des modèles de prix, coût total d'un processus, clauses à négocier.
- *Scott Bickley, Infotech* : clauses contractuelles et leviers techniques de maîtrise des crédits.

## 5. Mots-clés
tarification IA, achats IT, prévisibilité budgétaire, FinOps, agents IA, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Pour un produit qui embarque des agents d'éditeur (ERP, CRM), budgéter le coût par processus métier (une facture traitée, une recherche commerciale) avec des scénarios léger, moyen et lourd, et non un prix moyen par action.
  - Classer les agents en critiques (bascule en paiement à l'usage au-delà du plafond) et non critiques (arrêt accepté) avant la mise en production : c'est une décision produit et métier, pas seulement d'achat.
  - Faire de la qualité des données d'entrée un levier de coût explicite dans la feuille de route : chaque donnée manquante renchérit la tâche.
  - Côté éditeur ou produit IA interne, la tarification à la complexité impose de rendre le compteur lisible pour le client (niveaux publiés, suivi en temps réel), sinon elle détruit la confiance.
- **Fiabilité** : article de presse IT appuyé sur la documentation publique de Microsoft (exemples chiffrés vérifiables) et sur quatre analystes. Gartner et Infotech vendent du conseil aux acheteurs IT, ce qui oriente leurs recommandations vers la négociation. Aucun retour d'expérience client : les fourchettes sont des estimations de Microsoft, non des mesures.
- **Maturité** : Tendance émergente : la facturation des agents aux crédits se généralise chez les grands éditeurs, et la variation selon la complexité est une étape de plus, effective en janvier 2027.
- **Réutilisation** : présentation client DSI ou DAF sur les contrats d'agents 2027 (liste de clauses, scénarios de coût par processus) ; post LinkedIn (« l'éditeur possède le compteur ») ; article OCTO sur l'agent comme produit, volet modèle économique.
