# NVIDIA perd son emprise sur l'IA : ses propres clients organisent la concurrence

**Référence** : Mariano R., LeBigData.fr, 30 décembre 2026, article (à partir d'une enquête de Reuters du 29 décembre 2026), https://www.lebigdata.fr/nvidia-google-amd-concurrence-puces-ia-hyperscalers

**Axe** : Investissement tech

## 1. L'idée clé
NVIDIA vend toujours autant, mais ses plus gros clients préparent une seconde source : Google sort ses TPU de son cloud, Microsoft refuse de dépendre d'un seul fournisseur et AMD revient dans les évaluations. NVIDIA garderait le volume mais perdrait une part de son pouvoir de prix ; pour les acheteurs, le coût de sortie de CUDA devient le critère clé avant de renouveler un contrat cloud.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [NVIDIA envisage de louer ses puces](2026-12-21-next-nvidia-location-puces-ia.md), qui décrit un NVIDIA cherchant à renforcer son contrôle, et la fiche [Amazon et Decart](2026-11-25-siecle-digital-amazon-decart-optimisation-puces.md), sur les puces maison.
- **Les TPU deviennent un produit vendu hors de Google** : selon Reuters, Google viserait en 2027 une production proche de celle de NVIDIA, et Meta louerait la majeure partie des capacités TPU 2027 de Crux AI (coentreprise Google et Blackstone), accord non confirmé.
- **La seconde source comme levier d'achat** : l'article présente la diversification non comme un abandon de NVIDIA, mais comme un moyen de peser sur les prix, les délais et les allocations.
- **Le coût de portage hors de CUDA comme vrai verrou** : des outils, parfois assistés par l'IA, facilitent la conversion de code, mais la migration reste longue ; d'où la recommandation de chiffrer ce coût dès maintenant.
- **Un contrepoint utile** : un tweet de Wall St Engine rappelle l'écart par puce (jusqu'à 2,5 fois ; 50 pétaflops en inférence pour Rubin contre environ 20 pour le TPU 8i Max).

## 3. Résumé
Le chapeau pose la tension : NVIDIA vend ses puces à un rythme soutenu, mais ses plus gros acheteurs préparent leur indépendance, ce qui pèse sur les coûts cloud futurs et le pouvoir de négociation. Premier temps : selon Reuters, Google prévoit pour 2027 une production de TPU proche de celle de NVIDIA, s'appuie sur TSMC et distribue désormais ses TPU hors de son cloud ; Meta aurait accepté de louer l'essentiel des capacités 2027 de Crux AI. Ces projections viennent de sources proches du dossier, et un tweet de Wall St Engine nuance la comparaison de puissance. Deuxième temps : Microsoft combine puces maison et achats diversifiés, et Judson Althoff a dit en novembre refuser de dépendre d'un seul fournisseur ; une seconde source rééquilibre le rapport de force dans les appels d'offres. Troisième temps : CUDA freine la migration, car porter une application coûte du temps et des tests ; AMD revient dans les évaluations, mais doit prouver que ses gains couvrent le coût de migration. Quatrième temps : NVIDIA prévoit 75 % de croissance de revenus sur son prochain exercice (plus de 700 milliards de dollars), la demande dépasse toujours l'offre, mais des distributeurs observent davantage d'annulations de commandes, que l'article attribue surtout à la gouvernance, aux contrôles à l'export vers la Chine et au financement plus serré. Conclusion : le choix d'une puce se juge sur le coût d'exploitation pluriannuel, l'énergie, la disponibilité et la portabilité ; l'article reconnaît qu'aucun volume n'est confirmé et recommande de mesurer le coût d'un portage hors de CUDA avant de renouveler les contrats cloud.

## 4. Citations et noms
**Citations** :
- « That's not the same computing power, fwiw » (« Ce n'est pas la même puissance de calcul, pour info »), Wall St Engine, tweet cité par l'article
- Un « refus de dépendre d'un fournisseur unique », Judson Althoff (Microsoft), à Reuters, novembre 2026

**Noms cités** :
- *NVIDIA, CUDA, Rubin* : fournisseur dominant, son environnement logiciel qui retient les clients, et son GPU de référence.
- *Google, TPU 8i Max* : hyperscaler qui commercialise ses puces hors de son cloud.
- *Crux AI (Google et Blackstone)* : coentreprise dont Meta louerait les capacités TPU 2027.
- *Meta* : client présumé des TPU.
- *Microsoft, Judson Althoff* : hyperscaler qui diversifie ses fournisseurs, et son dirigeant commercial.
- *AMD* : second fournisseur qui revient dans les évaluations.
- *TSMC* : fondeur des TPU.
- *Reuters* : source principale de l'enquête.
- *Wall St Engine* : compte X qui nuance la comparaison de puissance.

## 5. Mots-clés
infrastructure ia, dépendance fournisseur, coût du calcul, concentration du marché, achats IT

## Lecture CPO
- **Implications** :
  - Pour les DSI : avant de renouveler un contrat cloud IA pluriannuel, chiffrer le coût de portage hors de CUDA et l'utiliser comme argument de négociation.
  - Le choix d'une infrastructure IA se juge sur le coût total (exploitation, énergie, disponibilité, portabilité), pas sur un benchmark : un sujet FinOps à part entière.
  - Une concurrence réelle en 2027 pourrait faire baisser le coût du calcul et changer les business cases IA qui en dépendent.
- **Fiabilité** : média grand public spécialisé qui reprend une enquête de Reuters fondée sur des sources anonymes ; l'article signale lui-même l'absence de volumes confirmés et de mesures indépendantes ; l'accord Meta et Crux AI n'est pas confirmé.
- **Maturité** : Tendance émergente : la diversification des fournisseurs de puces est engagée, mais ses effets sur les prix restent à prouver en 2027.
- **Réutilisation** : présentation client DSI sur la négociation des contrats cloud IA et la dépendance à CUDA ; post LinkedIn (« Les clients de NVIDIA organisent sa concurrence ») ; table ronde investissement tech.
