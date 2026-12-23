# Pourquoi SAP veut mettre la main sur Pigment

**Référence** : Thierry Derouet, InformatiqueNews, 22 décembre 2026, article d'analyse, https://www.informatiquenews.fr/sap-pigment-rachat-planification-entreprise-317454

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
L'ERP gère les opérations et garde les données, mais la planification se fait encore largement sur tableur. En entrant en négociations exclusives pour racheter Pigment, SAP veut récupérer la couche de simulation qui manque à son « entreprise autonome » : Pigment modéliserait les scénarios, les agents Joule exécuteraient les décisions validées. L'intégration, la consolidation financière et la réversibilité restent des points ouverts.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Maddyness sur les fintechs les mieux financées](2026-12-16-maddyness-fintechs-financement-2026.md) (la levée de Pigment vue comme un succès de financement), la fiche [Crunchbase sur les rachats de 2027](2026-12-09-crunchbase-predictions-acquisitions-2027.md) (les acheteurs préfèrent acheter des capacités d'IA que les construire) et la fiche [SAP Autonomous Enterprise](2026-11-23-cio-sap-autonomous-enterprise-caio.md) (le concept vu par le Chief AI Officer de SAP).
- **La prédiction de Crunchbase se vérifie sur une licorne française** : environ 3 milliards (dollars selon CNBC et Axios, euros selon le Financial Times, montant non confirmé par SAP) pour une société valorisée 2,3 milliards de dollars deux mois plus tôt. Ce serait la plus grosse acquisition de SAP depuis Qualtrics (8 milliards de dollars en 2018).
- **La planification comme chaînon manquant de l'entreprise autonome** : la fiche SAP présentait des agents qui agissent dans l'ERP. Ici, la simulation de scénarios devient l'étape préalable à l'action des agents, et le calcul doit rester déterministe même quand les agents s'en servent.
- **Un recul historique sur l'EPM** : Hyperion racheté par Oracle (3,3 milliards de dollars, 2007), puis OutlookSoft par SAP, Adaptive Insights par Workday (1,55 milliard de dollars, 2018). Selon BARC, les outils de pilotage de SAP séduisent surtout les clients déjà équipés de ses logiciels.
- **Les limites dites dès l'annonce** : le connecteur actuel entre SAP et Pigment ne fonctionne que dans un sens, BARC émet des réserves sur la consolidation financière complexe, et l'application n'est pas qualifiée SecNumCloud, même si l'hébergement (S3NS) l'est.

## 3. Résumé
L'article part de l'annonce : SAP entre en négociations exclusives pour racheter Pigment, fondée en 2019 par Éléonore Crespo et Romain Niccoli, avec une finalisation possible au premier semestre 2027, sous réserve des consultations et autorisations. Le montant n'est pas communiqué ; la presse anglo-saxonne avance environ 3 milliards. Pigment avait levé 250 millions de dollars en octobre 2026 (tour mené par le Scaleup Europe Fund) sur une valorisation de 2,3 milliards, et revendique plus de 100 millions de dollars de revenus récurrents annualisés, en doublement sur un an. L'auteur pose ensuite le problème : l'ERP enregistre, mais simuler des scénarios se fait encore sur tableur ; selon BARC (mars 2026), moins de 20 % des entreprises ont entièrement intégré leurs processus de planification et d'analyse. Il rappelle l'histoire de l'EPM (Hyperion, OutlookSoft, Adaptive Insights). Il décrit l'apport de Pigment : relier les données SAP à celles d'autres outils (Salesforce, RH) et modéliser leurs liens, avec des clients comme Danone, Siemens, Unilever, Uber, Anthropic, Europcar ou L'Oréal (masse salariale). Il présente le moteur Graphite, qui sépare stockage et calcul, et la promesse IA : Pigment affirme que 85 % des nouveaux indicateurs de sa plateforme sont créés par des agents. Vient le scénario de Christian Klein : Pigment simule, les agents Joule exécutent. Le texte nuance : connecteur à sens unique, intégration difficile, concurrence d'Anaplan (Polaris), Workday et Oracle. Il finit sur la souveraineté : hébergement sur PREMI3NS (S3NS, SecNumCloud 3.2) mais application non qualifiée, et une enquête USF où 6 % seulement des répondants jugent suffisantes les garanties de réversibilité de l'ERP cloud de SAP.

## 4. Citations et noms
**Citations** :
- « SAP envisage d'acquérir Pigment, la licorne française fondée en 2019 par Éléonore Crespo et Romain Niccoli », Thierry Derouet

**Noms cités** :
- *Pigment (moteur Graphite)* : éditeur français de planification d'entreprise, cible du rachat.
- *Éléonore Crespo, Romain Niccoli* : cofondateurs, appelés à continuer de diriger Pigment.
- *SAP, Christian Klein, Joule* : acheteur, son directeur général et ses agents, au cœur de la stratégie d'« entreprise autonome ».
- *Scaleup Europe Fund* : fonds public-privé qui a mené la levée d'octobre 2026.
- *Oracle (Hyperion), Workday (Adaptive Insights), Anaplan (Polaris)* : concurrents et précédents de rachats dans l'EPM.
- *OutlookSoft, Qualtrics* : précédents rachats de SAP.
- *BARC* : cabinet d'analyse, chiffres sur l'intégration de la planification et réserves sur la consolidation.
- *USF* : association des utilisateurs francophones de SAP, enquête sur la réversibilité.
- *S3NS (PREMI3NS), SecNumCloud* : hébergement qualifié de Pigment.
- *CNBC, Axios, Financial Times* : sources des estimations du montant.

## 5. Mots-clés
logiciel métier, fusions-acquisitions, planification, agents IA, souveraineté, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Pour un DAF ou une DSI client de Pigment : anticiper la feuille de route, les prix et la réversibilité après rachat, et poser la question de la neutralité vis-à-vis des sources non SAP (Salesforce, RH) qui faisaient sa valeur.
  - Pour le pilotage de portefeuille : la planification de scénarios devient une brique de l'outillage agentique de l'ERP. Le choix d'outil de planification n'est plus séparé du choix de plateforme.
  - Le principe « calcul déterministe, hypothèses contrôlées » est une règle de conception utile pour tout produit où des agents s'appuient sur des modèles chiffrés.
  - Signal capital-risque : une licorne européenne de l'IA appliquée à la gestion sort par rachat plutôt que par introduction en Bourse, conformément aux prévisions de consolidation.
- **Fiabilité** : analyse de presse IT, sources multiples (BARC, USF, presse anglo-saxonne). Le montant est une estimation non confirmée, le chiffre de 85 % d'indicateurs créés par des agents est une affirmation de Pigment. L'opération n'est pas finalisée.
- **Maturité** : Tendance émergente : les éditeurs d'ERP rachètent la planification pour alimenter leurs agents, mais l'opération n'est pas conclue et l'intégration reste à démontrer.
- **Réutilisation** : présentation client DSI ou DAF sur le pilotage de portefeuille et la dépendance aux plateformes ; post LinkedIn (« l'ERP enregistre, la planification simule, les agents exécutent ») ; table ronde investissement sur les sorties des licornes françaises.
