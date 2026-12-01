# Nadir Souabeg (Quai d'Orsay) : « Je pense qu'on ne sera jamais capable d'être totalement souverain »

**Référence** : Laurent Delattre, IT for Business, 30 novembre 2026, article (d'après une intervention au Tech Show Paris 2026), https://www.itforbusiness.fr/quai-dorsay-nadir-souabeg-souverainete-numerique-110554

**Axe** : Portefeuille numérique (Transformation des entreprises)

## 1. L'idée clé
Pour le directeur adjoint du numérique du Quai d'Orsay, la souveraineté totale est hors d'atteinte : l'État ne développera jamais toutes ses briques. Le vrai critère est la maîtrise, c'est-à-dire la capacité des équipes à administrer une solution de bout en bout, à contrôler le système d'exploitation et à analyser le code, même lorsqu'elle vient d'un fournisseur non européen.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Ariane succède à la DINUM](2026-11-30-next-ariane-succede-dinum.md) (des outils interministériels imposés aux ministères), la fiche [MAIF, maîtrise du patrimoine numérique](2026-12-01-lmi-maif-maitrise-patrimoine-numerique.md) (même logique de compétences internes, côté privé) et le discours dominant qui assimile souveraineté et fournisseur européen.
- **Un ordre d'achat explicite** : d'abord l'interministériel (par exemple Visio de la DINUM), puis le marché, et en dernier recours le développement interne. C'est une règle de gouvernance de portefeuille simple et réutilisable.
- **La maîtrise plutôt que l'origine** : des solutions de cybersécurité extra-européennes sont acceptées si elles sont installées localement, sans lien avec un cloud externe, et si le code est analysable. Cela nuance le discours « tout européen ».
- **Une IA interne réalisée avec une petite équipe** : DiploIA, qui fonctionne sans Internet, a produit en un mois environ 40 000 traductions, 5 000 transcriptions et plus de 5 000 synthèses, avec quatre data scientists et un expert en infrastructure. C'est un ordre de grandeur rare pour un usage interne de l'IA dans l'administration.
- **La résilience jusqu'au papier** : un mode dégradé sans réseau est prévu pour certaines applications, face à environ 400 millions d'attaques par an.

## 3. Résumé
L'article part du contexte : Nadir Souabeg, directeur adjoint du numérique au ministère de l'Europe et des Affaires étrangères, présente au Tech Show Paris 2026 un système d'information déployé dans plus de 160 pays pour environ 15 000 agents. L'architecture est en étoile, la sécurité est pilotée depuis la France (data centers à Paris et Nantes), certains services sont hébergés dans les ambassades pour limiter la latence, et le support fonctionne 24 h/24. Première partie, DiploIA : née d'une consultation des utilisateurs, cette IA tourne sans accès à Internet car les données sont sensibles ; en un mois, elle a produit environ 40 000 traductions, 5 000 transcriptions et plus de 5 000 synthèses, avec une équipe de quatre data scientists et un expert en infrastructure. Deuxième partie, « Acheter à l'étranger, garder la main ici » : le ministère regarde d'abord les outils interministériels, puis le marché, et ne développe qu'en dernier recours. Le critère décisif est de pouvoir administrer la solution de bout en bout ; certaines solutions extra-européennes de cybersécurité sont donc utilisées, installées localement, à condition de maîtriser le système d'exploitation et d'analyser le code. D'où la conclusion qu'une souveraineté totale est impossible. Troisième partie, la cybersécurité : environ 400 millions d'attaques par an, surtout de la part d'acteurs étatiques ; l'enjeu est de détecter vite, alors que l'IA accélère les attaques, et de prévoir la panne totale, jusqu'au papier et au stylo.

## 4. Citations et noms
**Citations** :
- Nadir Souabeg : « Je pense qu'on ne sera jamais capable d'être totalement souverain. »
- Nadir Souabeg : « Il faut qu'on maîtrise au minimum le système d'exploitation et qu'on puisse analyser le code des solutions. »
- Nadir Souabeg : « DiploIA est d'abord né des besoins utilisateurs. »

**Noms cités** :
- *Nadir Souabeg* : directeur adjoint du numérique du ministère de l'Europe et des Affaires étrangères.
- *Ministère de l'Europe et des Affaires étrangères (Quai d'Orsay)* : système d'information dans plus de 160 pays, environ 15 000 agents.
- *DiploIA* : IA interne du ministère, hors ligne.
- *DINUM, Visio* : direction interministérielle du numérique et son outil de visioconférence, premier recours dans les achats.
- *Tech Show Paris 2026* : salon où l'intervention a eu lieu.

## 5. Mots-clés
souveraineté, secteur public, build vs buy, mutualisation, dépendance fournisseur, adoption IA

## Lecture CPO
- **Implications** :
  - Formaliser un ordre de recours (mutualisé, marché, puis développement interne) dans la gouvernance du portefeuille.
  - Remplacer le critère « origine du fournisseur » par un critère de maîtrise vérifiable : administration de bout en bout, accès au code, déploiement local.
  - Partir des besoins des utilisateurs pour l'IA interne : une petite équipe peut produire des usages massifs (traduction, transcription, synthèse) si le périmètre est clair.
  - Prévoir un mode dégradé pour les applications critiques dans l'analyse de risques.
- **Fiabilité** : un responsable public qui présente son propre SI lors d'un salon ; les chiffres (usages de DiploIA, attaques) sont déclaratifs et non détaillés. Compte rendu journalistique sans contradiction.
- **Maturité** : Pratique établie : la doctrine « mutualiser, acheter, puis construire » et l'IA interne hors ligne sont déjà en place, même si le discours sur la souveraineté partielle reste rare dans la bouche de l'État.
- **Réutilisation** : table ronde sur la souveraineté (« souveraineté totale impossible, maîtrise nécessaire ») ; présentation client secteur public sur la règle d'achat ; à croiser avec la MAIF pour un post LinkedIn « public et privé arrivent à la même doctrine : la maîtrise plutôt que l'origine ».
