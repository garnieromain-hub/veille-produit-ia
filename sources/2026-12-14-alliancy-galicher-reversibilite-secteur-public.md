# Secteur public : ce que chaque DSI peut faire dès maintenant pour assurer la réversibilité

**Référence** : Jacky Galicher (ancien DSI des académies de Versailles et de Normandie), Alliancy, 11 décembre 2026, chronique, https://www.alliancy.fr/secteur-public-ce-que-chaque-dsi-peut-faire-des-maintenant-pour-assurer-la-reversibilite-8c6cc4b0-4156-4087-a35e-7eea5fbee053

**Axe** : Portefeuille numérique

## 1. L'idée clé
La dépendance aux grands fournisseurs naît de décisions une à une cohérentes, donc la souveraineté se construit dans chaque arbitrage du DSI (achat, renouvellement, architecture), pas seulement à Paris ou à Bruxelles. Une clause de réversibilité ne vaut que si on a prouvé, par un exercice de sortie réel, qu'on sait l'exercer.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Les associations de DSI face au règlement CADA](2026-12-07-silicon-cada-associations-dsi.md) (portabilité de la logique métier, faible effet du Data Act), la fiche [CNAF, Linux, Oracle et VMware](2026-12-09-itforbusiness-cnaf-linux-oracle-vmware.md) (sorties réelles d'un grand organisme public) et la fiche [Cesin, dépendances cyber](2026-11-26-itsocial-cesin-dependances-cyber.md) (méthode de substitution progressive).
- **Un test de sortie comme preuve** : exporter une brique (messagerie, stockage documentaire), la réimporter ailleurs, vérifier droits d'accès et usage métier essentiel, mesurer délai, coût et pertes. Les autres fiches parlaient de clauses et d'inventaires ; celle-ci propose un exercice concret et mesurable.
- **Un critère d'architecture reformulé** : non pas le nombre de fournisseurs, mais la capacité à remplacer une brique critique dans un délai acceptable.
- **Un plan d'action à 30 jours** : inventorier les dix contrats les plus critiques avec date de renouvellement et coût de sortie estimé ; pour chaque dépendance critique, un arbitre, un budget et un délai de sortie acceptable.
- **Le contexte réglementaire mis à jour** : position préliminaire de la Commission (25 juin 2026) pour désigner AWS et Azure contrôleurs d'accès au titre du DMA, Data Act applicable depuis septembre 2025, rapport du CIANum (mai 2026).
- Pour le reste (clause type, communs numériques), redite des fiches souveraineté de novembre.

## 3. Résumé
L'auteur prolonge une chronique précédente sur la promesse de réversibilité confrontée aux faits. Le contexte se durcit : le 25 juin 2026, la Commission européenne a indiqué qu'AWS et Microsoft Azure devraient être désignés contrôleurs d'accès au titre du DMA, avec des obligations d'interopérabilité et de portabilité ; le Data Act encadre déjà le changement de fournisseur cloud depuis septembre 2025. Les acheteurs publics pouvaient déjà l'exiger par contrat, encore fallait-il l'obtenir et savoir l'exercer. Comme la dépendance résulte de décisions individuellement cohérentes, la correction doit être systémique. À l'échelle nationale, le rapport du CIANum (mai 2026) propose une Fabrique des communs numériques, un label public, un fonds et le principe « public money, public code and public governance » ; le déploiement de Nextcloud auprès de 330 000 agents (Le Monde Informatique, février 2026) montre que c'est possible, mais reste limité. L'auteur détaille ensuite trois leviers pour chaque DSI. Contractuel : demander « à quelles conditions pourrons-nous en changer ? » avant de choisir un outil, négocier formats, portabilité et résiliation (un export disponible n'est pas forcément réutilisable), écrire une clause type et la porter au prochain marché ou auprès de la centrale d'achat. Gouvernance : cartographier les dépendances (critiques, sensibles, négociables), nommer pour chaque dépendance critique un arbitre, un budget et un délai de sortie, inventorier en 30 jours les dix contrats les plus critiques. Architecture : repérer les couches sans alternative documentée et tester la sortie d'une brique. Il plaide enfin pour les communs numériques comme alternatives crédibles, à condition d'avoir mainteneurs, financement et gouvernance, et conclut que la souveraineté se construit dans chaque arbitrage.

## 4. Citations et noms
**Citations** :
- « Une clause de réversibilité est une promesse ; un exercice de sortie réussi en est la preuve. » (Jacky Galicher)
- « Avant de demander "quel outil ?", demandez "à quelles conditions pourrons-nous en changer ?". » (Jacky Galicher)

**Noms cités** :
- *Jacky Galicher* : auteur, ancien DSI des académies de Versailles (2005-2020) et de Normandie (2020-2024).
- *Commission européenne, Digital Markets Act* : position préliminaire du 25 juin 2026 visant AWS et Microsoft Azure comme contrôleurs d'accès.
- *Data Act* : règlement applicable depuis septembre 2025 qui encadre le changement de fournisseur cloud.
- *CIANum (Conseil de l'intelligence artificielle et du numérique)* : rapport de mai 2026 (Fabrique des communs numériques, label, fonds).
- *Nextcloud* : solution libre déployée auprès de 330 000 agents publics, selon Le Monde Informatique.
- *Communs numériques* : alternatives à gouvernance partagée que le DSI peut choisir et financer.

## 5. Mots-clés
réversibilité, souveraineté, dépendance fournisseur, achats IT, réglementation, rationalisation applicative

## Lecture CPO
- **Implications** :
  - Ajouter à la revue de portefeuille un critère « remplaçable en combien de temps ? » pour chaque brique critique, avec un coût de sortie estimé.
  - Budgéter et planifier un exercice de sortie réel sur une brique par an, comme on planifie un test de reprise d'activité.
  - Nommer un arbitre et un budget pour chaque dépendance critique : la réversibilité devient un objet piloté, pas une clause oubliée.
- **Fiabilité** : ancien DSI public, praticien sans intérêt commercial apparent, engagé en faveur des communs ; faits réglementaires datés et sourcés ; pas de données propres.
- **Maturité** : Tendance émergente : la réversibilité entre dans les achats publics, mais l'exercice de sortie réel reste rare.
- **Réutilisation** : présentation client DSI (secteur public surtout) avec le plan à 30 jours et le test de sortie ; post LinkedIn « une clause est une promesse, un exercice de sortie est une preuve » ; table ronde souveraineté avec CNAF et CADA.
