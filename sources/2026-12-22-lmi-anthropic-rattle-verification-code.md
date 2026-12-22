# Anthropic dévoile Rattle, un langage pour vérifier le code généré par l'IA

**Référence** : Louise Costa, Le Monde Informatique, 21 décembre 2026, article (annonce d'un projet publié sur GitHub le 17 décembre 2026), https://www.lemondeinformatique.fr/donnees-ia/anthropic-devoile-rattle-un-langage-pour-verifier-le-code-genere-par-l-ia

**Axe** : IA appliquée au produit

## 1. L'idée clé
Puisque les modèles écriront une part croissante du logiciel, Anthropic parie sur la preuve mathématique plutôt que sur la relecture : Rattle, langage expérimental dérivé de Rust, oblige à accompagner le code de contrats et de preuves vérifiées jusqu'aux instructions x86, et fournit aux agents les outils pour produire les deux.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [OCTO, Dompé, goulot amont et aval du SDLC](2026-12-05-octo-dompe-goulot-amont-aval-sdlc.md) (quand les agents codent, le goulot passe à la spécification et à la validation), la fiche [CIO, Rubin, tests du code IA sur les systèmes anciens](2026-12-10-cio-rubin-tests-code-ia-systemes-anciens.md), et le discours dominant selon lequel le code généré se contrôle par les tests et la revue humaine.
- **La vérification formelle comme réponse au volume de code généré** : au lieu d'ajouter des tests ou des relecteurs, le code n'est considéré comme vérifié que si ses preuves passent (sauf modules déclarés non prouvés). C'est une version radicale de la « spécification vérifiable » en amont décrite chez OCTO.
- **Des preuves jusqu'au code machine** : Anthropic fournit un modèle formel des processeurs x86 et des processus Linux, ce qui va au-delà des approches qui s'arrêtent au code source.
- **Des démonstrateurs qui visent la performance** : un zlib vérifié environ 1,5 fois plus rapide que libdeflate à la décompression (premiers benchmarks), un petit compilateur vérifié, un moteur de ray tracing avec virgule flottante. L'argument habituel « prouvé donc lent » est contesté, mais seulement sur des démonstrateurs.
- **Un éditeur de modèles qui construit son propre outillage de preuve** : l'assistant AnTT a vérifié plus de 230 000 théorèmes de Mathlib, et Anthropic dit y avoir vérifié une démonstration liée à l'hypothèse de Riemann obtenue avec Claude, non évaluée par les pairs.

## 3. Résumé
L'article part des enjeux de fiabilité du code produit par les grands modèles de langage : Anthropic a publié le 17 décembre 2026 sur GitHub, sous licence Apache 2.0, Rattle, un langage expérimental qui associe génération de code et vérification formelle, en anticipant une implication croissante de l'IA dans la production logicielle. Rattle reprend la syntaxe, le système de types, la bibliothèque standard et la gestion mémoire de Rust. Les fonctions portent des contrats (requires pour les préconditions, ensures pour les garanties) écrits dans AnTT, assistant de preuve maison ; le compilateur les transforme en obligations de preuve, et un programme n'est pas vérifié tant qu'elles ne sont pas validées. La vérification descend jusqu'au code machine grâce à un modèle formel de x86 et des processus Linux. Les démonstrateurs : zlib vérifié (environ 1,5 fois plus rapide que libdeflate en décompression selon les premiers benchmarks), un compilateur pour un petit langage d'expressions, un moteur de ray tracing. AnTT a vérifié plus de 230 000 théorèmes de Mathlib, et Anthropic affirme avoir vérifié une démonstration autour de l'hypothèse de Riemann réalisée avec Claude, sans évaluation par les pairs. L'article finit sur les objectifs : compilations de débogage jusqu'à dix fois plus rapides que Rust, recompilations incrémentales sous 100 ms, et un public de développeurs de logiciels systèmes, pilotes, noyaux et infrastructure, avec des outils pour que des agents IA écrivent du Rattle et ses preuves.

## 4. Citations et noms
**Citations** :
- Rattle est « un langage expérimental qui vise à renforcer la fiabilité du code généré par l'intelligence artificielle », Louise Costa, Le Monde Informatique (pas de citation directe d'Anthropic dans l'article).
- L'objectif est de « garantir la correction du code à chaque étape de la compilation », Louise Costa.

**Noms cités** :
- *Anthropic* : éditeur de Claude, auteur de Rattle.
- *Rattle* : langage expérimental dérivé de Rust, avec vérification formelle intégrée.
- *AnTT* : assistant de preuve développé par Anthropic, dans lequel s'écrivent les contrats.
- *Rust* : langage de référence dont Rattle reprend syntaxe et types, et étalon de performance de compilation.
- *Lean, Mathlib* : assistant de preuve et sa bibliothèque mathématique, dont AnTT a vérifié plus de 230 000 théorèmes.
- *zlib, libdeflate* : bibliothèque de compression réimplémentée et vérifiée, et référence non vérifiée de comparaison.
- *Claude* : modèle d'Anthropic, crédité dans la démonstration autour de l'hypothèse de Riemann.

## 5. Mots-clés
code généré par l'ia, vérification, qualité, agents de code, spécification

## Lecture CPO
- **Implications** :
  - Pour les CTO et responsables plateforme : la question « comment faire confiance au code généré » commence à recevoir des réponses outillées autres que la revue humaine ; à surveiller pour les composants critiques (systèmes, sécurité, embarqué).
  - Pour les PM techniques : la valeur se déplace vers l'écriture des contrats (ce que le code doit garantir), une compétence de spécification plus que de codage.
  - Pas de décision à prendre à court terme : projet expérimental, démonstrateurs et objectifs, aucun usage en production cité.
- **Fiabilité** : article d'actualité qui relaie l'annonce d'Anthropic, éditeur qui a intérêt à rendre ses agents de code plus crédibles ; benchmarks « premiers » et non indépendants, démonstration mathématique non évaluée par les pairs.
- **Maturité** : Signal faible : projet open source expérimental d'un seul éditeur, mais qui matérialise une piste (prouver plutôt que relire) appelée à compter si le volume de code généré continue d'augmenter.
- **Réutilisation** : article OCTO sur le goulot de la validation quand les agents codent (avec la fiche Dompé) ; post LinkedIn « prouver plutôt que relire » ; table ronde sur la qualité du code généré.
