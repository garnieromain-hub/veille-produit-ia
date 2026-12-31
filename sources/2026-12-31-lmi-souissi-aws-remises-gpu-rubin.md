# AWS prive les entreprises de remises sur les réservations de GPU Rubin

**Référence** : Mohamed Ali Souissi, Le Monde Informatique, 30 décembre 2026, article (reprise d'une chronique de Corey Quinn publiée par The Register), https://www.lemondeinformatique.fr/infrastructure-cloud/aws-prive-les-entreprises-de-remises-sur-les-reservations-de-gpu-rubin

**Axe** : Investissement tech

## 1. L'idée clé
AWS exclut de ses remises négociées les nouvelles réservations de GPU (EC2 Capacity Blocks et SageMaker Flexible Training Plans lancés depuis le 1er décembre 2026), donc les GPU Nvidia Rubin. Une entreprise qui comptait sur son accord pluriannuel paiera ces capacités au prix public ; les prochaines négociations doivent préciser l'éligibilité des futures générations de puces.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Acheter des GPU ou louer de l'intelligence ?](2026-12-28-informatiquenews-derouet-acheter-gpu-louer-intelligence.md) (réserver ou acheter pour le récurrent, raisonner en coût de service), la fiche [IT leaders have a new AI cost problem: What a token buys](2026-12-21-cio-schuman-ce-qu-achete-un-token.md) (le coût dépend de clauses fixées par l'éditeur) et le discours dominant selon lequel les remises d'engagement pluriannuel protègent la facture cloud.
- **La remise négociée ne couvre plus le calcul IA le plus récent** : la fiche Derouet recommandait de réserver pour les usages récurrents ; ici, la réservation des GPU Rubin est justement exclue des remises, sans date de fin.
- **Un ordre de grandeur des prix publics Rubin** : près de 350 000 dollars par semaine pour 72 GPU, 2 082,96 dollars de l'heure pour un UltraServer P7-VeraRubin (Virginie du Nord), 206,67 dollars de l'heure pour une P7-Rubin à 8 GPU contre 129,168 pour une P6-B300 (Oregon), soit environ 60 % de plus, et 88 % avec une remise hypothétique de 15 % sur la B300.
- **Une clause contractuelle à surveiller** : l'accord AWS-VTEX déposé à la SEC limite l'ajout d'un service à la liste d'exclusion à 30 jours après sa disponibilité générale ; reste à savoir si une nouvelle génération de GPU est un « nouveau service ».
- **Des réservations sans souplesse** : les Flexible Training Plans ne sont ni annulables ni modifiables après l'achat.

## 3. Résumé
L'article part de la mise à jour, le 28 décembre 2026, du document « Ineligible Services » d'AWS, repérée par Corey Quinn : les EC2 Capacity Blocks et les SageMaker Flexible Training Plans disponibles depuis le 1er décembre 2026 sortent des remises prévues par les accords tarifaires privés fondés sur des engagements de dépense pluriannuels ; les offres antérieures ne sont pas visées. Il détaille ensuite les prix des Capacity Blocks Rubin : près de 350 000 dollars par semaine pour 72 GPU, et un surcoût estimé par Quinn à environ 52 500 dollars par semaine et par UltraServer en l'absence d'une remise de 15 %, chiffre qu'il présente comme illustratif. La comparaison avec la génération B300 donne environ 60 % de hausse horaire, 88 % si l'on suppose une remise sur la B300 ; l'article prévient que ce n'est pas le coût d'une même charge, car les gains de performance et le taux d'utilisation changent le calcul, et qu'il faut raisonner par cycle d'entraînement ou par million de tokens ; les tarifs publiés concernent des régions américaines. Les Flexible Training Plans, qui réservent des ressources d'entraînement, des clusters HyperPod et certaines inférences, sont non annulables. Vient la question contractuelle : selon Quinn, les dépenses exclues comptent généralement toujours dans l'engagement de dépense ; l'accord VTEX publié par la SEC encadre l'ajout d'exclusions dans les 30 jours suivant la disponibilité générale, mais les Capacity Blocks existent depuis octobre 2023. Conclusion : les exclusions n'ont pas de date de fin, et Quinn conseille de négocier dès maintenant l'éligibilité des futures puces, des produits de remplacement et des nouveaux mécanismes de réservation.

## 4. Citations et noms
**Citations** :
- « La date du 1er décembre 2026 ne s'accompagne pas d'une date de fin », Le Monde Informatique
- Les dépenses exclues « continuent généralement d'être prises en compte dans le montant que l'entreprise s'est engagée à dépenser. », Le Monde Informatique, d'après Corey Quinn

**Noms cités** :
- *AWS* : fournisseur qui modifie ses exclusions de remises.
- *Nvidia (Rubin, Vera Rubin, B300)* : générations de GPU comparées.
- *EC2 Capacity Blocks, SageMaker Flexible Training Plans, HyperPod* : mécanismes de réservation de GPU concernés.
- *Corey Quinn* : spécialiste de l'économie du cloud, source de l'analyse et des recommandations.
- *The Register* : média qui a publié la chronique de Quinn.
- *VTEX* : client d'AWS dont l'accord déposé à la SEC éclaire les règles contractuelles.
- *SEC* : régulateur américain, dépositaire de l'accord VTEX.

## 5. Mots-clés
coûts de l'ia, infrastructure ia, achats it, dépendance fournisseur, finops

## Lecture CPO
- **Implications** :
  - Pour une DSI sous engagement de dépense AWS : recalculer le budget IA 2027 au prix public pour toute capacité Rubin réservée, et vérifier que ces dépenses comptent bien dans l'engagement.
  - Au prochain renouvellement : faire écrire l'éligibilité aux remises des futures générations de puces et des nouveaux mécanismes de réservation.
  - Pour un CPO qui entraîne ou sert des modèles : comparer les générations en coût par cycle d'entraînement ou par million de tokens, pas en prix horaire.
- **Fiabilité** : article de presse spécialisée qui reprend l'analyse d'un consultant indépendant (Corey Quinn) ; prix publics vérifiables, simulations explicitement illustratives, réserves méthodologiques bien posées. Pas de réaction d'AWS rapportée.
- **Maturité** : Signal faible : une modification contractuelle d'un seul fournisseur, mais qui touche une ligne budgétaire en forte croissance.
- **Réutilisation** : présentation client DSI sur la négociation des contrats cloud et le budget IA 2027 ; post LinkedIn « votre remise cloud ne couvre pas vos GPU ».
