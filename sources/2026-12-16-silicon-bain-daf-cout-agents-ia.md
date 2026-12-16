# 77 % des DAF surpris par le coût des agents IA

**Référence** : la rédaction, Silicon.fr, 15 décembre 2026, article de reprise d'une enquête, https://www.silicon.fr/business-1367/bain-company-77-des-daf-surpris-par-le-cout-des-agents-ia-231161. Enquête source : Bain & Company, publiée le 23 novembre 2026, menée en octobre 2026 auprès de 150 directeurs et responsables financiers d'entreprises de plus de 1 Md$ de chiffre d'affaires (résultats non ventilés par pays).

**Axe** : Investissement tech (Transformation des entreprises)

## 1. L'idée clé
Les agents IA engagent des dépenses en temps réel, alors que la fonction finance les suit encore a posteriori : plus de trois DAF sur quatre ont déjà subi des coûts non budgétés, presque tous prévoient une hausse, mais très peu savent mesurer le coût par workflow ou couper automatiquement un agent qui dépasse sa limite.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [IT for Business, la facture des agents expliquée](2026-12-14-itforbusiness-agents-ia-facture-tokens-etude.md) et [Mota, le vrai coût des tâches IA](2026-12-09-cio-mota-doit-cout-par-tache-ia.md), qui défendaient le coût par tâche réussie et les plafonds d'exécution du point de vue technique, et la fiche [Gartner, effectifs et ROI de l'IA](2026-12-05-itforbusiness-gartner-effectifs-roi-ia.md), qui interrogeait déjà des directeurs financiers sur le financement de l'IA.
- **Le regard des DAF, chiffré** : 77 % ont constaté des coûts imprévus ou non budgétés liés à l'agentique. Les fiches précédentes décrivaient le mécanisme ; celle-ci mesure la surprise côté finance.
- **Le contrôle automatique est l'exception** : 17 % seulement peuvent ralentir ou arrêter un agent qui atteint sa limite de dépenses, et 10 % intègrent la quasi-totalité de ces coûts dans un reporting formel. Les plafonds recommandés par les fiches précédentes sont donc rarement en place.
- **L'intégration coûte plus que les modèles** : 36 % citent l'intégration des systèmes comme source de coûts, contre 24 % pour la facturation à l'usage des modèles. Cela confirme, côté finance, la thèse de Mota (le coût est autour du modèle).
- **Le coût par workflow va avec la satisfaction** : 75 % des entreprises qui le mesurent sont satisfaites des retours, contre 45 % des autres, avec la réserve explicite de Bain qu'aucun lien de cause à effet n'est établi.
- **Finance et IT peu intégrées** : 14 % seulement décrivent les deux fonctions comme très intégrées dans la gestion de ces coûts.

## 3. Résumé
L'article s'ouvre sur un constat : les agents IA dépensent en temps réel, la finance peine à suivre. Il résume l'enquête de Bain & Company (150 dirigeants financiers de grandes entreprises, octobre 2026) : 77 % ont subi des coûts imprévus, 17 % s'en disent très ou extrêmement inquiets. La dépense va pourtant croître : 97 % prévoient une hausse sur deux ans, dont 66 % d'au moins 25 %. Le suivi reste faible : 10 % intègrent la quasi-totalité de ces coûts dans un reporting formel. Une première partie (« 17 % savent couper un agent à sa limite ») montre que la supervision repose surtout sur des humains, ce que Bain juge difficile à tenir à grande échelle. Elle souligne aussi le délai de facturation du cloud, illustré par un agent qui a produit une facture AWS de 6 531 $, ramenée ensuite à 1 894 $. Une seconde partie (« Le coût par workflow, rarement mesuré ») relie la mesure du coût unitaire à la satisfaction (75 % contre 45 %), sans causalité établie. Elle situe les principales sources de coût dans l'intégration (36 %) plutôt que dans l'usage des modèles (24 %), et note que finance et IT restent peu coordonnées (14 %). L'article s'en tient aux constats et ne formule pas de recommandations.

## 4. Citations et noms
**Citations** :
- « Les agents IA engagent des dépenses en temps réel que les directions financières peinent à suivre. » (chapeau, Silicon.fr)
- La supervision humaine : « cette protection pourrait être difficile à tenir » (Bain & Company, rapporté par l'article).
- Sur le coût par workflow : « l'enquête n'établit pas de lien de cause à effet » (Bain & Company, rapporté par l'article).

**Noms cités** :
- *Bain & Company* : cabinet de conseil, émetteur de l'enquête (150 DAF, entreprises de plus de 1 Md$ de CA).
- *Amazon Web Services (AWS)* : exemple d'une facture de 6 531 $ générée par un agent, ramenée à 1 894 $.

## 5. Mots-clés
FinOps, coût par tâche, budgets IT, agents IA, gouvernance IA, enquête

## Lecture CPO
- **Implications** :
  - Pour un produit agentique interne ou commercialisé, prévoir dès la conception un plafond de dépense par agent avec arrêt automatique : 17 % seulement des grandes entreprises en disposent.
  - Exprimer le business case d'un agent en coût par workflow (unité métier), que le DAF peut suivre, plutôt qu'en tokens.
  - Budgéter l'intégration comme poste principal (36 % des sources de coûts), avant la facture des modèles.
  - Faire co-porter le suivi des coûts d'agents par la finance et l'IT, qui ne sont très intégrées que dans 14 % des cas.
- **Fiabilité** : cabinet de conseil qui vend de l'accompagnement à la transformation IA ; échantillon modeste (150), uniquement de grandes entreprises, sans ventilation par pays ; méthodologie résumée par l'article, questionnaire non reproduit. Bain signale lui-même l'absence de causalité sur le coût par workflow. L'article est une reprise sans voix extérieure.
- **Maturité** : Tendance émergente : le FinOps de l'agentique s'installe dans les fiches récentes, et l'enquête montre que les pratiques (plafonds, coût par workflow) restent minoritaires.
- **Réutilisation** : présentation client DAF ou DSI (quatre chiffres : 77 %, 97 %, 17 %, 14 %) ; post LinkedIn « Votre agent dépense en temps réel, votre DAF le découvre trente jours plus tard » ; article OCTO sur l'agent comme produit, volet économie unitaire et garde-fous de dépense.
