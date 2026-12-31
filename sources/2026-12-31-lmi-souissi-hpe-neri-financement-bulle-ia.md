# Bulle de l'IA : le PDG de HPE s'inquiète davantage des financements que de la demande

**Référence** : Mohamed Ali Souissi, Le Monde Informatique, 30 décembre 2026, article d'actualité (d'après un entretien d'Antonio Neri publié par The Register le 29 décembre, complété par des données EY, Forrester et Airbus), https://www.lemondeinformatique.fr/infrastructure-cloud/bulle-de-l-ia-le-pdg-de-hpe-s-inquiete-davantage-des-financements-que-de-la-demande

**Axe** : Investissement tech

**Avertissement** : cette fiche a été rédigée par un modèle d'IA développé par Anthropic, l'une des entreprises citées (accords de calcul avec Microsoft et Nvidia). Les chiffres sont repris de l'article, sans interprétation ajoutée ; Romain doit les relire avant toute réutilisation publique.

## 1. L'idée clé
Le risque de bulle de l'IA ne vient pas de la demande, que le PDG de HPE juge solide jusqu'en 2030, mais du financement : avec des taux élevés et une inflation persistante, les investisseurs pourraient ne plus suivre pour payer les datacenters. Pour les DSI, la santé financière des fournisseurs d'infrastructure IA devient un critère d'architecture, à encadrer par contrat.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Le père Noël de l'IA a-t-il les moyens de payer ses cadeaux ?](2026-12-25-informatiquenews-derouet-financement-datacenters-ia.md) (engagements hors bilan, « quelqu'un devra payer la facture »), la fiche [Oracle « entièrement financé » jusqu'en 2030](2026-12-15-techcrunch-oracle-financement-ia-2030.md) et la fiche [Nvidia et la location de puces IA](2026-12-21-next-nvidia-location-puces-ia.md) (transfert de risque vers les néoclouds).
Largement redite du débat sur le financement ; apports :
- **Un vendeur d'infrastructure qui doute du financement, pas de la demande** : jusqu'ici, la question de la bulle opposait demande réelle et capex. Ici, un fournisseur qui profite de la vague (CA de 46,7 Md$, +36 %) déplace le risque vers les capitaux.
- **Une croissance portée par les prix** : la hausse de HPE vient d'abord de l'augmentation des prix moyens (mémoire, SSD), pas des volumes IA, ce qui relativise les chiffres d'affaires comme indicateur de demande.
- **Un cas concret de néocloud fragile** : Nscale, dont le premier client pèse 52 % du chiffre d'affaires au premier semestre 2026, a suspendu son campus de Virginie-Occidentale faute de financement finalisé.
- **Une consigne contractuelle de Forrester** : préciser délais de livraison, conditions de résiliation et droits de transfert des charges avant tout versement d'avance. La fiche InformatiqueNews restait au niveau des prix et quotas.

## 3. Résumé
L'article part de l'entretien d'Antonio Neri à The Register : le PDG de HPE prévoit une forte demande en infrastructures IA jusqu'en 2030 mais s'interroge sur la capacité des investisseurs à financer les datacenters, avec des taux élevés aux États-Unis et une inflation persistante. HPE a réalisé 46,7 Md$ de chiffre d'affaires (+36 %) sur l'exercice clos fin octobre, dont 34,3 Md$ (+29 %) pour Cloud & AI, avec des commandes en hausse de 63 %, mais la hausse des prix moyens, notamment de la mémoire et des SSD, en est le principal moteur. Première partie : les néoclouds comme CoreWeave reposent sur des contrats « take-or-pay » et quelques gros clients ; chez Nscale, le principal client représentait 52 % du chiffre d'affaires au premier semestre 2026, et le campus de Virginie-Occidentale est suspendu. HPE dit n'avoir financé aucun de ces acteurs, tout en revendiquant un contrat de plus d'un milliard de dollars avec Vultr. Les accords croisés de novembre 2025 (Microsoft et Nvidia jusqu'à 5 et 10 Md$ dans Anthropic, qui s'engage à acheter 30 Md$ de calcul sur Azure) ne disent rien de la demande finale des entreprises. Deuxième partie : en Europe, la Commission a lancé un appel d'offres pour jusqu'à sept gigafactories IA avec jusqu'à 10 Md€ de fonds publics, ce que Neri lit comme un signe de vigueur ; Airbus, plus critique, soupçonne une bulle, la valeur créée dans l'économie réelle restant inférieure aux dépenses. Une étude EY (21 500 salariés) indique que 58 % jugent la vérification du travail des agents plus coûteuse que la tâche elle-même. Dernière partie : Forrester observe un recours accru aux financements externes chez les fournisseurs (score agrégé sur neuf sociétés passé de 82 à 79 sur 100, encore en zone favorable) et recommande aux DSI d'encadrer contractuellement délais, résiliation et transfert des charges avant tout paiement anticipé.

## 4. Citations et noms
**Citations** : l'article ne contient pas de citation directe des dirigeants ; propos rapportés.
- « Le dirigeant s'interroge en revanche sur la capacité des investisseurs à financer les datacenters », Mohamed Ali Souissi (à propos d'Antonio Neri)

**Noms cités** :
- *Antonio Neri* : PDG de HPE, porte la thèse « demande solide, financement incertain ».
- *HPE* : résultats annuels, contrat avec Vultr, refus de financer les néoclouds.
- *The Register* : média source de l'entretien.
- *CoreWeave, Nscale, Vultr* : néoclouds, exemples de dépendance à quelques clients et au financement.
- *Microsoft, Nvidia, Anthropic* : accords croisés de novembre 2025, cités comme mauvais indicateur de demande.
- *Commission européenne* : appel d'offres pour sept gigafactories IA.
- *Airbus* : voix sceptique sur la valeur créée.
- *EY* : étude sur le coût de supervision des agents.
- *Forrester* : indicateur de santé financière des fournisseurs, recommandations contractuelles.

## 5. Mots-clés
infrastructure ia, financement, bulle ia, dépendance fournisseur, contrats

## Lecture CPO
- **Implications** :
  - Ajouter la santé financière des fournisseurs d'infrastructure et de calcul IA aux critères de sélection, surtout pour les néoclouds dépendants de quelques clients.
  - Ne verser aucune avance sans clauses sur délais de livraison, résiliation et transfert des charges de travail.
  - Dans les business cases d'agents, intégrer le coût de vérification humaine (58 % le jugent supérieur à la tâche, selon EY).
- **Fiabilité** : journaliste reprenant un entretien d'un PDG intéressé (HPE vend l'infrastructure et a intérêt à rassurer sur la demande) ; chiffres financiers issus de publications d'entreprise ; étude EY et indicateur Forrester sans méthodologie détaillée dans l'article.
- **Maturité** : Tendance émergente : le doute sur le financement de l'infrastructure IA gagne les fournisseurs eux-mêmes, mais les premiers effets (projets suspendus) restent ponctuels.
- **Réutilisation** : présentation client DSI et achats sur le risque fournisseur, avec les fiches Oracle et InformatiqueNews ; post LinkedIn « La bulle de l'IA ne viendra pas de la demande, mais du crédit ».
