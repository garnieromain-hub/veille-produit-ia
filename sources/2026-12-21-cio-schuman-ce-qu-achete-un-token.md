# IT leaders have a new AI cost problem: What a token buys

**Référence** : Evan Schuman, CIO.com, 18 décembre 2026, article de fond avec avis d'analystes, https://www.cio.com/article/4262195/it-leaders-have-a-new-ai-cost-problem-what-a-token-buys.html

**Axe** : Investissement tech

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude ; l'article cite Anthropic (tokenizer de Claude Opus 4.7) parmi les éditeurs qui modifient ce que coûte une tâche. Les faits sont repris tels que publiés.

## 1. L'idée clé
Le problème budgétaire de l'IA n'est plus le prix du token mais ce qu'il permet d'obtenir. L'éditeur fixe le prix et décide aussi de la quantité de tokens consommée par une tâche. Il peut changer l'un sans toucher à l'autre. Un contrat qui fixe le prix sans fixer l'unité n'a fixé que la moitié de l'accord.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Microsoft et les crédits d'agents selon la complexité](2026-12-10-cio-microsoft-credits-agents-complexite.md) (« l'éditeur possède le compteur », même analyste Frank Dickson), la fiche [IT for Business, métriques de facturation de l'IA](2026-11-24-itforbusiness-metriques-facturation-ia-dsi.md) (liste de clauses, dont la garantie de prix constant en cas de changement de tokenizer) et la fiche [Mota sur le coût par tâche](2026-12-09-cio-mota-doit-cout-par-tache-ia.md).
- **Des hausses cachées documentées** : le nouveau tokenizer de Claude Opus 4.7 produit jusqu'à 35 % de tokens en plus pour le même texte, à prix unitaire inchangé (5 $ et 25 $ par million en entrée et en sortie). OpenAI a modifié trois fois en deux mois ce que couvre ChatGPT Pro, sans toucher au tarif. Les fiches précédentes évoquaient le risque, celle-ci en donne des cas.
- **Les échecs de l'agent payés par le client** : chaque nouvelle tentative d'un agent est facturée, et le choix de l'agent peut faire varier le coût d'une même question d'un facteur six (Nik Kale, avec l'exemple de Copilot Studio : 2 crédits pour une réponse, 10 de plus si elle est augmentée de vos données). Le coût dépend d'une décision prise par l'agent, pas par la DSI.
- **Le token, unité technique devenue unité commerciale** : Pam Baker distingue le token comme unité de consommation, à peu près maîtrisée, et comme unité de valeur économique, où les entreprises ont un problème. Cela recadre le débat FinOps.
- **Des clauses plus précises** : préavis de 90 jours pour tout changement qui affecte les prix, option écrite pour rester sur la version précédente du modèle, pas de facturation des erreurs, des pannes, des sorties bloquées et des boucles d'agents au-delà d'un plafond, journaux d'usage par tâche exportables, plafonds qu'aucune recharge automatique ne contourne. S'y ajoute un partage des rôles : le CIO définit le travail, le CFO le chiffre, le juridique empêche l'éditeur de redéfinir l'un ou l'autre.

## 3. Résumé
L'article part du constat que le prix du token n'est plus la vraie question : c'est ce qu'il achète. Premier exemple : à partir de janvier, les agents Dynamics 365 de Microsoft consommeront des crédits Copilot selon la complexité de la tâche. Frank Dickson résume : « les tokens sont la nouvelle licence par siège, sauf que personne ne peut les compter ». Le vrai enjeu est le taux de conversion entre un token et une tâche accomplie. Pour les tâches ouvertes, comme l'évaluation d'une chaîne d'approvisionnement mondiale, il est impossible d'estimer la consommation à l'avance. La partie « Power imbalance » montre que l'éditeur contrôle les deux côtés du compteur. Chris Mele demande si changer ce qu'une allocation couvre revient à augmenter le prix, avec les exemples d'OpenAI, Cursor, Anthropic et HubSpot. Sanchit Vir Gogia juge que le flou ne profite qu'aux éditeurs et cite Salesforce, qui n'a écrit un préavis de 30 jours que pour un seul groupe de nouveaux compteurs. Pam Baker distingue unité de consommation et unité de valeur. Nik Kale décrit les tentatives répétées des agents, toutes facturées. Aman Mahapatra cite le tokenizer d'Opus 4.7 et les modèles de raisonnement, qui facturent davantage de sorties aux niveaux d'effort élevés. La dernière partie, « What actions can CIOs take? », rassemble les recommandations. Gogia : documenter ce qui fait entrer une tâche dans chaque catégorie facturée, et traiter tout changement de modèle comme un changement notifié, avec un test de coût. Mahapatra : préavis, maintien de la version précédente, plafonds, journaux auditables. Jason Andersen conclut : les définitions doivent être écrites et les contrats d'IA ne peuvent pas ressembler à ceux d'un CRM ou d'une base de données.

