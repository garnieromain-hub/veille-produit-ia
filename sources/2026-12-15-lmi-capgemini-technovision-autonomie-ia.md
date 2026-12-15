# En 2027, l'autonomie de l'IA mettra les entreprises à l'épreuve

**Référence** : la rédaction, Le Monde Informatique, 14 décembre 2026, article (compte rendu des prévisions TechnoVision 2027 de Capgemini, publiées le 17 novembre 2026), https://www.lemondeinformatique.fr/donnees-ia/en-2027-l-autonomie-de-l-ia-mettra-les-entreprises-a-l-epreuve

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Selon Capgemini, la multiplication des agents autonomes va faire de 2027 une année de test pour la gouvernance des entreprises. Comme on ne pourra ni suivre toutes les interactions entre agents ni expliquer le comportement des modèles, il faudra superviser à plusieurs niveaux et surtout savoir confiner un agent qui dérive, même sans comprendre pourquoi.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [re:Invent 2026, la tour de contrôle des agents](2026-12-07-itforbusiness-reinvent-2026-tour-controle-agents.md) (supervision outillée par les clouds), la fiche [Palo Alto, l'identité des agents](2026-11-30-lmi-palo-alto-agents-ia-acces-cloud.md) (journalisation et identités non humaines) et la fiche [Johnson, qui porte la responsabilité de l'agent](2026-12-11-cio-johnson-responsabilite-agents.md). Le discours dominant demande de la gouvernance des agents sans dire à quel niveau elle s'exerce.
- **La combinatoire comme argument** : 15 agents donnent 105 paires d'interactions possibles, et près de 720 000 pour 1 000 agents et 200 systèmes agentiques. Les fiches précédentes parlaient de prolifération ; celle-ci montre pourquoi la supervision agent par agent ne suffit pas (des décisions localement cohérentes peuvent produire un effet global contraire).
- **Une supervision à trois niveaux** : par agent, par système multi-agents, puis centralisée, avec la capacité de limiter les actions collectives et d'interrompre un agent. C'est une architecture de contrôle, pas seulement un outil.
- **Le confinement plutôt que l'explicabilité** : puisque les modèles restent opaques, l'enjeu se déplace vers la limitation des effets d'un dysfonctionnement dont on ignore la cause, à partir de signaux simples (outils non autorisés, dérive des coûts, temps de réponse, non-respect des consignes). Rupture nette avec le discours sur l'IA explicable, sans dispenser de documentation ni d'audit.
- Sur la cybersécurité, la R&D et le commerce agentique : redite du discours dominant ; seul chiffre, 26 % des organisations se disent capables de corriger une faille critique en moins de 24 heures (source non précisée).

## 3. Résumé
L'article présente les prévisions TechnoVision 2027 de Capgemini, publiées le 17 novembre, autour d'un fil : les DSI devront concilier l'autonomie des agents avec la maîtrise des risques et des ressources. Cinq tendances sont déroulées.
1. **Supervision complexifiée** : le nombre d'interactions explose (105 paires pour 15 agents, près de 720 000 dans un parc de 1 000 agents et 200 systèmes). Capgemini recommande trois niveaux de supervision et liste les besoins : identification et autorisations des agents, traçabilité des interactions, suivi de la consommation, limitation des actions collectives, interruption en cas de dérive.
2. **Confinement de l'IA** : faute de pouvoir analyser le comportement des modèles, il faut pouvoir contenir un dysfonctionnement et suspendre un agent avant qu'il n'affecte d'autres composants.
3. **Cybersécurité accélérée** : l'IA raccourcit le délai d'intervention, alors que seules 26 % des organisations corrigent une faille critique en moins de 24 heures ; chaque agent doté d'accès est un point d'entrée. Les SOC s'automatisent (qualification des alertes, réponse), les analystes gardant les politiques et l'arbitrage, avec le risque qu'une réponse automatique bloque un service légitime.
4. **IA agentique et R&D** : exploration de plus d'hypothèses (molécules, matériaux, ingénierie, simulation) et, dans le logiciel, génération, vérification et correction de code sous validation. Les gains dépendent de la fiabilité, des données et de l'intégration ; Capgemini ne les chiffre pas.
5. **Commerce agentique** : les acheteurs délèguent la comparaison des offres, les distributeurs confient déjà catalogue, prix et réassort à des agents. Il faut rendre ses données exploitables par les agents, assurer l'interopérabilité, authentifier les acteurs automatisés et définir ce qui est déléguable.

## 4. Citations et noms
**Citations** :
- L'enjeu se déplace « de l'explicabilité vers la limitation des effets » (reformulation de l'article, d'après Capgemini).

**Noms cités** :
- *Capgemini, TechnoVision 2027* : rapport annuel de tendances technologiques, unique source de l'article.
- *SOC (centre opérationnel de sécurité)* : fonction appelée à s'automatiser avec les agents.
- *Commerce agentique* : délégation de l'achat à des assistants, côté acheteur comme côté distributeur.

## 5. Mots-clés
autonomie des agents, gouvernance IA, supervision des agents, sécurité, commerce agentique, agents IA

## Lecture CPO
- **Implications** :
  - Pour un produit agentique, prévoir dès la conception un « coupe-circuit » et des signaux de dérive observables (outils appelés, coût, latence, respect des consignes) : c'est une fonctionnalité, pas de l'exploitation.
  - Dans un portefeuille d'agents, raisonner en interactions et pas seulement en agents : chaque nouvel agent augmente la surface de supervision de façon combinatoire, argument pour limiter la prolifération.
  - Pour les produits de commerce, traiter les agents acheteurs comme un nouveau canal : données lisibles par machine, authentification des agents, règles de délégation.
- **Fiabilité** : prévisions d'un intégrateur qui vend l'accompagnement correspondant ; le calcul combinatoire est élémentaire et illustratif, le chiffre de 26 % n'est pas sourcé, aucun gain n'est mesuré. Compte rendu journalistique sans regard critique.
- **Maturité** : Tendance émergente : la supervision et le confinement des agents s'imposent dans le discours des intégrateurs et des clouds, mais restent peu outillés et peu documentés en production.
- **Réutilisation** : présentation client DSI (le calcul 15 agents = 105 paires en une diapositive pour justifier une gouvernance du parc d'agents) ; post LinkedIn « On n'expliquera pas l'agent, on le confinera » ; article OCTO sur l'agent comme produit (le coupe-circuit comme exigence produit).
