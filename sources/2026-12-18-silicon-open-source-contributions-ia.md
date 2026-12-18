# En 2026, les contributions IA auront divisé l'open source

**Référence** : Clément Bohic, Silicon.fr, 17 décembre 2026, article (panorama des politiques de projets), https://www.silicon.fr/open-source-1375/open-source-contributions-ia-231203

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Face à l'afflux de contributions générées par des LLM, les grands projets open source n'ont pas trouvé de doctrine commune : Zig interdit tout usage, Go exige un humain capable d'expliquer chaque ligne, Rust tolère sous conditions avec un plafond chiffré, Python recommande la transparence. Le point commun est que la capacité de relecture humaine est devenue la ressource rare à protéger.

## 2. Ce qui est nouveau
**Par rapport à** : le discours dominant, qui mesure l'IA de code au volume produit et à la vitesse ; la fiche [Sahni, dev et QA quand l'IA écrit le code](2026-11-23-cio-sahni-dev-qa-code-ia.md), qui situait déjà le goulot dans la vérification, mais en entreprise.
- **Des règles écrites et opposables, projet par projet** : l'article compare des politiques formelles, là où les entreprises en restent souvent à des chartes d'usage générales.
- **Un quota de contributions IA** : Rust suspend les fusions au moins 10 jours si plus de la moitié des PR fusionnées sur six semaines viennent de LLM, première régulation par le volume repérée dans la veille.
- **Protéger la relève** : LLVM et Python réservent les tickets d'initiation (« good first issues », « easy ») aux contributeurs sans IA, pour préserver la formation des nouveaux.
- **Le texte humain plus protégé que le code** : Rust interdit les LLM pour la documentation, les tickets et les descriptions de PR, Go demande des résumés écrits à la main ; c'est la parole du contributeur qu'on veut authentique.

## 3. Résumé
L'article rappelle qu'avant les LLM, une pull request signalait un intérêt et un engagement durable ; ce signal s'est brouillé. Rust a formalisé cette année des règles parce que les contributions IA saturaient ses mainteneurs : usage privé libre, LLM interdits pour la documentation, les commentaires, tickets et descriptions de PR, tolérance avec divulgation pour la traduction, les changements triviaux, la recherche de bugs vérifiée et des bots de revue approuvés, expérimentation encadrée de code « llm-assisted » non critique, et plafond de 50 % des PR fusionnées sur six semaines. Zig bannit les LLM entièrement, au nom de son « poker des contributeurs » qui mise sur les contributeurs de long terme, et juge les apports IA majoritairement négatifs. Go veut des contributeurs humains capables d'expliquer chaque ligne et cite Flutter (agents préapprouvés, tickets reproductibles) et LLVM (divulgation, IA tolérée pour traduire ou relire, interdite sur les « good first issues ») comme proches. Python recommande de divulguer, de tester, de préserver la rétrocompatibilité, réserve ses tickets « easy » aux non-utilisateurs d'IA et met en garde sur les tests modifiés par LLM. L'article n'a pas de conclusion séparée ni de chiffre sur le volume réel de contributions IA.

## 4. Citations et noms
**Citations** :
- « Nous avons des relecteurs humains. Nous attendons des contributeurs humains en face. » (politique du projet Go, citée par Silicon.fr)
- « Zig a banni les LLM sur toute la ligne. » (Clément Bohic)

**Noms cités** :
- *Rust* : politique la plus détaillée, avec plafond de 50 % et étiquette « llm-assisted ».
- *Zig* : interdiction totale, philosophie du « poker des contributeurs ».
- *Go* : contributeur humain responsable de chaque ligne, résumés écrits à la main.
- *Flutter*, *LLVM* : politiques proches de Go, citées par lui.
- *Python* : approche fondée sur la divulgation et les tests.

## 5. Mots-clés
vérification, goulot d'étranglement, gouvernance IA, qualité, compétences

## Lecture CPO
- **Implications** :
  - Pour une équipe produit qui ouvre ses dépôts aux agents, la question n'est pas « faut-il autoriser l'IA » mais « quelle capacité de relecture veut-on protéger » ; le plafond de Rust est une idée transposable.
  - Réserver des tâches d'initiation aux juniors sans IA est une réponse concrète au risque de perte de compétences.
  - Exiger qu'un humain explique chaque changement rejoint la question de la redevabilité sur le travail des agents.
- **Fiabilité** : journaliste spécialisé qui synthétise des politiques publiques de projets, vérifiables ; pas de donnée sur les volumes réels.
- **Maturité** : Tendance émergente : les grands projets formalisent tous une politique, mais sans convergence.
- **Réutilisation** : post LinkedIn « Rust plafonne l'IA à 50 % des PR : et vous ? » ; table ronde sur la relecture comme goulot de l'IA de code ; présentation client sur la charte d'usage des agents de dev, avec les quatre postures comme éventail.
