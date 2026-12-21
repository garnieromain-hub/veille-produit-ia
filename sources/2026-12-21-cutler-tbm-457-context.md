# TBM 457: Context, Context, Context

**Référence** : John Cutler, The Beautiful Mess, 19 décembre 2026, billet de newsletter, https://cutlefish.substack.com/p/tbm-457-context-context-context

**Axe** : Product management (IA appliquée au produit)

## 1. L'idée clé
Le contexte n'est pas un stock à transmettre aux machines : il émerge de l'action, l'intention en fait partie, et il n'est jamais terminé. À vouloir le rendre lisible pour les agents, on risque de « fabriquer de la certitude » et de figer un contexte obsolète ; il faut des systèmes qui s'attendent à ce que le contexte change.

## 2. Ce qui est nouveau
**Par rapport à** : les billets précédents de Cutler, [TBM 452](2026-11-19-cutler-tbm-452-contexting.md) (le contexte se construit dans le travail partagé) et [TBM 455](2026-12-14-cutler-tbm-455-specificity.md) (la précision se construit ensemble), et le discours dominant sur l'ingénierie de contexte et la portabilité du contexte des agents ([CIO.com](2026-12-09-cio-standards-portabilite-contexte-agents.md), [Khchiche](2026-12-16-jdn-khchiche-contexte-interoperable.md)).
- **Le contexte comme récapitulatif de la série** : le billet assemble les idées des TBM 452 et 455 en onze propositions ; une part notable est donc une redite.
- **Le risque de boucle auto-renforcée** : nourrir les agents avec un contexte disponible mais périmé, puis réinjecter leurs sorties comme nouveau contexte, fige ce qui devrait évoluer. C'est l'apport le plus neuf face au discours sur le « contexte comme actif ».
- **Le code comme reconstruction de l'intention passée** : en brownfield, le code porte les décisions historiques (Peter Naur) ; Cutler note que les usines logicielles IA réussissent surtout en greenfield.
- **Un garde-fou pour les PM** : beaucoup de problèmes sont bien structurés, et « un cheval plus rapide » suffit souvent ; il faut savoir qualifier la classe du problème avant de le traiter comme inédit.
- **Générer plus d'actions ne vaut rien sans observabilité** : investir autant dans la compréhension des effets que dans la production d'interventions.

## 3. Résumé
Cutler part de l'omniprésence du mot « context » (ingénierie de contexte, intention, spécifications, usines logicielles) et précise qu'il est lui-même PM à temps plein sur une offre de plateforme et de service pour une société de capital-investissement. Il déroule ensuite une suite de propositions. 1) Savoir quelle colline gravir, comment la gravir, si l'on progresse et quand on est arrivé sont des problèmes différents (problèmes bien et mal structurés de Simon, problèmes pervers de Rittel et Webber ; l'hypothèse de Riemann comme cas où le sommet bouge). 2) On comprend ce qu'on veut en agissant, comme les créateurs de contenu IA ou les artistes (Rick Rubin). 3) L'intention est du contexte : en brownfield, le code est la meilleure reconstruction de l'intention passée (Naur), d'où le succès des usines logicielles surtout en greenfield ; il cite l'outil Scientist de GitHub. 4) Faire formuler clairement un besoin relève du « petit miracle », ce qui explique l'attrait du spec-driven chez les ingénieurs. 5) Les résultats se découvrent, mais les formuler reste utile pour avoir quelque chose à observer (exemple de la valeur client d'un opérateur télécom sur huit ans). 6) Risque de fabriquer de la certitude pour satisfaire les besoins d'information des machines. 7) Plus d'actions n'améliorent pas l'intention sans visibilité sur leurs effets. 8) Un cheval plus rapide suffit souvent. 9) L'incertitude n'empêche pas de mieux décider maintenant (Residuality Theory de Barry O'Reilly, boucle OODA de John Boyd). 10) Il faut des systèmes qui s'attendent à ce que le contexte soit créé, modifié, dégradé. Il conclut par dix affirmations, dont : le contexte émerge de l'action, l'intention est du contexte, le rendre lisible pour une machine l'aplatit, il n'est jamais fini. Aucun chiffre.

## 4. Citations et noms
**Citations** :
- « Nous façonnons notre contexte pendant qu'il nous façonne, donc le contexte n'est jamais terminé. » (« We shape our context while it shapes us, so context is never finished. »), John Cutler
- « Nous risquons de fabriquer de la certitude pour satisfaire les besoins d'information des machines. » (« We're at risk of manufacturing certainty to satisfy the information needs of machines. »), John Cutler
- « Nous comprenons ce que nous voulons en agissant. » (« We act our way into an understanding of what we want. »), John Cutler

**Noms cités** :
- *Herbert Simon (1973)* : distinction entre problèmes bien et mal structurés.
- *Rittel et Webber (1973)* : notion de problèmes pervers (« wicked problems »).
- *Rick Rubin* : producteur cité sur la création comme découverte de ce qu'on veut.
- *Peter Naur (1985)* : la programmation comme construction de théorie, le code comme trace de l'intention.
- *Scientist (GitHub)* : outil de comparaison de deux implémentations en production.
- *Barry O'Reilly, Residuality Theory* : concevoir pour survivre à des stress imprévus.
- *John Boyd, boucle OODA* : la décision comme hypothèse, l'action comme test.

## 5. Mots-clés
contexte partagé, agents IA, discovery, spécifications, pensée systémique, contrepoint

## Lecture CPO
- **Implications** :
  - Avant d'industrialiser des fichiers de contexte pour les agents, prévoir leur révision : qui les met à jour, à quel rythme, et comment on évite de réinjecter des sorties générées comme vérité.
  - Qualifier chaque opportunité (problème bien structuré ou non) avant de choisir entre spécification détaillée et exploration.
  - Mesurer les effets des changements livrés autant qu'on accélère leur production : l'observabilité produit devient le goulot quand l'IA multiplie les actions.
- **Fiabilité** : praticien et essayiste influent, PM en poste, sans produit IA à vendre. Prise de position argumentée, appuyée sur des références classiques ; pas de données.
- **Maturité** : Signal faible : un contrepoint encore minoritaire face à l'élan du « context engineering » et des standards de portabilité.
- **Réutilisation** : table ronde (« Le contexte des agents est-il un actif ou un flux ? ») avec les fiches sur la portabilité du contexte ; post LinkedIn sur « fabriquer de la certitude pour les machines » ; encadré contrepoint dans un article OCTO sur l'agent comme produit.
