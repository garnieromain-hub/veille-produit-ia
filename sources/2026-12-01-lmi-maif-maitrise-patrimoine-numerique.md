# Patrimoine numérique : la MAIF fait le choix de la maîtrise technologique

**Référence** : Mohamed Ali Souissi, Le Monde Informatique, 30 novembre 2026, entretien (extrait d'une interview grand format destinée au Monde Informatique Mag), https://www.lemondeinformatique.fr/donnees-ia/patrimoine-numerique-la-maif-fait-le-choix-de-la-maitrise-technologique

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
Pour la MAIF, la souveraineté passe d'abord par les compétences internes : développer soi-même ses logiciels, réinternaliser, formaliser des politiques de choix (cloud, SaaS, achats, IA) et préférer l'open source ou des acteurs européens quand ils existent. Selon son CTO, Guillaume Rincé, il y a plus de risque à ne pas mener cette stratégie qu'à la mener, et remplacer une technologie coûte moins cher quand on a investi dans les compétences.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Boiron, sortie de VMware](2026-11-30-itsocial-boiron-sortie-vmware.md) (la dépendance change de fournisseur sans disparaître), la fiche [Numspot, exercice Jour Zéro](2026-11-27-solutions-numeriques-numspot-jour-zero-dependances.md) (des dirigeants qui préfèrent payer plutôt que migrer) et la fiche [The Register, souveraineté IA en Europe](2026-11-30-register-souverainete-ia-europe-gartner.md) (les DSI n'achèteront pas plus cher et moins bon au nom de la souveraineté).
- **La compétence interne comme levier de souveraineté, avant l'hébergement** : là où les autres fiches parlent d'hébergeur ou de qualification, la MAIF place le développement interne et la réinternalisation sur dix ans au centre de sa stratégie.
- **Le risque commercial avant le risque juridique** : le déclencheur cité n'est pas seulement le droit extraterritorial, mais les hausses de prix des éditeurs américains rachetés par des fonds. Le cas Genesys, remplacé par le français Diabolocom, en est un exemple concret.
- **Des arbres de décision formalisés** : politiques de souveraineté, d'achats, de cloud, de SaaS et d'IA, pour arbitrer au cas par cas. C'est un outil de gouvernance du portefeuille, pas une simple posture.
- **Des limites assumées** : bureautique toujours chez Microsoft ou Google, faute d'alternative européenne à l'échelle de 10 000 personnes ; Azure conservé à côté de Scaleway ; dépendance aux plateformes américaines pour atteindre les clients. Le coût de la stratégie n'est pas isolable. Ce constat rejoint celui de The Register, vu depuis un client.

## 3. Résumé
L'entretien part de l'histoire de la MAIF : en tant qu'assureur mutualiste, elle protège les données de ses sociétaires depuis longtemps et publie une charte numérique depuis 2016. Des risques jugés désormais probables (politique commerciale des éditeurs, lois extraterritoriales américaines, géopolitique) l'ont poussée à aller plus loin. Guillaume Rincé décrit le patrimoine jugé stratégique : des logiciels développés en interne par des équipes majoritairement salariées, l'engagement de ne pas stocker durablement les données clients dans des clouds américains, des données hébergées dans ses data centers en France, et Scaleway retenu à côté d'Azure pour garder des marges de manœuvre. Il critique les éditeurs américains rachetés par des fonds qui font grimper leurs prix, et cite le remplacement de Genesys par Diabolocom. Puis viennent les limites : en bureautique, le choix reste entre Microsoft et Google ; pour toucher ses clients, la MAIF dépend d'Instagram, Facebook, Google Search ou ChatGPT. Ses critères de décision sont la présence de compétences internes et des politiques formalisées qui servent d'arbres de décision ; l'open source est préféré quand une alternative existe. Sur l'IA, la MAIF travaille avec Mistral, refuse une posture « AI First » au profit d'usages pertinents, a signé des accords avec les partenaires sociaux et affirme ne pas viser de suppressions de postes. Sur le coût, Rincé admet ne pas pouvoir l'isoler, mais conclut que le risque est plus grand sans cette stratégie et que les compétences, notamment en open source, réduisent le coût des remplacements.

## 4. Citations et noms
**Citations** :
- Guillaume Rincé : « Je pense qu'il y a plus de risques aujourd'hui à ne pas avoir ce type de stratégie qu'à l'avoir. »
- Guillaume Rincé, sur les hausses de prix des éditeurs : « Ce n'est pas acceptable parce qu'on n'est pas une société qui a vocation à financer la finance américaine. »
- Guillaume Rincé : « On a réinternalisé beaucoup de compétences au cours de ces dix dernières années. »

**Noms cités** :
- *Guillaume Rincé* : CTO de la MAIF, interviewé.
- *MAIF* : assureur mutualiste, charte numérique depuis 2016.
- *Genesys* : éditeur américain de centre de contact, abandonné après un changement de politique commerciale.
- *Diabolocom* : éditeur français retenu pour le remplacer.
- *Azure (Microsoft), Scaleway* : clouds utilisés, Scaleway pour garder des marges de manœuvre.
- *Microsoft, Google* : seules options jugées crédibles en bureautique à l'échelle de la MAIF.
- *Mistral* : partenaire IA.
- *Instagram, Facebook, Google Search, ChatGPT* : plateformes dont la MAIF dépend pour atteindre ses clients.

## 5. Mots-clés
souveraineté, dépendance fournisseur, réversibilité, build vs buy, compétences, retour d'expérience

## Lecture CPO
- **Implications** :
  - Traiter la souveraineté comme une politique de portefeuille, avec des arbres de décision écrits (cloud, SaaS, achats, IA) plutôt qu'au cas par cas.
  - Intégrer le risque de hausse de prix (éditeurs rachetés par des fonds) dans l'évaluation de chaque brique achetée, au même titre que le risque juridique.
  - Défendre l'investissement dans les compétences internes comme un moyen de réduire le coût de sortie, et donc la dépendance.
  - Accepter des dépendances résiduelles (bureautique, canaux d'acquisition) et les rendre explicites.
- **Fiabilité** : un praticien (CTO) qui décrit sa propre stratégie, donc favorable à ses choix ; aucun chiffre de coût ou de gain, et le CTO reconnaît ne pas pouvoir isoler le coût. Entretien journalistique sans contradiction.
- **Maturité** : Tendance émergente : plusieurs grands comptes français formalisent leur politique de souveraineté, mais les retours chiffrés manquent.
- **Réutilisation** : présentation client DSI ou comex sur la gouvernance des dépendances (l'exemple Genesys et Diabolocom, les arbres de décision) ; post LinkedIn « la souveraineté commence par les compétences, pas par l'hébergeur » ; à croiser avec Boiron et Numspot pour un article OCTO sur la gestion des dépendances critiques.
