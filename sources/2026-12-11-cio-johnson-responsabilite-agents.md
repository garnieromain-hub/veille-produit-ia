# Who gets blamed for the agent? (Qui porte la responsabilité de l'agent ?)

**Référence** : Pete Johnson (field CTO IA chez MongoDB), CIO.com, 10 décembre 2026, tribune (opinion), https://www.cio.com/article/4258615/who-gets-blamed-for-the-agent.html

**Axe** : Transformation des entreprises (Portefeuille numérique)

## 1. L'idée clé
Quand l'IT ouvre ses données par MCP et laisse les métiers construire leurs agents, le pouvoir de construire et la responsabilité du résultat se séparent : l'IT répond des incidents et des dépassements de tokens qu'elle n'a pas causés. Il faut rétablir le lien par un contrat appliqué au niveau de la couche d'accès, comme pour les bases de données : une identité par agent, des droits limités, des budgets de tokens refacturés et un propriétaire métier nommé.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Benachour sur la responsabilité des agents](2026-11-23-itsocial-benachour-responsabilite-agents-ia.md) (trois rôles nommés avant la mise en service), la fiche [O'Callaghan sur MCP](2026-12-10-cio-ocallaghan-mcp-garde-fous.md) (une identité par agent, accès signés par le métier) et la fiche [Uber et son budget IA](2026-11-20-uber-budget-ia-reglages-agents-code.md).
- **Le coût fait partie de la responsabilité** : l'auteur associe la responsabilité des erreurs à celle de la facture. L'IT est accusée de dépassements de tokens alors que le métier qui construit et profite de l'agent ne paie pas toujours. Les fiches précédentes traitaient la responsabilité sans le budget.
- **Une donnée sur l'éclatement de la responsabilité** : selon une enquête Harris Poll pour Dataiku (685 DSI, juillet), la responsabilité d'une décision nuisible prise par un agent se répartit en cinq : partagée (23 %), IT centrale (21 %), équipes data et IA (20 %), sécurité et conformité (18 %), propriétaire métier (13 %). 81 % des DSI disent ne pas avoir de vue complète sur les agents construits hors des circuits officiels.
- **L'analogie du DBA** : les bases de données ont réglé la propriété partagée par un contrat (accès limité, journalisation, quotas) ; MCP devrait jouer ce rôle pour les agents. Le RACI n'est plus une diapositive, c'est la couche d'accès qui l'applique.
- **Une progression en quatre questions sur l'année** : l'agent fonctionne-t-il, combien coûte-t-il, comment le construire, à qui appartient-il. C'est une grille simple pour situer la maturité d'une organisation.

## 3. Résumé
L'auteur constate qu'en janvier, on se demandait si les agents fonctionnent, et qu'en fin d'année on se demande à qui ils appartiennent quand ils échouent, après être passé par le coût et la manière de les construire. Il oppose deux modèles opérationnels : l'IT construit tous les agents, ou l'IT expose les données par MCP et les métiers construisent les leurs. Le second passe à l'échelle mais crée le problème : l'autorité et la responsabilité se séparent. L'IT répond des incidents d'accès aux données et se fait reprocher des dépassements de tokens qu'elle n'a pas causés, tandis que le métier qui construit et profite de l'agent ne paie pas forcément. Il appuie le constat sur l'enquête Harris Poll pour Dataiku (responsabilité dispersée en cinq parts, 81 % des DSI sans vue complète sur les agents non officiels) et sur l'exemple d'Uber, qui a plafonné à 1 500 $ par mois et par outil de code IA les dépenses de tokens de ses employés (Bloomberg, juin). Il propose ensuite l'analogie des bases de données : le DBA accorde des accès limités, journalise et fixe des quotas, et les équipes applicatives construisent librement dans ce cadre. MCP doit devenir ce contrat pour les agents. Quatre recommandations suivent : une identité propre et des droits limités par agent, des budgets de tokens et une refacturation appliqués au niveau de l'accès, la traçabilité des échecs dans le système de référence, un propriétaire métier nommé pour chaque agent. Il répond enfin à trois objections : garder les agents à l'IT alimente le shadow AI, confier les agents au métier laisse la sécurité des données sans propriétaire, et sa proposition n'est qu'un RACI, mais appliqué par la couche d'accès. Il reconnaît que les secteurs réglementés relèvent l'exigence de traçabilité et que personne n'a encore entièrement résolu le problème.

## 4. Citations et noms
**Citations** :
- « Ceux qui ont le pouvoir de construire ne sont pas ceux qui répondent du résultat » (« The people with the authority to build aren't the people who answer for the result »), Pete Johnson.

**Noms cités** :
- *Pete Johnson, MongoDB* : auteur, field CTO IA chez un éditeur de bases de données.
- *Model Context Protocol (MCP)* : couche d'accès que l'auteur veut voir jouer le rôle de contrat entre IT et métiers.
- *Harris Poll, Dataiku* : enquête auprès de 685 DSI (juillet) sur la répartition de la responsabilité et la visibilité sur les agents.
- *Uber, Bloomberg* : plafond de 1 500 $ par mois et par outil de code IA, rapporté par Bloomberg en juin.
- *DBA (administrateur de bases de données)* : modèle de contrat de propriété partagée.
- *RACI* : matrice de responsabilités, que l'auteur propose de faire appliquer par la couche d'accès.
- *Shadow AI* : conséquence attendue si l'IT garde la main sur tous les agents.

## 5. Mots-clés
agents IA, gouvernance IA, responsabilité, FinOps, shadow AI, modèle opérationnel

## Lecture CPO
- **Implications** :
  - Chaque agent en production doit avoir un propriétaire métier nommé, qui porte à la fois sa valeur et sa facture : c'est la logique du financement par produit, appliquée à l'agent.
  - Dans le pilotage du portefeuille, refacturer les tokens au métier qui construit l'agent permet de faire de vrais arbitrages au lieu de laisser le coût dans le budget IT.
  - Côté plateforme, la couche d'accès (MCP ou autre) devient un produit interne qui porte identité, droits, quotas et traçabilité : il lui faut un PM.
- **Fiabilité** : tribune d'un field CTO de MongoDB, éditeur qui a intérêt à placer la couche de données et d'accès au centre de la gouvernance des agents (l'analogie avec la base de données n'est pas neutre). Les chiffres viennent d'une enquête commandée par Dataiku, autre éditeur intéressé, et d'un article de Bloomberg.
- **Maturité** : Tendance émergente. La question de la propriété des agents est largement posée, les mécanismes (refacturation des tokens, identité par agent) commencent tout juste, et l'auteur reconnaît que personne n'a de solution complète.
- **Réutilisation** : article OCTO sur l'agent comme produit (un agent, un propriétaire, un budget) ; post LinkedIn sur la répartition en cinq parts de la responsabilité ; présentation client sur le modèle opérationnel « l'IT ouvre l'accès, le métier construit ».
