# Après 2 400 PC sous Linux, la CNAF prépare ses prochaines sorties d'Oracle et de VMware

**Référence** : Reynald Fléchaux, IT for Business, 8 décembre 2026, article (retour d'expérience avec le DSI de la CNAF), https://www.itforbusiness.fr/cnaf-linux-sortie-oracle-vmware-110838

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
La CNAF réduit ses dépendances aux éditeurs américains chantier par chantier, faute de pouvoir tout mener de front : d'abord 2 400 postes en libre-service sous Linux, puis le moteur de règles Oracle remplacé par l'open source Catala, ensuite VMware, et Microsoft en dernier. La souveraineté entre désormais dans ses appels d'offres avec un poids explicite de 15 %, quitte à accepter une régression fonctionnelle.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Boiron, sortie de VMware](2026-11-30-itsocial-boiron-sortie-vmware.md) (sortie chiffrée par les fournisseurs), la fiche [Nouamane Cherkaoui, BPCE SI](2026-12-07-itforbusiness-cherkaoui-bpce-traite-rome-numerique.md) (cercles de souveraineté, « l'indépendance a un coût ») et la fiche [Nadir Souabeg, Quai d'Orsay](2026-12-01-itforbusiness-quai-orsay-souabeg-souverainete.md).
- **Une pondération chiffrée de la souveraineté dans les achats** : technique 50 %, financier 35 %, souveraineté 15 % (risque de « kill switch » et lois extraterritoriales), non éliminatoire. Cherkaoui disait qu'il faut accepter que l'indépendance ait un coût ; la CNAF le traduit en barème.
- **Une régression fonctionnelle acceptée et validée en haut** : environ 15 % de fonctionnalités en moins acceptées au nom de la souveraineté, après validation par la direction générale. C'est rare de le voir assumé publiquement.
- **Une feuille de route de sortie séquencée** : Oracle (sortie définitive en 2029), puis VMware (réflexion non conclusive, pas de calendrier), puis Microsoft. Le facteur limitant est la capacité de la DSI, pas le budget.
- **Le « law as code » comme remplacement d'un progiciel** : le moteur de règles Oracle est remplacé par Catala, langage open source qui traduit les textes de loi en code, avec l'Inria et bientôt la MSA. Première bascule (prime de naissance) prévue début mars 2027.
- **Une migration de postes à coût neutre** : le gain n'est pas financier (licence contre prestation), mais d'exploitation, de sécurité et de durée de vie du matériel (de cinq-six ans à sept ans).

## 3. Résumé
L'article part de la migration des quelque 2 400 PC en libre-service des CAF vers l'OS Linux de l'éditeur allemand Igel, utilisés chaque jour par plus de 6 000 personnes. Le déclencheur est la fin de vie de Windows 10 ; le DSI Laurent Tréluyer jugeait le durcissement de Windows coûteux, complexe et sujet aux bugs, et a retenu Igel pour sa sécurisation native et sa console centralisée, malgré peu de références dans l'administration. Les usages, uniquement web, ont facilité la bascule, mais les pilotes d'impression et de numérisation, différents d'une CAF à l'autre, ont causé trois à quatre mois de retard ; les postes sont isolés dans un segment réseau dédié. Financièrement, l'opération est presque neutre : retirer 2 400 PC pèse peu sur la facture Microsoft, et le DSI parle d'un échange entre coût de licence et coût de prestataire, avec en prime une durée de vie du matériel portée à sept ans alors que le prix des PC monte. La suite : les postes des développeurs, puis le reste du parc, pour réduire la dépendance à Microsoft et monter en compétence sur Linux. Mais les chantiers passent un par un : d'abord Oracle, dont le moteur de règles est remplacé par Catala (deux développeurs, l'Inria sur les tests et l'explicabilité, la MSA à venir ; prime de naissance en mars 2027, sortie complète en 2029), puis VMware, sur lequel les architectes ont présenté fin novembre une réflexion non conclusive, et Microsoft plus tard. L'article détaille ensuite la nouvelle pondération des achats (50/35/15) et la régression fonctionnelle acceptée, cite les fournisseurs français retenus (Jalios, Troov, Polaria, OVHcloud, y compris pour l'IA) et termine sur l'héritage : VMware, Oracle, Microsoft et d'autres éditeurs américains font environ 80 % du budget logiciel, et la DSI étudie l'indice de résilience numérique pour mesurer cette dépendance, sans en attendre de bons résultats.

## 4. Citations et noms
**Citations** : rien de notable en citation directe réutilisable ; le propos du DSI est surtout rapporté (échange d'un coût de licence contre un coût de prestataire, régression fonctionnelle de 15 % acceptée).

**Noms cités** :
- *CNAF* : Caisse nationale des allocations familiales, sujet du retour d'expérience.
- *Laurent Tréluyer* : DSI de la CNAF, porteur de la démarche.
- *Igel* : éditeur allemand de l'OS Linux retenu pour les postes en libre-service.
- *Catala* : langage open source qui traduit la loi en code, remplaçant du moteur de règles Oracle.
- *Inria* : partenaire sur les tests et l'explicabilité du code Catala.
- *MSA* : Mutualité sociale agricole, appelée à rejoindre Catala.
- *Oracle, VMware, Microsoft* : éditeurs dont la CNAF prévoit de sortir, dans cet ordre.
- *Jalios, Troov, Polaria, OVHcloud* : fournisseurs français retenus (documentaire, rendez-vous, chatbot, cloud et IA).
- *Indice de résilience numérique (IRN)* : outil que la DSI étudie pour mesurer sa dépendance.

## 5. Mots-clés
souveraineté, dépendance fournisseur, rationalisation applicative, achats IT, retour d'expérience, réversibilité

## Lecture CPO
- **Implications** :
  - Proposer aux DSI une pondération explicite de la souveraineté dans les grilles d'achat (ici 15 %), plutôt qu'un critère flou ou éliminatoire.
  - Faire valider par la direction générale le niveau de régression fonctionnelle accepté : c'est un arbitrage de portefeuille, pas une décision technique.
  - Séquencer les sorties d'éditeurs selon la capacité de l'équipe et le poids budgétaire, en commençant par les briques où une alternative existe (ici Catala pour le moteur de règles).
  - Pour les produits réglementaires, le « law as code » est une piste de remplacement de progiciels propriétaires, à suivre avec la bascule de mars 2027.
- **Fiabilité** : témoignage du DSI, recueilli par un journaliste spécialisé ; chiffres déclaratifs (80 % du budget logiciel, 15 % de régression), pas de montants en euros ni de coût total de la migration.
- **Maturité** : Tendance émergente : les sorties d'éditeurs américains se multiplient dans le public, mais la pondération chiffrée de la souveraineté et le law as code restent des cas isolés.
- **Réutilisation** : présentation client sur la feuille de route de réduction des dépendances (séquencement, barème d'achat) ; table ronde souveraineté avec les fiches Boiron et BPCE SI ; post LinkedIn « 15 % de fonctionnalités en moins, validé par la DG : le vrai prix de la souveraineté ».
