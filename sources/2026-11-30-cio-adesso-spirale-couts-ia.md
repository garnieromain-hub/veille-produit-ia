# How Adesso defies the AI cost spiral

**Référence** : Manfred Bremmer, CIO.com, 27 novembre 2026, étude de cas (entretien avec Frank Dobelmann, CTO d'Adesso, complété par l'étude AI Pulse de KPMG), https://www.cio.com/article/4250252/how-adesso-is-coping-with-the-ai-cost-spiral.html

**Axe** : Investissement tech (IA appliquée au produit)

## 1. L'idée clé
En passant du développement agile au développement par agents, l'ESN allemande Adesso a multiplié sa consommation de tokens par environ cent en un an. Elle reprend la main avec une passerelle centrale qui rend chaque coût visible, des agents à tâche unique, des modèles standard prescrits, des modèles ouverts sur son propre cluster GPU, et une refonte de ses contrats clients : le coût des tokens devient une ligne à expliquer et à refacturer.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Uber, budget IA et réglages des agents](2026-11-20-uber-budget-ia-reglages-agents-code.md) (réglages par défaut centralisés côté client final), la fiche [IT Social sur les jetons moins chers et la facture plus salée](2026-11-24-itsocial-jetons-moins-chers-facture-ia.md) (budgéter en jetons par tâche) et la fiche [Databricks sur la fidélité aux modèles](2026-11-20-bdm-databricks-fidelite-modeles-ia.md) (routage de modèles).
- **Le point de vue d'une ESN** : Uber gérait son propre budget ; Adesso doit expliquer le coût des tokens à ses clients, absent des contrats 2024. Il prévoit le retour du forfait (périmètre plus précis grâce aux agents), des modèles à la valeur (bonus-malus, partage des gains) et une refacturation transparente des tokens.
- **Des agents à tâche unique, pour le coût autant que la qualité** : l'approche interne « Ronin Yolo » donne une seule mission à chaque agent spécialisé puis le termine, pour limiter l'accumulation de contexte et le travail non demandé. Un levier proche de la compaction d'Uber, mais par conception plutôt que par réglage.
- **Une passerelle comme socle de mesure** : toutes les requêtes passent par l'AI Hub (environ 450 milliards de tokens de données d'usage, 4 800 employés), multi-tenant, qui ouvre aussi les modèles locaux aux clients. La télémétrie de tous les projets sert à mieux estimer les futurs chantiers agentiques, faute d'historique.
- **Modèles ouverts sur GPU interne** : jusqu'à neuf mois de retard sur les modèles commerciaux, mais suffisants pour de nombreux usages ; l'investissement serait amorti par les coûts évités, sans chiffre publié.
- **Ce qui est mesuré et ce qui ne l'est pas** : jusqu'à 60 % de gain de productivité sur certains projets, convertis en plus de logiciel livré, pas en projets moins chers ; les développeurs ne sont pas évalués à leur consommation de tokens, mais sur les résultats des projets.

## 3. Résumé
L'article part de l'étude AI Pulse de KPMG : près d'un quart des dirigeants ont du mal avec les coûts à l'usage, 42 % n'ont qu'une vue partielle de leurs dépenses IA, 33 % peinent à comprendre leur structure (tokens compris). Adesso, ESN de Dortmund, l'a vécu : selon son CTO Frank Dobelmann, la consommation de tokens a été multipliée par environ cent en un an, une crise de croissance au moment où l'IA passe de l'expérimentation au contrôle du ROI. Au printemps 2025, après deux jours de séminaire avec des éditeurs (SAP, Microsoft, Salesforce) et des experts, l'entreprise crée une « AI Force » de spécialistes du développement. D'abord centrée sur des assistants de code bon marché, elle bascule à l'automne 2025 avec les modèles agentiques comme Claude Opus et donne à chaque développeur 50 euros par mois de budget d'essai hors centre de coût, pour apprendre plutôt que consommer ; la consommation devient exponentielle. La passerelle AI Hub, construite tôt, donne la transparence des coûts. Côté clients, Adesso fait tourner en parallèle équipes agiles et agentiques avec des indicateurs définis, puis bascule complètement ; les premiers projets ont des budgets de tokens fixes, et les gains atteignent jusqu'à 60 %, convertis en plus de logiciel livré. L'article décrit ensuite les garde-fous (passage du prompt engineering au « harness » ou « loop » engineering, bacs à sable, agents à tâche unique « Ronin Yolo »), la mesure (indicateurs sur l'AI Hub, bientôt dans Power BI, télémétrie de tous les projets), le choix des modèles (le plus puissant n'est pas le plus économique, modèles standard redéfinis, modèles ouverts sur cluster GPU pour la souveraineté) et les personnes (pas d'évaluation à la consommation, bootcamps et gamification). Il conclut sur les modèles d'affaires : retour du forfait, rendant viables des modernisations de mainframe jusque-là non rentables, modèles à la valeur et refacturation transparente des tokens.

