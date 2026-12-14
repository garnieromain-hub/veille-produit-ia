# Gianmaria Perancin (USF) : « Le code spécifique devient un lest au moment de migrer »

**Référence** : Laurent Delattre, IT for Business, 11 décembre 2026, entretien (propos recueillis lors de la Matinale IT for Business du 18 novembre 2026), https://www.itforbusiness.fr/gianmaria-perancin-usf-code-specifique-migration-s4hana-111078

**Axe** : Portefeuille numérique

## 1. L'idée clé
Le passage à S/4HANA n'est pas une montée de version mais une migration, et chaque développement spécifique accumulé devient un poids : il faut décider, fonction par fonction, ce qu'on garde, ce qu'on remet au standard et ce qu'on déporte. Les clients attendent de SAP qu'il les aide à bâtir un retour sur investissement en trois ans au plus, et qu'il rende maîtrisables l'accès aux données et le coût de son IA.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Jain, agents et plateformes SAP et ServiceNow](2026-11-24-cio-jain-agents-plateformes-sap-servicenow.md) (fin de maintenance d'ECC fin 2027), la fiche [McCormick, attendre l'IA agentique avant de changer d'ERP](2026-12-05-cio-mccormick-erp-ia-agentique.md) et la fiche [Arquus, ERP sur cloud souverain](2026-12-01-lemagit-arquus-erp-cloud-souverain.md) (retour présenté à la convention USF).
- **Le spécifique comme décision métier et comme coût différé** : garder du code spécifique fait gagner du temps à la bascule mais coûte pendant des années, d'autant que les développeurs ABAP vont se raréfier. C'est un argument de coût complet que McCormick n'abordait pas.
- **Un seuil de ROI exprimé par les clients** : trois ans maximum, sinon la migration n'a pas d'intérêt. Chiffre d'association d'utilisateurs, pas d'éditeur.
- **Un retard chiffré** : selon l'enquête 2026 de l'USF, près de quatre organisations sur dix doivent encore lancer leur migration ou n'en sont qu'au début, à un an de la fin de la maintenance standard.
- **L'accès aux données comme sujet de négociation** : SAP réserve l'extraction massive de données et l'intégration d'agents IA aux voies qu'il approuve, et l'USF négocie ces règles d'API. Cela rejoint, côté SAP, le péage d'accès des agents décrit pour Salesforce.
- **Le coût de l'IA, jugé non maîtrisable** : même avec les outils de simulation de SAP, les clients connaissent mal leur consommation ; la grille tarifaire est le prochain sujet de discussion.

## 3. Résumé
L'article part d'une correction de vocabulaire faite par Gianmaria Perancin, président de l'USF, à la Matinale IT for Business du 18 novembre : S/4HANA n'est « pas qu'une montée de version », c'est une migration. Il pose le calendrier : la maintenance standard de SAP ERP 6.0 (ECC) s'achève fin 2027, avec une prolongation payante possible jusqu'à fin 2030, et près de quatre organisations sur dix doivent encore lancer leur migration ou en sont aux premières étapes (enquête USF 2026). Il demande à SAP d'aider à construire un ROI positif, atteint en trois ans maximum. Vient ensuite le prix du retour au standard : SAP veut un cœur d'ERP standard, avec des fonctions déportées sur une plateforme d'extension, ce qui oblige les clients historiques à arbitrer chaque développement spécifique. Le cloud privé permet d'en emporter une partie et d'étaler le chantier, mais la raréfaction des développeurs ABAP rend ce spécifique coûteux à long terme. Sur la souveraineté, Perancin insiste sur les conditions d'exploitation plus que sur la localisation : risque de coupure, dépendance aux puces, logiciels et infrastructures étrangers, et besoin de savoir qui accède aux données. L'USF négocie avec SAP les règles d'usage des API, l'éditeur réservant certains usages (extraction massive, agents IA) à ses voies approuvées. Enfin, sur l'IA, il salue l'intégration de modèles existants, dont ceux de Mistral, mais pointe deux sujets ouverts (le périmètre des données à croiser entre systèmes, le passage à l'échelle) et un coût que les clients ne maîtrisent pas ; la grille tarifaire sera le prochain sujet de discussion avec SAP.

## 4. Citations et noms
**Citations** :
- « Le code spécifique devient un lest au moment de migrer. » (Gianmaria Perancin)
- « Il faudrait y parvenir en trois ans maximum pour que ça présente un intérêt. » (Gianmaria Perancin, sur le ROI de la migration)
- « Le coût, aujourd'hui, on n'arrive pas à le maîtriser. » (Gianmaria Perancin, sur l'IA de SAP)

**Noms cités** :
- *Gianmaria Perancin* : président de l'USF, interviewé.
- *USF (Association des utilisateurs SAP francophones)* : club d'utilisateurs, auteur de l'enquête 2026 sur l'état des migrations.
- *Laurent Delattre* : journaliste d'IT for Business.
- *Thomas Pagbé* : animateur de la Matinale IT for Business du 18 novembre 2026, à qui Perancin répondait.
- *SAP, S/4HANA, SAP ERP 6.0 (ECC)* : éditeur, ERP cible et ERP historique en fin de maintenance.
- *ABAP* : langage des développements spécifiques SAP, dont les développeurs vont se raréfier.
- *Mistral* : éditeur de modèles intégrés par SAP.

## 5. Mots-clés
rationalisation applicative, dette technique, dépendance fournisseur, souveraineté, tarification IA, arbitrage de portefeuille

## Lecture CPO
- **Implications** :
  - Traiter le spécifique SAP comme un portefeuille à arbitrer : pour chaque développement, valeur métier, coût de maintenance sur plusieurs années (avec la pénurie ABAP) et option standard.
  - Fixer un horizon de ROI explicite (trois ans pour l'USF) dans le business case de migration, plutôt qu'un projet subi par obligation de calendrier.
  - Intégrer au choix d'architecture les règles d'accès aux données et aux agents imposées par l'éditeur : elles conditionnent les futurs cas d'usage IA.
  - Ne pas lancer l'IA de l'ERP sans modèle de consommation : simuler, plafonner et suivre.
- **Fiabilité** : président d'une association d'utilisateurs, donc porte-parole des clients face à l'éditeur ; seul chiffre sourcé : l'enquête USF 2026, sans méthodologie rappelée dans l'article.
- **Maturité** : Pratique établie : la migration ECC vers S/4HANA et le retour au standard sont des chantiers connus ; la négociation sur l'accès des agents et le coût de l'IA est, elle, émergente.
- **Réutilisation** : présentation client DSI sur la migration S/4HANA vue comme un arbitrage de portefeuille (le spécifique comme dette) ; post LinkedIn « le spécifique, un lest » ; table ronde sur la dépendance aux éditeurs et le péage d'accès des agents, avec la fiche Salesforce.
