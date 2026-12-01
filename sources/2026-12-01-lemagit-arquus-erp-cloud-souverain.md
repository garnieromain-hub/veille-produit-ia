# Comment Arquus prépare le déploiement de son ERP sur un cloud souverain

**Référence** : Gaétan Raoul, LeMagIT, 30 novembre 2026, article (retour d'expérience présenté à la convention USF, Strasbourg, 14 octobre 2026), https://www.lemagit.fr/actualites/366655582/Comment-Arquus-prepare-le-deploiement-de-son-ERP-sur-un-cloud-souverain

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
Arquus, industriel de la défense, remplace son ERP Dynamics AX 2012 par S/4HANA hébergé sur le cloud SecNumCloud d'OVHcloud, avec Sopra Steria comme intégrateur. Le choix de SAP repose sur la couverture fonctionnelle, le coût sur cinq ans et l'exclusion de Dynamics 365, qui n'était disponible que dans le cloud Microsoft. Grâce à une démarche greenfield « fit-to-standard », l'entreprise passe de 30 % de développements spécifiques à 6 %, au prix de quatre mois de retard dus aux exigences SecNumCloud.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Boiron, sortie de VMware](2026-11-30-itsocial-boiron-sortie-vmware.md) (sortie confiée à un opérateur, sans SecNumCloud), la fiche [CADA Act, le double discours des acteurs américains](2026-11-30-lemagit-cada-act-double-discours-americains.md) (même auteur) et la fiche [JDN, comparatif des inférenceurs souverains](2026-11-20-jdn-comparatif-inferenceurs-souverains.md).
- **La souveraineté comme critère éliminatoire dans un choix d'ERP** : Dynamics 365 sort de la short list parce qu'il n'est déployable que dans le cloud Microsoft. C'est un cas concret où l'hébergement décide du progiciel, et non l'inverse.
- **Le coût réel de SecNumCloud, enfin chiffré en délai** : quatre mois de retard, une salle blanche pour les développements réalisés en Inde, aucune donnée réelle hors environnement qualifié. Ce sont des contraintes rarement décrites dans les annonces d'offres souveraines.
- **Un objectif de standardisation mesuré** : de 30 % de spécifiques à 6 % (94 % de standard pour une cible de 95 %). C'est un indicateur réutilisable pour une rationalisation applicative.
- **Un choix fait avant les offres de confiance** : en 2023-2024, seul OVHcloud répondait aux critères, Bleu et S3NS étaient encore en formation. Le marché était plus étroit que ne le laisse penser le débat actuel.

## 3. Résumé
L'article présente d'abord Arquus : environ 30 000 blindés et camions militaires en service dans plus de 60 pays, 1 200 salariés, ex-Renault Trucks Défense passée par Volvo, rachetée en 2024 par le belge John Cockerill. Le projet NEO, lancé en 2023, doit remplacer Dynamics AX 2012, qui n'est plus supporté depuis 2022, et réduire les spécifiques de 30 % à 5 % au plus. Trois progiciels sont étudiés (Dynamics 365, Infor, S/4HANA). SAP l'emporte pour sa couverture fonctionnelle, un coût jugé plus bas sur cinq ans, et parce que Dynamics 365 imposait le cloud Microsoft, soumis au droit extraterritorial américain. Le périmètre couvre la finance, les achats, les ventes, la fabrication, la logistique, la qualité et les entrepôts, mais pas les RH. Arquus préfère un cloud SecNumCloud à l'on-premise, pour la rapidité et l'évolutivité, alors que ses données relèvent de la « diffusion restreinte » ; seul OVHcloud était qualifié à l'époque, et la réversibilité est contractuelle. Sopra Steria intègre la solution : les développements sont faits en Inde puis validés en France, dans une salle blanche, et aucune donnée réelle ne sort des environnements qualifiés. La méthode SAP Activate et l'analyse fit-to-standard, avec Signavio mais sans process mining (jugé trop coûteux et trop long), aboutissent à 94 % de standard, malgré cinq sites aux processus différents. Restent les interfaces avec le PLM Teamcenter et le MES, et la reprise de données depuis AX 2012, un ECC et des fichiers Excel. Le go live est prévu début janvier 2027, avec quatre mois de retard liés à SecNumCloud, puis viendront l'hypercare et l'infogérance. Le conseil final porte sur le budget de conduite du changement.

## 4. Citations et noms
**Citations** :
- Christophe Audibert : « Sur un horizon de cinq ans, SAP est bien moins cher que ce que nous aurait coûté Dynamics 365. »
- Christophe Audibert : « Nous ne sommes pas pieds et poings liés à OVH : la réversibilité est déjà prévue contractuellement. »
- Christophe Audibert : « Ne lésinez pas sur les budgets "change". Dans le cas contraire, vous risquez de faire échouer votre démarrage. »

**Noms cités** :
- *Christophe Audibert* : directeur de projets IT d'Arquus, auteur du retour d'expérience.
- *Arquus* : constructeur français de véhicules militaires, filiale de John Cockerill.
- *SAP S/4HANA, SAP Activate, SAP Signavio* : ERP retenu, méthode de déploiement et outil de modélisation des processus.
- *Microsoft Dynamics AX 2012 / Dynamics 365* : ERP sortant et concurrent écarté.
- *Infor* : troisième option étudiée.
- *OVHcloud* : hébergeur SecNumCloud retenu.
- *Sopra Steria* : intégrateur, partenaire d'OVHcloud pour S/4HANA sur SecNumCloud depuis 2022.
- *Bleu, S3NS* : offres de « cloud de confiance » pas encore disponibles au moment du choix.
- *ANSSI, SecNumCloud* : qualification exigée, avec un plan de sécurisation des données à trois ans.
- *Siemens Teamcenter* : PLM à interfacer.
- *USF* : club des utilisateurs SAP francophones, où le retour d'expérience a été présenté.

## 5. Mots-clés
souveraineté, rationalisation applicative, réversibilité, dépendance fournisseur, conduite du changement, retour d'expérience

## Lecture CPO
- **Implications** :
  - Faire de l'hébergement exigé (qualification, extraterritorialité) un critère éliminatoire dès la short list d'un progiciel, et non une question traitée après le choix.
  - Prévoir dans le planning et le budget le surcoût de SecNumCloud : délais, environnements dédiés, organisation des équipes offshore.
  - Utiliser le taux de spécifiques comme indicateur de rationalisation du parc (ici de 30 % à 6 %) et le suivre dans la durée.
  - Sanctuariser le budget de conduite du changement, que le porteur du projet considère lui-même comme la condition du démarrage.
- **Fiabilité** : retour d'expérience d'un praticien client, présenté dans un club utilisateurs SAP, donc plutôt favorable à SAP et à ses partenaires. Les chiffres (taux de standard, retard) sont précis mais déclaratifs. Le projet n'est pas encore en production.
- **Maturité** : Tendance émergente : les ERP sur cloud qualifié restent rares, mais la demande progresse dans la défense et le secteur public.
- **Réutilisation** : présentation client DSI sur le choix d'un progiciel sous contrainte de souveraineté ; article OCTO sur la rationalisation applicative (fit-to-standard, réduction des spécifiques) ; post LinkedIn « quand l'hébergeur choisit l'ERP ».
