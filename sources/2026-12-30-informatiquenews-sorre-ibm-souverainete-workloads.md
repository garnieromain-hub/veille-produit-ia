# Souveraineté numérique en France : dépasser l'approche binaire

**Référence** : Christophe Sorré (France CTO for Financial Services & Consumer Industry, IBM), InformatiqueNews, 29 décembre 2026, tribune libre (n'engage pas la rédaction), https://www.informatiquenews.fr/souverainete-numerique-secnumcloud-workloads-315476

**Axe** : Portefeuille numérique

## 1. L'idée clé
La souveraineté numérique ne consiste pas à choisir entre technologies européennes et américaines. SecNumCloud qualifie un service sur un périmètre, pas l'origine d'une technologie. La bonne question est : quel niveau de souveraineté pour quel workload, et face à quelle menace ?

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Vasques (IBM), prouver que l'on garde la main](2026-12-17-informatiquenews-vasques-ibm-souverainete-preuve.md) (même entreprise, même média), la fiche [Souveraineté, l'année des preuves](2026-12-23-informatiquenews-derouet-souverainete-annee-preuves.md) (arbitrage application par application chez Airbus) et la fiche [Numspot, la souveraineté choisie usage par usage](2026-11-25-itsocial-numspot-cloud-souverain-secteur-public.md).
L'idée d'un arbitrage par usage est déjà connue ; apports :
- **Une lecture précise de SecNumCloud (chapitre 19.6)** : siège statutaire dans l'UE, encadrement du capital et des droits de vote détenus par des entités non européennes, impossibilité technique pour un tiers non européen d'accéder aux données clients. Les fiches précédentes citaient le label sans en détailler les critères.
- **Quatre dimensions à ne pas confondre** : origine de la technologie, juridiction de l'opérateur, accès aux données, contrôle opérationnel. Une technologie américaine peut entrer dans un service qualifié si l'architecture et la gouvernance respectent les exigences.
- **Trois trajectoires selon l'obligation** : recours obligatoire (usages publics sensibles), recours volontaire fondé sur le risque (banques, assureurs, énergie, transport, industrie), hors SecNumCloud (la plupart des workloads privés, avec un niveau cible propre à chaque entreprise).
- **La criticité du workload compte plus que le secteur** : même dans un secteur régulé, tous les traitements n'exigent pas le même niveau. Plus fin que la segmentation par secteur courante.

## 3. Résumé
L'auteur part du constat d'un débat trop binaire, Europe contre États-Unis, qui ne reflète ni les chaînes technologiques réelles ni la logique de SecNumCloud. Ce référentiel qualifie un service sur un périmètre donné : il demande qui contrôle et administre le service, qui peut accéder aux données, et quelle autonomie subsiste si le fournisseur fait défaut. Le chapitre 19.6 impose un siège statutaire dans l'UE, encadre la détention du capital par des entités non européennes et interdit à un tiers non européen d'accéder techniquement aux données. Dès lors, une technologie américaine peut entrer dans un service qualifié si architecture, gouvernance et modèle opérationnel suivent. Mais SecNumCloud ne couvre pas toute la souveraineté : une offre qualifiée ne supprime pas les dépendances aux processeurs, systèmes d'exploitation et logiciels ; l'auteur propose quatre dimensions (juridique, données, opérationnelle, technologique). Il décrit ensuite trois trajectoires : recours obligatoire pour certains usages publics sensibles, recours volontaire fondé sur l'analyse de risque pour les secteurs critiques, et hors SecNumCloud pour la plupart des workloads privés. Il insiste sur la criticité du workload plutôt que sur le secteur. Conclusion : être souverain, c'est identifier les dépendances critiques, les rendre visibles, les maîtriser et disposer d'alternatives.

## 4. Citations et noms
**Citations** :
- « SecNumCloud ne qualifie pas l'origine d'une technologie, mais un service sur un périmètre donné. » (Christophe Sorré)
- « SecNumCloud protège là où le niveau de sensibilité l'exige. » (Christophe Sorré)
- « Quel niveau de souveraineté pour quel workload et face à quelle menace ? » (Christophe Sorré)

**Noms cités** :
- *Christophe Sorré* : auteur, directeur technique France d'IBM pour les services financiers et la grande consommation.
- *IBM* : employeur de l'auteur, cité uniquement dans sa biographie.
- *SecNumCloud (chapitre 19.6)* : référentiel de qualification de l'ANSSI, dont l'auteur détaille les critères d'immunité aux droits non européens.

## 5. Mots-clés
souveraineté, dépendance fournisseur, réversibilité, gestion des risques, rationalisation applicative

## Lecture CPO
- **Implications** :
  - Classer les workloads du portefeuille par criticité et menace, puis fixer un niveau de souveraineté cible par classe, plutôt qu'une règle unique par fournisseur ou par secteur.
  - Distinguer dans les grilles d'achat les quatre dimensions (origine, juridiction, accès aux données, contrôle opérationnel).
  - Rendre visibles les dépendances résiduelles (processeurs, OS, logiciels) même sur une offre qualifiée, et prévoir des alternatives.
- **Fiabilité** : tribune d'un dirigeant technique d'IBM, fournisseur américain qui a intérêt à ce que l'origine de la technologie ne soit pas un critère d'exclusion : conflit d'intérêts manifeste, même si IBM n'est jamais nommé dans le texte. Aucune donnée ; la lecture du référentiel est vérifiable mais présentée sous l'angle qui sert l'auteur.
- **Maturité** : Tendance émergente : l'arbitrage par usage s'installe (fiches Numspot, Airbus), mais la grille par workload reste peu outillée dans les entreprises.
- **Réutilisation** : présentation client sur la souveraineté par workload, avec les quatre dimensions en grille ; table ronde souveraineté en contrepoint des positions européennes (Clause de Souveraineté Ultime), en signalant l'origine de l'auteur.
