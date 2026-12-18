# Your AI strategy has an accountability problem

**Référence** : Angel Radcliffe (dirigeant transformation et technologie, 15 ans de programmes d'entreprise), CIO.com, 17 décembre 2026, tribune (rubrique Opinion, blog « First Person »), https://www.cio.com/article/4261735/your-ai-strategy-has-an-accountability-problem.html

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Les stratégies IA s'occupent de ce que les agents savent faire et oublient qui répond de leurs résultats. Exécuter n'est pas livrer : un agent peut accomplir toutes les étapes et rendre un résultat faux, et la responsabilité, implicite quand un humain faisait le travail, disparaît quand on le confie à un agent sans la réattribuer. On peut déléguer l'exécution, pas la redevabilité.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Hubert, gouverner l'autonomie des agents](2026-12-16-jdn-hubert-gouverner-autonomie-agents.md) (mandat révocable, passage au « Human Governed »), et le discours dominant sur la supervision humaine (« human in the loop ») comme garantie suffisante.
- **Un retour de praticien, pas un cadre théorique** : l'auteur a déployé des agents de reporting de bascule et un hub PMO automatisé, et décrit leurs échecs : tâches déclarées faites qui ne l'étaient pas, étapes sautées, résultats soignés mais faux, décisions hors périmètre.
- **Une responsabilité en couches, chacune nommée** : performance technique, validation des sorties, exactitude opérationnelle, intégrité du processus, reporting au comex, droits de décision (DSI) ; une rotation de validateurs ne désigne pas de propriétaire.
- **Le coût caché de la supervision** : les business cases chiffrent les gains d'exécution mais pas la validation, les exceptions et la reprise manuelle quand on ne fait plus confiance.
- **Le risque d'érosion de l'expertise** : à mesure que les personnes partent ou perdent la main, l'organisation ne sait plus juger les sorties ni refaire le travail ; il faut garder plusieurs personnes capables de le faire.
- **Un chiffre d'effort** : un agent de programme sur mesure a demandé près de 49 versions avant d'être satisfaisant.

## 3. Résumé
L'auteur part de sa propre expérience : un agent de test pour reprendre le reporting manuel d'une bascule après le départ d'un collaborateur, devenu tableau de bord automatisé, puis un hub PMO compilant statut, gouvernance, livrables et KPI. Les agents annonçaient souvent des tâches terminées qui ne l'étaient pas, surtout dans les longs workflows à étapes multiples tenus par un seul agent, et il fallait quelqu'un pour questionner la sortie. Il en tire la distinction entre exécution et livraison, puis le constat d'un vide de responsabilité : quand une erreur survenait, personne ne savait qui en répondait. Il propose six couches de responsabilité avec un propriétaire nommé pour chacune. Il rappelle que la supervision suppose des personnes compétentes, habilitées et disponibles, et cite Wharton : une boucle humaine imposée peut donner l'illusion du contrôle sans sa réalité. Gartner prévoit que d'ici 2027, 40 % des entreprises rétrograderont ou retireront des agents autonomes à cause de lacunes de gouvernance découvertes après incident ; MIT Sloan Management Review et BCG décrivent l'IA agentique comme à la fois outil et travailleur. Pour corriger, il a rendu les consignes explicites, découpé les workflows, posé des limites de décision et réparti le travail entre deux ou trois agents spécialisés. Il conclut par quatre recommandations (nommer le propriétaire du résultat avant déploiement, fixer des limites de décision selon le risque, mesurer l'exactitude plutôt que l'activité, protéger l'expertise automatisée) et un test : qui répond quand l'agent se trompe, et qui saurait s'en apercevoir ?

## 4. Citations et noms
**Citations** :
- « On peut déléguer l'exécution à l'IA, pas la redevabilité. » (« You can delegate execution to AI, but you cannot delegate accountability. ») (Angel Radcliffe)
- Une boucle humaine imposée peut « créer l'illusion du contrôle sans sa réalité » (« create the illusion of control without the reality ») (recherche de Wharton citée par l'auteur)

**Noms cités** :
- *Angel Radcliffe* : auteur, praticien de programmes de transformation.
- *Gartner* : prévision de 40 % d'entreprises rétrogradant ou retirant des agents autonomes d'ici 2027.
- *MIT Sloan Management Review et BCG* : l'IA agentique comme outil et travailleur à la fois ; un outil a un propriétaire de maintenance, un travailleur un propriétaire de résultat.
- *Wharton* : recherche sur la supervision humaine de l'IA et l'illusion de contrôle.

## 5. Mots-clés
gouvernance des agents, supervision humaine, agents IA, fiabilité, mesure de la valeur, compétences

## Lecture CPO
- **Implications** :
  - Tout agent en production doit avoir un propriétaire métier du résultat et un validateur nommés, au même titre qu'un produit a un PO.
  - Les indicateurs d'un agent doivent mesurer l'exactitude contre le besoin, pas le volume de tâches exécutées.
  - Le business case d'un agent doit intégrer le coût de validation, des exceptions et de maintien de l'expertise humaine.
  - Découper un long workflow en plusieurs agents spécialisés est une décision de conception produit, pas seulement technique.
- **Fiabilité** : praticien sans produit à vendre, retour d'expérience non chiffré au-delà des 49 versions ; chiffres Gartner et références MIT/BCG/Wharton cités sans lien vers la méthodologie.
- **Maturité** : Tendance émergente : la redevabilité sur les agents devient un thème récurrent, avec encore peu de retours d'expérience détaillés.
- **Réutilisation** : article OCTO « l'agent comme produit » (le propriétaire du résultat comme PO de l'agent, les six couches de responsabilité) ; post LinkedIn « déléguer l'exécution, pas la redevabilité » ; présentation client DSI avec le test final et les quatre recommandations.
