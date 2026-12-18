# Cohere lance North Code, une plateforme de développement assisté par IA sous contrôle des entreprises

**Référence** : Louise Costa, Le Monde Informatique, 17 décembre 2026, article (annonce d'éditeur), https://www.lemondeinformatique.fr/donnees-ia/cohere-lance-north-code-une-plateforme-de-developpement-assiste-par-ia-sous-controle-des-entreprises

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Cohere lance North Code, une plateforme d'agents de développement pour grands comptes dont l'argument n'est pas la puissance des agents mais leur contrôle : un plan de contrôle centralisé fixe les modèles autorisés, les outils, les commandes exécutables et les serveurs MCP accessibles aux agents, impose des validations humaines, plafonne les budgets et trace chaque appel aux modèles.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Hubert, gouverner l'autonomie des agents](2026-12-16-jdn-hubert-gouverner-autonomie-agents.md), qui posait le plan de contrôle et le mandat de l'agent comme concepts ; la fiche [AWS Greenlight](2026-12-09-jdn-polge-aws-greenlight-preuve-agents.md), garde-fous déterministes côté hyperscaler ; le discours dominant des outils de code IA, centré sur la productivité du développeur individuel.
- **Le plan de contrôle devient une fonctionnalité produit vendue au DSI** : là où Hubert en faisait un principe de gouvernance, Cohere le livre sous forme de console qui s'applique aussi bien au poste du développeur qu'aux espaces d'exécution cloud.
- **Gouvernance et FinOps dans le même outil** : budgets par utilisateur ou par équipe, mesure de l'adoption et journal d'audit des appels aux modèles sont intégrés, alors que la facture des agents est d'ordinaire suivie à part.
- **Neutralité de modèle comme argument** : l'entreprise branche les modèles de plusieurs fournisseurs ou ses propres points d'inférence ; Cohere se positionne en couche de contrôle plutôt qu'en fournisseur de modèle exclusif.
- **Socle open source assumé** : la plateforme s'appuie sur OpenCode et T3 Code et sur les modèles à poids ouverts de Cohere, et la revue de code vient du rachat de cubic (novembre 2026).

## 3. Résumé
L'article part de la progression de l'IA dans les équipes de développement pour présenter North Code, plateforme d'agents couvrant le cycle de vie logiciel, destinée aux grandes entreprises et aux environnements sensibles. Elle tourne aujourd'hui sur une infrastructure Cohere dédiée à chaque organisation ou sur le compte cloud du client ; un déploiement sur site est annoncé pour 2027. Les agents implémentent, explorent une base de code, refactorisent, écrivent des tests et assurent de la maintenance ; à chaque pull request, un agent examine les changements, explique les problèmes et propose des corrections, sur la technologie de cubic, la validation humaine avant production restant de mise. Le cœur de l'annonce est la gouvernance : un plan de contrôle centralisé définit modèles, outils, commandes et connexions MCP autorisés, permet d'exiger une validation humaine ou de bloquer des actions sensibles, et ajoute budgets, mesure d'adoption et audit. Les conversations locales restent sur les postes, prompts et code ne partent que vers les points d'accès approuvés. L'article se termine sur l'intégration aux outils existants (forge, tickets, CI/CD, documentation, identité) et sur la possibilité pour l'IT de publier skills, instructions et serveurs MCP internes. Ni tarif ni concurrent ne sont mentionnés.

## 4. Citations et noms
**Citations** :
- « Les prompts et le code ne sont transmis qu'aux points d'accès aux modèles approuvés par l'organisation. » (Le Monde Informatique, d'après Cohere)
- « Cohere précise que les conversations locales des agents restent stockées sur les postes des développeurs. » (Le Monde Informatique)

**Noms cités** :
- *Cohere* : éditeur canadien de modèles, qui lance North Code.
- *North Code* : la plateforme d'agents de développement annoncée.
- *Cohere Model Vault* : offre d'hébergement de modèles de Cohere, utilisable par North Code.
- *cubic* : spécialiste de la revue de code par IA, racheté par Cohere en novembre 2026, à la base de l'agent de revue de PR.
- *OpenCode*, *T3 Code* : projets open source sur lesquels repose la plateforme.
- *MCP (Model Context Protocol)* : protocole de connexion des agents aux outils, dont les serveurs sont filtrés par le plan de contrôle.

## 5. Mots-clés
gouvernance des agents, plan de contrôle, agents IA, garde-fous, finops, souveraineté

## Lecture CPO
- **Implications** :
  - Le critère d'achat d'un outil de code IA glisse de « quel agent code le mieux » à « qui fixe les règles et qui voit la facture » : à intégrer dans les grilles de choix des DSI.
  - La publication de skills, d'instructions et de serveurs MCP internes par l'IT fait de la plateforme d'ingénierie un produit interne, avec ses utilisateurs (les développeurs) et sa feuille de route.
  - Les budgets par équipe ouvrent la voie à une imputation du coût des agents par produit ou par flux de valeur.
- **Fiabilité** : annonce d'éditeur relayée sans regard critique ni citation de dirigeant ; aucun client, aucun chiffre d'usage, aucun tarif.
- **Maturité** : Tendance émergente : le plan de contrôle des agents de dev devient un argument commercial chez plusieurs éditeurs, sans retour d'usage publié ici.
- **Réutilisation** : présentation client DSI sur le choix d'une plateforme d'agents de dev (contrôle, neutralité de modèle, coûts) ; article OCTO « l'agent comme produit » (le plan de contrôle comme fiche de poste de l'agent), à croiser avec la fiche Hubert ; post LinkedIn « l'agent de dev se vend désormais au DSI, plus au développeur ».
