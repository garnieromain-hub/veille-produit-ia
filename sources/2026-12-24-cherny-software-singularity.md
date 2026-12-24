# We are entering the software singularity

**Référence** : Boris Cherny (créateur de l'équipe Claude Code chez Anthropic), blog personnel, 21 décembre 2026, billet (relayé par Simon Willison le 23 décembre), https://borischerny.com/ai/2026/12/21/software-singularity.html

**Axe** : Product management (IA appliquée au produit)

## 1. L'idée clé
Le logiciel entre dans sa « singularité » : le point où construire un logiciel devient plus rapide que de le planifier. Il ne faut pas pour cela des machines plus intelligentes que l'humain, seulement des machines qui transforment vite une idée en logiciel qui fonctionne ; le goulot n'est plus le code mais la capacité à formuler ce qu'il faut construire.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [Mollick, machines construites en dormant](2026-12-23-mollick-machines-construites-en-dormant.md) et [Sfeir, le PM à l'ère de l'IA exponentielle](2026-10-15-sfeir-pm-ere-ia-exponentielle.md), qui proposaient déjà de remplacer la roadmap par l'exploration ; et la fiche [InformatiqueNews sur la délégation du code](2026-12-24-informatiquenews-derouet-developpeurs-deleguer-code.md), qui mesure un écart entre code produit et logiciel livré.
- **La fin de la roadmap racontée de l'intérieur** : l'équipe Claude Code est passée de feuilles de route à six mois (4 à 6 mois de travail réel) à 2-3 mois, puis un mois, avant d'abandonner la planification à long terme ; là où Sfeir le recommandait, Cherny le décrit comme un fait vécu.
- **Le travail principal devient de dire quoi construire** : la thèse déplace le goulot vers la spécification et l'arbitrage, donc vers le rôle produit, quand la fiche InformatiqueNews le place dans la relecture, les tests et le déploiement.
- **Des chiffres internes extrêmes** : part du code fusionné écrite par Claude passée d'un faible pourcentage à plus de 80 % en quinze mois, puis presque 100 % ; un ingénieur produit produirait ce que produisaient 10 à 100 ingénieurs il y a deux ans (chiffre renvoyant à un dépôt auprès de la SEC).
- **Le « frottement » comme grille historique** : chaque saut d'abstraction (assembleur, langages de haut niveau, prompt) réduirait d'un ordre de grandeur le coût entre l'intention et la machine et élargirait le nombre de gens capables de programmer.
- **Les limites admises par l'auteur** : la coordination avec les fonctions non techniques, les autres équipes et les processus de l'entreprise reste lente, et guider les modèles vers des systèmes cohérents demande encore un gros effort humain.

## 3. Résumé
Cherny part de l'histoire de la programmation : code machine en 1948, langages de haut niveau (COBOL, Python, Java…), puis aujourd'hui le prompt, que le modèle traduit en code. Il introduit la notion de frottement (ce que les économistes appellent coût de transaction) entre ce qu'on veut et ce que la machine fait, et découpe trois ères : code machine et assembleur (1948-1957), langages de haut niveau (1957-2024), prompt (depuis 2024). Chaque saut a réduit le frottement d'environ un ordre de grandeur et élargi la population capable de programmer. Il passe ensuite aux agents : la durée des tâches qu'un modèle mène seul serait passée d'environ 50 minutes (mars 2025) à 30-40 heures (mise à jour METR du quatrième trimestre 2026), et l'on arrive aux « agents qui gèrent des agents ». Chez Anthropic, Claude Code est lancé en février 2025 ; la part du code fusionné écrite par Claude passe de quelques pour cent à plus de 80 % en quinze mois, puis presque 100 %, et l'auteur dit ne plus écrire de code à la main depuis plus d'un an. Il cite d'autres entreprises (Google, environ trois quarts du nouveau code ; Airbnb, environ 60 % ; Coinbase, plus de 95 % ; Spotify, Shopify, GM). Il affirme que les défauts livrés ont baissé, tout en racontant un revers : un bogue de mars a rendu Claude « oublieux » pendant deux semaines en passant tous les contrôles, manqué par Opus 4.6 lors d'un rejeu mais repéré par Opus 4.7, et transformé depuis en cas de test. L'accélération vient de la suppression successive des goulots (conception, code, demandes de permission, revue, fusion, revue de sécurité) et d'une culture qui laisse de petites équipes posséder de grands périmètres : des projets qui demandaient des centaines d'ingénieurs pendant des années (migration de l'API d'Anthropic vers Rust) prennent quelques personnes quelques mois. Exceptions : la coordination avec d'autres fonctions et certains grands projets d'infrastructure restent lents. Conséquence : les feuilles de route de l'équipe ont raccourci jusqu'à être abandonnées, et l'essentiel du travail consiste à formuler ce qu'il faut construire. Conclusion : la limite n'est plus le code mais l'imagination.

## 4. Citations et noms
**Citations** :
- « Nous entrons dans la singularité logicielle : le moment où un logiciel devient plus rapide à construire qu'à planifier. » (Boris Cherny ; « We are entering the software singularity: the point at which software becomes faster to build than to plan. »)
- « L'essentiel du travail nécessaire pour construire un logiciel n'est plus le code ; c'est de formuler ce qui doit être construit. » (Boris Cherny ; « most of the work it takes to build software is no longer the coding; rather, it is articulating what should be built. »)
- « Nous avons depuis renoncé aux feuilles de route à long terme. » (Boris Cherny ; « we have since given up on long-term roadmapping »)

**Noms cités** :
- *I. J. Good, Vernor Vinge, Ray Kurzweil, Robin Hanson* : penseurs de la singularité, dont l'auteur se distingue par une définition plus étroite.
- *METR* : organisme d'évaluation, source de la mesure de la durée des tâches menées seules par les modèles (30-40 heures fin 2026).
- *Claude Code, Opus 4.6, Opus 4.7 (Anthropic)* : outil et modèles de l'auteur ; exemple du bogue de mars et de sa détection.
- *Google, Airbnb, Coinbase, Spotify, Shopify, GM* : entreprises citées pour la part croissante de code écrit par l'IA (sources : Semafor, TechCrunch, Cointelegraph).
- *Simon Willison* : développeur et blogueur qui a relayé le billet.
- *Frottement (coût de transaction)* : grille de lecture de l'auteur pour les sauts d'abstraction en programmation.

## 5. Mots-clés
roadmap, rôle du PM, agents IA, goulot d'étranglement, productivité IA

## Lecture CPO
- **Implications** :
  - Si construire devient plus rapide que planifier, la valeur du PM se déplace de l'ordonnancement d'une roadmap vers la formulation précise de ce qu'il faut construire et vers l'arbitrage : compétence de spécification et de jugement à développer.
  - Remettre en question les roadmaps à six mois dans les équipes outillées par des agents, en les remplaçant par des cycles courts orientés résultats.
  - Les goulots résiduels sont organisationnels (coordination avec les métiers, autres équipes, processus) : c'est là qu'un CPO doit agir une fois le code accéléré.
  - Prévoir le cas inverse : un défaut qui passe tous les contrôles exige des tests construits à partir des incidents.
- **Fiabilité** : auteur juge et partie (créateur de Claude Code, Anthropic a intérêt à la thèse) ; chiffres internes non vérifiables, sauf le rapport de 10 à 100 qui renvoie à un dépôt SEC ; chiffres externes repris de la presse ; contexte d'une entreprise d'IA, pas représentatif d'une DSI ; la fiche InformatiqueNews du même jour nuance avec un écart mesuré entre code produit et versions livrées.
- **Maturité** : Signal faible : la fin de la roadmap est documentée dans une équipe très en avance, au cœur d'un éditeur d'IA ; rien n'indique encore que le phénomène s'étende aux organisations classiques.
- **Réutilisation** : post LinkedIn « plus rapide à construire qu'à planifier : que devient la roadmap ? » ; table ronde sur le rôle du PM quand le code n'est plus le goulot, à opposer aux chiffres de livraison de la fiche InformatiqueNews ; article OCTO sur la spécification comme nouvelle compétence produit.
