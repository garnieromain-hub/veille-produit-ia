# School of Product 2026 - Building Frontier AI : des modèles aux produits d'entreprise

**Référence** : Gilliane Anastase et Arnaud Belchior, Blog OCTO, 1er décembre 2026, article (compte rendu de la conférence d'Ina Koleva, Product Manager chez Mistral AI, à la School of Product 2026), https://blog.octo.com/la-school-of-product-2026--building-frontier-ai--des-modeles-aux-produits-dentreprise

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Dans les projets d'IA d'entreprise, le modèle n'est plus le maillon faible : les échecs viennent de l'amont (quelle source lire, où elle est, ce que veulent dire les mots dans l'entreprise). On gagne davantage en travaillant la recherche d'information et la structure documentaire qu'en changeant de modèle, et la valeur ainsi accumulée reste dans l'entreprise si l'IA est « souveraine ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [T-Mobile sur le contexte des agents](2026-11-23-venturebeat-t-mobile-contexte-agents.md) (plus de contexte a dégradé les réponses), la fiche [Cutler TBM 452](2026-11-19-cutler-tbm-452-contexting.md) (critique du « tout écrire pour l'IA »), les autres comptes rendus de la School of Product 2026 ([Le Ticket](2026-11-23-le-ticket-school-of-product-2026.md), [Gazeau](2026-12-01-octo-school-of-product-gazeau-artisan-produit.md)) et le discours dominant selon lequel le choix du modèle fait la qualité.
- **Un chiffre d'éditeur sur la recherche, pas sur le modèle** : sur une analyse de documents financiers, la précision a été multipliée par 3,2 avec le même modèle, en passant d'une requête unique à une boucle (ouvrir le document, y naviguer, vérifier la preuve en contexte, recommencer si elle manque). C'est un éditeur de modèles qui dit lui-même que le gain n'est pas dans le modèle.
- **Quatre causes d'échec nommées** : choix aveugle de la source, recherche inefficace, données enfouies (tableaux, images, PDF de trois cents pages), vocabulaire abstrait (« client » ne veut pas dire la même chose au marketing et au recouvrement). Une grille de diagnostic plus précise que le « problème de contexte » des fiches précédentes.
- **Le coût d'une mauvaise réponse comme angle mort** : on mesure les tokens, la latence et le coût par appel, jamais le prix d'une réponse fausse ; sans ce chiffre, l'optimisation porte sur la mauvaise variable. Contrepoint direct aux débats FinOps centrés sur le coût des tokens.
- **La souveraineté posée comme question économique** : IA publique pour les tâches génériques, IA souveraine pour les activités sensibles (propriété intellectuelle, code propriétaire), parce que la valeur accumulée par l'usage reste chez le fournisseur dans un cas et dans l'entreprise dans l'autre. Le discours dominant en fait surtout une question réglementaire.

## 3. Résumé
Le compte rendu part d'un cas d'onboarding : on demande à un agent d'accueillir « Alex », mais l'équipe compte plusieurs Alexandre, dont un développeur back-end et un front-end, et l'agent se trompe alors qu'il a accès à la messagerie, au wiki et au SIRH. Ina Koleva en tire que le modèle n'est plus le goulot : le problème est de savoir quels documents l'IA doit lire, où ils sont et si les termes ont le même sens partout. Elle détaille quatre causes d'échec, connues même sans IA : choix aveugle de la source, recherche inefficace, données enfouies, vocabulaire abstrait. Un humain compense en demandant à un collègue ; un agent ne gère pas l'incertitude et répond quand même, parfois faux avec l'apparence du vrai, ce qu'elle juge dangereux. Point central : mesurer la qualité des réponses de façon impartiale. Sur des documents financiers, la précision a été multipliée par 3,2 à modèle constant grâce à une recherche en boucle, avec en prime moins de tokens consommés et moins d'émissions. Elle distingue ensuite IA publique et IA souveraine selon la sensibilité de l'activité, et pose la question de qui capte la valeur. Elle pointe l'angle mort le plus coûteux : on ne mesure pas le coût d'une mauvaise réponse. Conclusion : à la question de l'événement (« miser sur l'humain ou sur les agents ? »), la réponse est les deux, car une connaissance mal organisée ne limite pas seulement les agents, elle amplifie les divergences existantes. Les auteurs listent quatre actions : cartographier les sources de vérité, structurer la documentation (titres hiérarchisés, contenus datés, ce qui fait foi, archivage), indexer puis mesurer la qualité de recherche avant de changer de modèle, aligner le vocabulaire métier.

## 4. Citations et noms
**Citations** :
- « Le modèle n'est plus le maillon faible de l'équation. » (compte rendu de la conférence d'Ina Koleva)
- « Nous mesurons ce qui est facile à mesurer. » (Ina Koleva, sur le coût jamais mesuré d'une mauvaise réponse)
- « Sans cela, l'IA ne fait qu'accélérer ces divergences. » (les auteurs, sur une documentation mal structurée)

**Noms cités** :
- *Ina Koleva* : Product Manager chez Mistral AI, conférencière.
- *Mistral AI* : éditeur français de modèles, d'où vient le retour d'expérience et le chiffre de 3,2.
- *Gilliane Anastase et Arnaud Belchior* : auteurs du compte rendu (OCTO).
- *School of Product 2026* : conférence produit d'OCTO, thème « HUM(AI)N : miser sur l'humain ou sur les agents ? ».
- *IA publique / IA souveraine* : distinction proposée par la conférencière selon la sensibilité de l'activité et la captation de la valeur.

## 5. Mots-clés
agents IA, ingénierie du contexte, evals, qualité, souveraineté, hallucinations

## Lecture CPO
- **Implications** :
  - Avant de comparer des modèles, mesurer le taux de bonnes réponses de la chaîne de recherche actuelle : c'est là que se joue l'essentiel du gain.
  - Ajouter le coût d'une mauvaise réponse aux indicateurs des produits IA, à côté des tokens et de la latence, pour arbitrer sur la bonne variable.
  - Traiter la documentation interne (sources de vérité, vocabulaire métier partagé, archivage) comme un prérequis produit des agents, avec un propriétaire.
  - Classer les cas d'usage entre IA publique et IA souveraine selon la valeur qu'ils accumulent, pas seulement selon la conformité.
- **Fiabilité** : PM d'un éditeur de modèles, qui a intérêt à la fois au discours « souverain » et à vendre l'outillage de recherche ; compte rendu par OCTO, organisateur de l'événement. Le chiffre de 3,2 n'est accompagné ni du jeu de test ni de la méthode.
- **Maturité** : Tendance émergente : le déplacement du modèle vers la recherche et la donnée se confirme d'une source à l'autre, mais la mesure du coût d'une mauvaise réponse reste rare.
- **Réutilisation** : post LinkedIn « le modèle n'est plus le maillon faible » avec le chiffre de 3,2 ; présentation client sur les prérequis documentaires des agents ; table ronde sur la souveraineté comme question de captation de valeur.