## 4. Citations et noms
**Citations** :
- « Les tokens sont la nouvelle licence par siège, sauf que personne ne peut les compter » (« Tokens are the new seat license, except nobody can count them »), Frank Dickson, Dickson Research
- « Le prix d'un token, aujourd'hui, c'est un compteur de taxi où le chauffeur choisit l'itinéraire » (« A token price today is a taxi meter where the driver picks the route »), Frank Dickson
- « Un contrat qui fixe le prix et laisse flotter l'unité n'a fixé que la moitié de l'accord » (« a contract that fixes the price and floats the unit has fixed only half the bargain »), Sanchit Vir Gogia, Greyhound Research

**Noms cités** :
- *Frank Dickson, Dickson Research* : analyste, token comme licence par siège incomptable, taux de conversion token-tâche.
- *Chris Mele, Software Pricing Partners* : modifications d'allocation comme hausses de prix déguisées.
- *Sanchit Vir Gogia, Greyhound Research* : flou tarifaire au profit des éditeurs, documentation des catégories facturées.
- *Pam Baker, Human Interrupted* : unité de consommation et unité de valeur.
- *Nik Kale, CoSAI et ACM AISec* : tentatives répétées des agents, coût multiplié par six selon les choix de l'agent.
- *Aman Mahapatra, Tribeca Softech* : tokenizer d'Opus 4.7, liste de clauses, partage des rôles CIO, CFO, juridique.
- *Jason Andersen, Moor Insights & Strategy* : définitions écrites, renégociation en cas de changement de modèle ou de propriétaire, SLA de qualité.
- *Microsoft (Dynamics 365, Copilot Studio), OpenAI (ChatGPT Pro), Anthropic (Claude Opus 4.7), Salesforce, Cursor, HubSpot* : éditeurs dont les changements de compteur servent d'exemples.

## 5. Mots-clés
tarification IA, coûts des tokens, achats IT, prévisibilité budgétaire, FinOps, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Mesurer le coût par tâche réussie et le suivre dans le temps : un changement de tokenizer ou de modèle chez l'éditeur se voit dans cet indicateur, pas dans la grille tarifaire.
  - Concevoir les agents pour limiter les tentatives inutiles (plafond de boucles, arrêt sur échec) : c'est une décision produit qui pèse directement sur la facture.
  - Ajouter aux contrats la liste de clauses (préavis de 90 jours, maintien de version, non-facturation des erreurs, journaux par tâche) et l'appliquer aux renouvellements de 2027.
  - Côté éditeur ou produit IA interne refacturé, publier la définition de l'unité facturée : la confiance du client en dépend.
- **Fiabilité** : article de fond fondé sur sept analystes et consultants, dont plusieurs vendent du conseil aux acheteurs, ce qui oriente le propos vers la négociation. Les exemples chiffrés (tokenizer +35 %, crédits Copilot Studio, allocations ChatGPT) sont vérifiables. Pas de retour d'expérience de DSI ni de mesure sur un portefeuille réel.
- **Maturité** : Tendance émergente : la facturation au token et aux crédits se généralise, et les acheteurs commencent tout juste à encadrer contractuellement l'unité facturée.
- **Réutilisation** : post LinkedIn (« un compteur de taxi où le chauffeur choisit l'itinéraire ») ; présentation client DSI ou DAF sur les contrats d'IA 2027, à combiner avec la fiche Microsoft ; article OCTO sur l'agent comme produit, volet modèle économique et coût des échecs.
