# Jacques Bouldoires (iMSA) : « La dette technique ne se traite pas séparément des autres dépendances »

**Référence** : Dorian Marcellin (directeur de la rédaction), Alliancy, 16 décembre 2026, entretien, https://www.alliancy.fr/jacques-bouldoires-imsa-la-dette-technique-ne-se-traite-pas-separement-des-autres-dependances-62854e05-5dd9-4a49-a542-07193c408b35

**Axe** : Portefeuille numérique

## 1. L'idée clé
Un patrimoine legacy de 200 millions de lignes de code se pilote comme un portefeuille de dépendances : dette technique, éditeurs, compétences et mémoire applicative se traitent ensemble, avec les métiers associés à l'arbitrage. Sans cette reprise en main lancée en 2020, iMSA « se serait asphyxiée » vers 2030. L'IA générative accélère désormais la modernisation, à condition de ne pas créer de nouvelle dette.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [CNAF, Linux, Oracle et VMware](2026-12-09-itforbusiness-cnaf-linux-oracle-vmware.md) (sorties d'éditeurs séquencées dans un autre organisme de sécurité sociale, Catala que la MSA doit rejoindre), la fiche [MAIF, maîtrise du patrimoine numérique](2026-12-01-lmi-maif-maitrise-patrimoine-numerique.md) et la fiche [Galicher, réversibilité](2026-12-14-alliancy-galicher-reversibilite-secteur-public.md) (remplacer une brique critique dans un délai acceptable).
- **Un critère de réversibilité chiffré** : pouvoir changer de fournisseur en 18 à 24 mois. Galicher parlait d'un « délai acceptable », iMSA en donne la valeur.
- **Le prix d'un refus de verrouillage** : un éditeur de datavisualisation voulait imposer une souscription, sous peine de multiplier la maintenance par sept. iMSA a refusé et programmé une sortie sur trois ans, pour plus de 3 M€ de surcoût les premières années. Le coût de l'indépendance est rarement chiffré aussi nettement.
- **Des « nutri-scores » de la dette** et une évaluation à 3, 5 et 10 ans pour rendre la dette lisible par les métiers, désormais associés à la gouvernance des budgets.
- **Une dette qui se recrée** : environ 70 % du stock de 2020 est traité, mais une partie est revenue. La dépendance s'est aussi déplacée : un tiers du parc dépend potentiellement d'un compilateur COBOL américain, d'où le rapprochement avec CobolCloud.
- **L'IA comme outil de rétro-ingénierie, avec des lignes rouges budgétaires** : l'IA générative a reconstitué la connaissance d'un outillage de retraite que plus personne ne maîtrisait, plus vite que CAST et les autres méthodes. Une équipe de dix personnes pourrait passer à deux ou trois sur les migrations, mais le ROI suppose d'économiser 50 à 60 développeurs, et les modèles doivent rester dans les data centers d'iMSA.

## 3. Résumé
L'entretien suit neuf questions. Jacques Bouldoires, DG d'iMSA (l'informatique de la Mutualité sociale agricole) depuis janvier 2020, raconte le moment où la reprise en main d'un legacy de quelque 200 millions de lignes de code et de 160 contrats logiciels s'est imposée : sans action, l'organisation se serait progressivement asphyxiée, avec un risque sérieux vers 2030. La priorisation a d'abord été purement technique, puis les métiers sont entrés dans la gouvernance des budgets. Les dettes sont évaluées à 3, 5 et 10 ans et rendues lisibles par des nutri-scores. Sur les dépendances, le critère est de pouvoir changer de fournisseur en 18 à 24 mois, ce qui a conduit au refus de l'éditeur de datavisualisation (maintenance multipliée par sept, sortie en trois ans, plus de 3 M€ de surcoût). Bilan : environ 70 % de la dette de 2020 a été traitée, une partie s'est recréée, et un tiers du parc dépend d'un compilateur COBOL américain. Les jalons de 2027 sont la migration d'une trentaine d'applications par une usine à migration, la sortie de SAS vers un acteur français, le passage du moteur de workflow à Camunda et celui d'Informix à PostgreSQL. Pour l'érosion des compétences, l'IA générative a permis de reconstituer la connaissance d'une brique de retraite et de migrer des applications vers Python et R, langages des data scientists recrutés. Les lignes rouges sont de ne pas créer de dette par perte de maîtrise, de tenir le coût de run (Claude et Mistral déployés pour 500 collaborateurs) et d'héberger les modèles en interne. iMSA mutualise des moteurs de règles avec la CNAM et la CNAV, et un cloud de sécurité sociale avec l'Urssaf et la CNAM. L'entretien se conclut sur une philosophie « à livre ouvert », d'esprit open source.

## 4. Citations et noms
**Citations** :
- « La dette technique ne se traite pas séparément des autres dépendances » (Jacques Bouldoires)
- « L'IA accélère des travaux qui, faits manuellement, auraient duré des années. » (Jacques Bouldoires)
- « Nous nous sommes aussi outillés, avec des "nutri-scores" de la dette, pour rendre le pilotage plus pédagogique. » (Jacques Bouldoires)

**Noms cités** :
- *Jacques Bouldoires* : DG d'iMSA depuis janvier 2020, porteur de la reprise en main du legacy.
- *iMSA* : DSI de la Mutualité sociale agricole (500 collaborateurs), sujet de l'entretien.
- *CobolCloud* : acteur avec lequel iMSA se rapproche pour réduire sa dépendance au compilateur COBOL américain.
- *CAST* : outil d'analyse de code, moins rapide que l'IA générative pour reconstituer la connaissance perdue.
- *Claude, Mistral* : modèles d'IA générative déployés, dont le coût de run est une ligne rouge.
- *SAS, Camunda, Informix, PostgreSQL* : briques concernées par les jalons de 2027 (sortie de SAS, migration vers Camunda, passage d'Informix à PostgreSQL).
- *Python, R* : langages cibles de migrations menées avec l'IA.
- *CNAM, CNAV, Urssaf* : partenaires de mutualisation (moteurs de règles, cloud de sécurité sociale).

## 5. Mots-clés
dette technique, dépendance fournisseur, réversibilité, rationalisation applicative, retour d'expérience, souveraineté

## Lecture CPO
- **Implications** :
  - Inscrire dans la revue de portefeuille un délai cible de remplacement par fournisseur (ici 18 à 24 mois) et un indicateur de dette lisible par les métiers, comme les nutri-scores.
  - Traiter la dette comme un stock qui se recrée : la suivre dans la durée, pas comme un programme ponctuel.
  - Utiliser l'IA générative d'abord pour reconstituer la mémoire applicative perdue, avant de lui confier des migrations, et poser un seuil de ROI (ici l'équivalent de 50 à 60 développeurs).
  - Chiffrer et faire valider en amont le coût d'un refus de verrouillage, comme les 3 M€ d'iMSA.
- **Fiabilité** : un DG qui parle de sa propre trajectoire, dans un média qui organise un atelier sur le sujet (18 janvier 2027). Les chiffres sont déclaratifs et sans méthode publique, mais précis (lignes de code, contrats, surcoût, part de la dette traitée).
- **Maturité** : Tendance émergente. La modernisation du legacy pilotée comme une réduction de dépendances se diffuse dans la sphère sociale (CNAF, iMSA), et l'IA appliquée à la rétro-ingénierie du code passe tout juste à l'industrialisation.
- **Réutilisation** : présentation client DSI sur la dette pilotée comme un portefeuille (nutri-scores, horizon 3-5-10 ans, délai de remplacement) ; table ronde souveraineté et legacy avec les fiches CNAF et Galicher ; post LinkedIn « 3 M€ pour ne pas payer sept fois plus : le prix d'un refus de verrouillage ».
