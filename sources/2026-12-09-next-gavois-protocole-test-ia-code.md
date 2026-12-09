# Comment Next teste les IA qui génèrent du code : scripts, Rust piégé, assembleur, debug…

**Référence** : Sébastien Gavois, Next, 8 décembre 2026, article méthodologique, https://next.ink/272438/comment-next-teste-les-ia-qui-generent-du-code-script-rust-piege-assembleur-debug/

**Axe** : IA appliquée au produit

## 1. L'idée clé
Les benchmarks publics ne suffisent pas pour juger une IA qui code : ils sont exposés à la contamination et ne ressemblent pas au travail réel. Next construit donc son propre protocole, avec des tâches maison non publiées, des pièges volontaires et une relecture humaine, pour comparer les modèles de manière reproductible malgré leur caractère non déterministe.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Torres sur les evals](2026-10-16-torres-ai-evals-habitude-discovery.md) (evals construites par l'équipe produit à partir de ses propres cas) et la fiche [Pandey sur les tests de modèles ML](2026-11-23-venturebeat-pandey-tests-ml-production.md) (les tests qui passent mais ratent la production) ; discours dominant : on compare les modèles de code à leurs scores sur des classements publics.
- **Un test qui récompense le refus de coder** : l'exercice Rust contient une contradiction volontaire, et la bonne réponse est de signaler l'erreur sans produire de code. C'est un cas d'eval rarement présent dans les benchmarks, qui mesure le jugement plutôt que la production.
- **Des tâches proches du réel** : extension Chrome vérifiée automatiquement avec Playwright, script d'initialisation de serveur, CSV de plusieurs millions de lignes, trois bugs cachés à la main dans une application de 42 000 lignes. On passe du problème isolé au chantier crédible.
- **Une comparaison prompt seul contre agent** : la création d'un OS en assembleur est faite d'abord par simple prompt, puis avec un agent (Pi.dev), ce qui isole l'apport du harnais.
- **Limite** : l'article ne publie aucun résultat ; les chiffres et la comparaison de plus de 20 modèles locaux sont annoncés pour plus tard. L'apport se limite au protocole.

## 3. Résumé
L'article part d'une difficulté : une IA générative est statistique, deux réponses à la même question peuvent différer, ce qui complique toute comparaison. Next choisit de garder les paramètres par défaut (température non fixée à zéro), sauf la fenêtre de contexte, limitée à 32 768 tokens, pour tester les modèles comme les utilisateurs s'en servent. Première brique : des benchmarks publics, HumanEval+ (164 problèmes Python, version EvalPlus) et MultiPL-E (une vingtaine de langages), avec l'avertissement que ces jeux peuvent avoir servi à l'entraînement. Deuxième brique : des tests maison dont les prompts restent secrets pour éviter la contamination : un exercice Rust piégé, une extension Chrome testée avec Playwright, un script d'initialisation de VPS testé script par script, un OS en assembleur (prompt seul puis agent Pi.dev), l'analyse d'un CSV compressé de plus de 100 Mo, et la chasse à trois bugs dans une application de 42 000 lignes. La notation est sur 100 : pas de note sans résultat, 0 si c'est faux ou si l'application ne démarre pas, 100 si le résultat correspond au prompt, avec une relecture humaine systématique pour les tests maison. Les modèles testés vont des petits modèles aux dernières générations d'OpenAI et d'Anthropic ; les résultats, dont une analyse de plus de 20 modèles en local, viendront dans un article suivant.

## 4. Citations et noms
**Citations** :
- « Nous avons donc décidé de laisser tous les paramètres par défaut, à l'exception de la fenêtre de contexte », Sébastien Gavois
- « Chaque test est noté sur 100, avec un même principe », Sébastien Gavois

**Noms cités** :
- *HumanEval+ / EvalPlus* : benchmark public de 164 problèmes Python, issu d'OpenAI, utilisé comme socle.
- *MultiPL-E* : benchmark multilingue (une vingtaine de langages).
- *Playwright* : outil de test automatisé du navigateur, utilisé pour vérifier l'extension Chrome générée.
- *Pi.dev* : agent de code utilisé pour comparer prompt seul et approche agentique.
- *OpenAI, Anthropic* : éditeurs dont les derniers modèles font partie du panel.

## 5. Mots-clés
evals, qualité, benchmark, agents de code, harnais agentique

## Lecture CPO
- **Implications** :
  - Pour choisir un outil de code IA, un classement public ne suffit pas : construire un petit jeu de tâches maison, non publiées, tirées du code réel de l'équipe.
  - Inclure dans ses evals des demandes contradictoires où la bonne réponse est de refuser ou de questionner : c'est le comportement qu'on attend d'un bon développeur.
  - Mesurer séparément le modèle et le harnais (prompt seul contre agent) avant d'arbitrer un budget d'outillage.
- **Fiabilité** : média tech indépendant, sans intérêt commercial ; protocole décrit en détail mais prompts non publiés, donc non reproductible de l'extérieur ; aucun résultat à ce stade.
- **Maturité** : Pratique établie : les evals maison contre la contamination des benchmarks sont une pratique reconnue ; l'article la rend lisible pour un public non spécialiste.
- **Réutilisation** : présentation client « comment choisir son assistant de code » (trame d'eval en six tâches) ; post LinkedIn sur le test qui récompense le refus de coder.