## 4. Citations et noms
**Citations** (traduites de l'anglais, lui-même traduit de l'allemand) :
- Frank Dobelmann : « Nos agents reçoivent exactement une mission, puis mettent fin à leur engagement. » (« Our agents receive exactly one assignment and then terminate their engagement. »)
- Frank Dobelmann, sur les développeurs : « Aujourd'hui, ils doivent aussi surveiller la consommation de tokens et les coûts associés. » (« Today, they also have to keep an eye on token consumption and associated costs. »)
- Frank Dobelmann : « Les modèles open source locaux renforcent la souveraineté technologique et réduisent la dépendance aux modèles frontière américains. » (« Local open-source models increase technological sovereignty and reduce dependence on US frontier models. »)

**Noms cités** :
- *Adesso* : ESN de Dortmund, sujet de l'étude de cas.
- *Frank Dobelmann* : CTO d'Adesso, source principale.
- *KPMG, AI Pulse* : étude sur la visibilité des dépenses IA (42 % de vue partielle, 33 % qui peinent sur la structure de coûts).
- *SAP, Microsoft, Salesforce* : éditeurs présents au séminaire fondateur de 2025.
- *Claude Opus* : modèle agentique cité comme tournant de l'automne 2025.
- *AI Hub* : passerelle LLM interne d'Adesso, multi-tenant.
- *AI Force* : équipe interne chargée de la transformation du développement.
- *Ronin Yolo* : approche interne d'agents à tâche unique.
- *Harness engineering, loop engineering* : discipline d'encadrement des agents (bacs à sable, environnements définis, périmètre étroit).
- *Power BI* : outil prévu pour exposer les indicateurs.

## 5. Mots-clés
coûts des tokens, FinOps, retour d'expérience, modèles ouverts, tarification IA, harnais agentique

## Lecture CPO
- **Implications** :
  - Faire passer toutes les requêtes IA par une passerelle unique avant de passer à l'échelle : sans elle, aucun pilotage du coût par projet ou par produit n'est possible.
  - Concevoir les agents par tâche unique et à durée de vie courte, pour contenir le contexte et la facture.
  - Côté achats de prestations, s'attendre à voir les tokens refacturés et à des forfaits ou bonus-malus revenir : prévoir la clause de transparence.
  - Mesurer les équipes sur ce qu'elles livrent, pas sur leur consommation, tout en rendant le coût visible aux développeurs.
- **Fiabilité** : étude de cas journalistique fondée sur le seul témoignage du CTO, qui a intérêt à présenter Adesso comme maître de ses coûts auprès de ses clients. Chiffres internes non vérifiables (x100, 60 %, 450 milliards de tokens), économies du cluster GPU non chiffrées ; étude KPMG citée sans méthodologie.
- **Maturité** : Tendance émergente : passerelles, routage et refacturation des tokens apparaissent chez plusieurs acteurs (Uber, Adesso), mais les modèles contractuels côté ESN restent à l'état d'intention.
- **Réutilisation** : article OCTO ou présentation client sur l'impact des agents sur le modèle économique des ESN (forfait, refacturation des tokens, bonus-malus), en miroir de la fiche Uber côté client final ; post LinkedIn sur le x100 de tokens en un an et la réponse « un agent, une mission » ; table ronde FinOps IA.
