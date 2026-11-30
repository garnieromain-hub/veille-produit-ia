# Sortie de VMware, Boiron chiffre à 19 % la baisse de ses coûts d'exploitation en confiant son cloud privé à Inetum

**Référence** : Mourad Krim, IT Social, 27 novembre 2026, article d'actualité (d'après le témoignage client publié par Nutanix et Inetum le 26 novembre), https://itsocial.fr/cloud-infrastructure-it/cloud-infrastructure-it-actualites/sortie-de-vmware-boiron-chiffre-a-19-la-baisse-de-ses-couts-dexploitation-en-confiant-son-cloud-prive-a-inetum/

**Axe** : Portefeuille numérique (Investissement tech)

**Avertissement** : le chiffre de 19 % vient d'un témoignage publié par les fournisseurs eux-mêmes (Nutanix et Inetum), sans base de calcul ; l'auteur le souligne.

## 1. L'idée clé
Boiron sort de VMware en migrant près de 1 000 machines virtuelles vers un cloud privé Nutanix hébergé chez OVHcloud et exploité par Inetum, et annonce 19 % de baisse de ses coûts d'exploitation annuels. Le gain vient surtout de la sortie des licences Broadcom et de la mutualisation chez l'intégrateur, mais la dépendance change de fournisseur sans disparaître : le label « Sovereign Cloud » reste une attestation d'un éditeur américain.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Numspot, exercice Jour Zéro](2026-11-27-solutions-numeriques-numspot-jour-zero-dependances.md) (23 % des dirigeants paieraient une hausse imposée plutôt que migrer), la fiche [Reuters via Le Monde Informatique sur le cloud souverain européen](2026-11-24-lmi-reuters-cloud-souverain-europe.md) et la fiche [JDN, comparatif des inférenceurs souverains](2026-11-20-jdn-comparatif-inferenceurs-souverains.md) (seul Cloud Temple qualifié SecNumCloud).
- **Un rare retour chiffré de sortie de VMware** : 19 % de coûts d'exploitation en moins sur environ 1 000 VM, quand les témoignages clients chiffrés restent rares depuis le rachat par Broadcom (le Cispe évoque des hausses cumulées de plus de 1 000 %, contestées). Numspot décrivait des dirigeants qui n'osent pas migrer ; voici un cas qui l'a fait.
- **La sortie prend la forme d'un service, pas d'une pile rachetée** : Inetum migre, héberge sur OVHcloud (deux datacenters, Roubaix et Gravelines) et exploite. L'arbitrage n'est plus « quel hyperviseur » mais « quel opérateur ».
- **Une lecture critique du chiffre** : base de calcul inconnue, coût de migration et durée de double run non précisés ; remise Nutanix pour un engagement d'au moins 36 mois, puis tarif standard au renouvellement.
- **Souveraineté en trompe-l'œil** : label « Sovereign Cloud » délivré par Nutanix, éditeur américain soumis au droit américain, sans qualification SecNumCloud revendiquée. Cela prolonge la fiche JDN : la souveraineté se mesure à la qualification, pas au label commercial.

## 3. Résumé
L'article présente le cas : Boiron quitte VMware pour un cloud privé Nutanix, hébergé chez OVHcloud et exploité par Inetum, avec 19 % de baisse annoncée de ses coûts d'exploitation annuels ; d'emblée, l'auteur note que la sortie prend la forme d'un service confié à un intégrateur et que le label souverain est une attestation d'un éditeur américain. Il replace le cas dans son contexte : depuis le rachat de VMware par Broadcom, les DSI manquent de repères chiffrés, le Cispe a porté plainte devant la Commission européenne le 19 mars (hausses cumulées de plus de 1 000 %, contestées par Broadcom), et les concurrents financent une partie des migrations contre des engagements pluriannuels. Il détaille le témoignage publié le 26 novembre (près de 1 000 VM, baisse de 19 %, meilleure montée en charge), puis ses limites : base de calcul, coût de migration et double run non précisés. Viennent l'architecture (hyperviseur AHV, haute disponibilité sur Roubaix et Gravelines, migration pilotée et administration assurée par Inetum) et le modèle de l'intégrateur (plus de quinze grands clients, plus de cinquante experts certifiés Nutanix, offre Nutanix sur OVHcloud lancée en octobre 2025 avec le LFB, cas présenté à l'OVHcloud AI Summit du 19 novembre). Il revient sur le label « Sovereign Cloud » obtenu le 30 octobre, sans SecNumCloud. Conclusion : le gain vient de la sortie des conditions Broadcom et de la mutualisation, la dépendance se déplace, et la DSI doit exiger le coût complet sur la durée d'engagement, le prix après la première échéance et les conditions de réversibilité vers un autre hyperviseur.

## 4. Citations et noms
**Citations** :
- Mourad Krim : « Le label « Sovereign Cloud » qui l'accompagne reste une attestation de l'éditeur, américain. »
- François Fleutiaux (Inetum) : l'objectif est de « leur permettre de décider, d'opérer et de faire évoluer leurs plateformes sans dépendance subie ».

**Noms cités** :
- *Laboratoires Boiron* : client, environ 1 000 VM migrées, 19 % de baisse annoncée.
- *Nutanix* : éditeur américain d'infrastructure hyperconvergée (hyperviseur AHV), délivre le label « Sovereign Cloud » ; Myriam Salzenstein, directrice France, citée.
- *Inetum* : ESN qui migre, héberge et exploite ; François Fleutiaux, directeur général d'Inetum Euromed, cité.
- *OVHcloud* : hébergeur de l'infrastructure, à Roubaix et Gravelines.
- *Broadcom* : propriétaire de VMware, dont les conditions de licence motivent la sortie.
- *Cispe* : association des fournisseurs européens de cloud, plainte du 19 mars.
- *LFB* : premier client de l'offre Nutanix sur OVHcloud.
- *Anssi, SecNumCloud* : qualification non revendiquée par l'offre.

## 5. Mots-clés
dépendance fournisseur, souveraineté, coût total de possession, rationalisation applicative, retour d'expérience

## Lecture CPO
- **Implications** :
  - Dans l'arbitrage d'une sortie de VMware, comparer le coût complet sur toute la durée d'engagement, migration et double run compris, et le prix au renouvellement, pas la remise de première année.
  - Inscrire la réversibilité (vers un autre hyperviseur, un autre opérateur) dans le contrat, sinon la dépendance se déplace simplement de Broadcom à Nutanix et à l'intégrateur.
  - Ne pas confondre label commercial et qualification : pour les données qui l'exigent, seule SecNumCloud compte.
- **Fiabilité** : journaliste IT qui relaie un témoignage publié par les fournisseurs (Nutanix, Inetum), donc promotionnel, mais avec une lecture critique explicite. Le chiffre de 19 % est déclaratif, sans méthodologie.
- **Maturité** : Tendance émergente : les sorties de VMware se multiplient depuis le rachat par Broadcom, mais les retours chiffrés restent rares et non vérifiables.
- **Réutilisation** : présentation client DSI sur la rationalisation de l'infrastructure (les trois questions à poser avant de signer) ; post LinkedIn « sortir de VMware, ce n'est pas sortir de la dépendance » ; à croiser avec la fiche Numspot pour un article OCTO sur la gestion des dépendances critiques dans le portefeuille.
