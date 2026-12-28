# Acheter des GPU ou louer de l'intelligence ?

**Référence** : Thierry Derouet, InformatiqueNews, 26 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 18 sur 63), https://www.informatiquenews.fr/acheter-gpu-ou-louer-de-intelligence-307843

**Axe** : Investissement tech

## 1. L'idée clé
Avec un prix de l'IA qui baisse sans cesse, la question n'est pas d'avoir le GPU le moins cher mais d'amortir ses capacités : en 2027, les DSI devraient expérimenter à la demande, posséder ou réserver pour les usages récurrents, et garder le cloud pour les pointes, en comparant des services de qualité équivalente plutôt que des prix de matériel.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [NVIDIA envisage de louer ses puces IA](2026-12-21-next-nvidia-location-puces-ia.md) (la location vue côté fabricant), la fiche [Ce qu'achète un token](2026-12-21-cio-schuman-ce-qu-achete-un-token.md) (raisonner en coût du service, pas en prix unitaire), la fiche [OVHcloud et sa pile IA](2026-11-23-silicon-ovhcloud-stack-ia.md) (Olala mini, Blade) et la fiche [Bohic, questions pratiques de l'IA en 2026](2026-12-21-silicon-bohic-questions-pratiques-ia-2026.md) (FOCUS adapté aux tokens).
Récapitulatif d'annonces déjà couvertes en partie ; apports :
- **L'amortissement par cycle de vie, « Chaque GPU a quatre vies »** : Outscale réaffecte ses GPU des modèles récents à la simulation, puis à des clients moins exigeants, puis à la R&D de Dassault Systèmes. La question de la durée de vie économique d'un GPU est absente des autres fiches.
- **Un cas d'investissement en propre** : Septeo, face à sa facture cloud, a acheté ses GPU avec Dell et annonce un taux d'utilisation proche de 100 % depuis mi-septembre, sans publier ni montant ni économies.
- **FOCUS 1.5 ratifiée le 3 décembre** : la spécification permet de ventiler la dépense par modèle, catégorie de tokens et identité à l'origine des requêtes ; l'auteur rappelle d'y ajouter maintenance, énergie, personnel et capacités inutilisées pour une infrastructure propre.
- **Une grille en trois temps pour 2027** : à la demande pour expérimenter, réservé ou acheté pour le récurrent, cloud pour les pointes et l'accès à d'autres modèles.

## 3. Résumé
L'article s'ouvre sur trois stratégies : Septeo investit dans ses propres GPU, Shadow veut rentabiliser ceux de ses joueurs, Outscale leur donne plusieurs vies ; le problème commun est d'amortir un matériel alors que le prix de l'IA bouge sans cesse. Rappel de contexte : en janvier, Nvidia présente Rubin et promet de diviser jusqu'à par dix le coût de production des tokens par rapport à Blackwell ; en février, SanDisk rappelle que la performance dépend aussi du stockage. Première voie, rentabiliser les heures creuses : Shadow, avec Blade, exploite les ressources laissées libres par les joueurs pour des traitements différables à tarif variable, et OVHcloud présente en novembre Olala mini, qui tourne sur CPU ou sur un GPU de 8 Go. Deuxième voie, posséder : Septeo, avec Dell, annonce le 17 novembre un taux d'utilisation proche de 100 %, sans chiffres financiers. Troisième voie, prolonger la vie : Outscale décrit le parcours d'un GPU en quatre usages successifs. L'auteur passe ensuite du coût du GPU au coût du service avec FOCUS 1.5, et liste les coûts cachés de l'infrastructure propre. Conclusion : un arbitrage en trois temps pour 2027, à qualité de service équivalente, car le GPU le moins cher ne produit pas forcément l'intelligence la moins coûteuse.

## 4. Citations et noms
**Citations** :
- « Chaque GPU a quatre vies. » (Philippe Miltin, directeur général d'Outscale)
- Le GPU le moins cher ne produit pas forcément l'intelligence la moins coûteuse (Thierry Derouet, conclusion paraphrasée)

**Noms cités** :
- *Septeo, Enguerrand Messin (CIO), Dell* : cas d'achat de GPU en propre, utilisation proche de 100 %.
- *Shadow, Blade* : valorisation des GPU des joueurs aux heures creuses.
- *Outscale, Philippe Miltin, Dassault Systèmes* : cycle de vie des GPU en quatre usages.
- *OVHcloud, Olala mini* : modèle exécutable sur CPU ou petit GPU.
- *Nvidia, Rubin, Blackwell* : promesse de coût par token divisé jusqu'à dix.
- *SanDisk, Christophe Vaissade* : rôle du stockage dans la performance de l'IA.
- *FinOps Foundation, FOCUS 1.5* : spécification de facturation ventilée par modèle, tokens et identité.
- *Loïc Duval* : journaliste du média ayant couvert l'annonce Rubin.

## 5. Mots-clés
infrastructure ia, build vs buy, FinOps, coûts des tokens, dépenses it

## Lecture CPO
- **Implications** :
  - Pour un produit IA, raisonner en coût du service rendu (par tâche, par modèle, par utilisateur) et non en prix du GPU ou du token ; FOCUS 1.5 donne une nomenclature pour le faire.
  - Classer les usages IA du portefeuille par profil (exploratoire, récurrent, pointe, différable) avant de choisir entre achat, réservation et cloud.
  - Inclure énergie, maintenance, personnel et capacité inutilisée dans tout business case d'infrastructure IA en propre.
- **Fiabilité** : témoignages presque tous de vendeurs ou d'opérateurs intéressés (Outscale, Shadow, OVHcloud, Nvidia, SanDisk) ; le seul utilisateur (Septeo) ne publie ni montant ni économies. Aucun chiffre de coût comparé ; la grille finale est l'avis de l'auteur.
- **Maturité** : Tendance émergente : l'arbitrage achat / location de capacité IA est débattu, mais peu de retours chiffrés d'entreprises existent.
- **Réutilisation** : présentation client DSI sur l'arbitrage achat / location en trois temps ; post LinkedIn sur « chaque GPU a quatre vies » et la durée d'amortissement ; matière FinOps IA avec la fiche « Ce qu'achète un token ».
