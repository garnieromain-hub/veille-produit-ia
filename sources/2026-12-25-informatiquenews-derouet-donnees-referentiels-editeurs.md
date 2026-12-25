# Les données sont-elles devenues plus précieuses que les logiciels qui les exploitent ?

**Référence** : Thierry Derouet, InformatiqueNews, 24 décembre 2026, article d'analyse court (rubrique « La bataille des référentiels »), https://www.informatiquenews.fr/ia-et-donnees-editeurs-sap-salesforce-307800

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
Avec l'IA, le modèle devient interchangeable et la valeur se déplace vers la couche de données, et plus encore vers sa signification : définitions, relations et règles métier. SAP, Salesforce, Snowflake et Databricks se battent donc pour contrôler cette couche sous les applications. En 2027, un DSI devra vérifier qu'il peut récupérer non seulement ses données, mais aussi les définitions qui les rendent exploitables.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Databricks lève 4 Md$ et libère son ontologie](2026-12-18-lemagit-databricks-levee-ontologie.md) (la couche de contexte comme produit d'un seul éditeur), la fiche [Larmaraud, le socle de données précède le modèle](2026-12-15-lmi-larmaraud-palantir-socle-donnees.md) et la fiche [Pourquoi SAP veut Pigment](2026-12-23-informatiquenews-derouet-sap-pigment-planification.md) (même auteur, la réversibilité d'un rachat SAP).
Thèse déjà posée par Larmaraud et la fiche Databricks ; apports :
- **Une vue d'ensemble des mouvements d'éditeurs sur un an** : SAP rachète Dremio (finalisé le 6 juillet) après Reltio, Salesforce intègre Informatica dans Data 360, Databricks rapproche transactionnel et analytique (Lakebase), SAP, Snowflake et Microsoft convergent sur Apache Iceberg. Les fiches précédentes traitaient chaque éditeur séparément.
- **La réversibilité étendue à la sémantique** : récupérer ses données ne suffit plus, il faut pouvoir récupérer ce qu'est un « client actif » ou un « chiffre d'affaires » dans le système. C'est une extension concrète du critère de réversibilité discuté dans les fiches souveraineté.
- **Un exemple simple de connaissance métier dispersée** : l'agent qui relance des factures doit savoir si deux fiches désignent le même client, si un avoir a été émis et ce qui reste dû, une connaissance qui n'est pas dans un seul logiciel.

## 3. Résumé
L'article part du partenariat de 200 M$ entre Snowflake et OpenAI (2 février) : la logique est d'amener les modèles vers les données plutôt que l'inverse. Guillaume Brandenburg (Databricks France) indique que 80 % des clients de Databricks utilisent au moins deux modèles ; l'auteur en tire que le modèle change, le patrimoine informationnel reste. Première partie, « Les éditeurs remontent à la source » : Arnaud Chiffert (Snowflake) résume l'enjeu, SAP rachète Dremio après Reltio (données de référence), et Informatica, racheté par Salesforce en novembre 2025, présente le 20 mai ses intégrations à Data 360. L'auteur insiste : le problème dépasse le stockage, comme le montre l'agent de relance de factures. Deuxième partie, « Le nouveau verrou de l'IA : la signification des données » : Databricks interroge directement les données opérationnelles de Lakebase sans copie analytique (juin, puis 7 décembre), SAP adopte Iceberg et un catalogue fondé sur Apache Polaris, Snowflake et Microsoft renforcent leur interopérabilité Iceberg (2 décembre). La question devient : qui définit les notions métier ? Conclusion : en 2027, les DSI devront pouvoir récupérer données, définitions, relations et règles, car « réapprendre à son informatique ce qu'est l'entreprise » coûte plus que changer de logiciel. Un encadré note qu'Informatica n'a gagné qu'un marché public informatique en 2026 (2507e titulaire).

## 4. Citations et noms
**Citations** :
- « Pas de fondation data, pas d'IA industrielle » (Arnaud Chiffert, Snowflake)
- « Le modèle peut changer, le patrimoine informationnel reste. » (Thierry Derouet)

**Noms cités** :
- *SAP* : rachète Dremio et Reltio, adopte Iceberg et Polaris pour contrôler la couche de données sous ses applications.
- *Salesforce, Informatica, Data 360* : rachat d'Informatica (novembre 2025) intégré à la plateforme de données de Salesforce.
- *Snowflake, Arnaud Chiffert* : partenariat de 200 M$ avec OpenAI ; porte-parole de la thèse « data d'abord ».
- *Databricks, Guillaume Brandenburg, Lakebase* : 80 % des clients multi-modèles ; architecture qui rapproche transactions et analytique.
- *OpenAI, Microsoft* : partenaires de Snowflake (modèles, interopérabilité Iceberg).
- *Dremio, Reltio* : spécialistes de la donnée rachetés par SAP.
- *Apache Iceberg, Apache Polaris* : formats et catalogue ouverts autour desquels les éditeurs convergent.
- *Loïc Duval* : journaliste d'InformatiqueNews, renvoyé pour un article antérieur sur le partenariat Snowflake-OpenAI.

## 5. Mots-clés
gouvernance des données, couche de contexte, réversibilité, dépendance fournisseur, fusions-acquisitions, logiciel métier

## Lecture CPO
- **Implications** :
  - Dans les contrats et les choix de plateforme, ajouter la récupération des définitions métier (glossaire, relations, règles) aux exigences de réversibilité, pas seulement l'export des données.
  - Pour un portefeuille applicatif, la question n'est plus seulement « quel ERP ou CRM » mais « qui possède le référentiel sémantique » : un arbitrage à porter au niveau du portefeuille, pas application par application.
  - Côté produit, les définitions métier deviennent un actif à gérer (propriétaire, versions), car les agents en dépendent.
- **Fiabilité** : analyse de journaliste, courte (2 minutes de lecture), fondée sur des annonces d'éditeurs et deux porte-parole d'éditeurs ; aucune donnée client ni avis d'analyste indépendant.
- **Maturité** : Tendance émergente : les rachats et convergences sont réels, mais la réversibilité sémantique n'est encore ni outillée ni contractualisée.
- **Réutilisation** : diapositive de présentation client DSI « la réversibilité de 2027 porte sur le sens des données » ; post LinkedIn sur la phrase « le modèle peut changer, le patrimoine informationnel reste », à croiser avec les fiches Databricks et Larmaraud.
