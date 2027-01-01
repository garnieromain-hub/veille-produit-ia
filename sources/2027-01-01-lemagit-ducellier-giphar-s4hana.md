# GIPHAR ou les surprises d'un déploiement S/4

**Référence** : Philippe Ducellier, LeMagIT, 17 décembre 2026, étude de cas (retour d'expérience à partir d'entretiens avec le DSI et le directeur Business Solutions de GIPHAR), https://www.lemagit.fr/etude/GIPHAR-ou-les-surprises-dun-deploiement-S-4

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
Une conversion technique de SAP ECC vers S/4HANA peut réussir sa bascule dans les délais et le budget et révéler quand même des chantiers cachés hors périmètre : une brique de prise de commandes incompatible, un décisionnel impossible à transposer dans le cloud, une facture de licences gonflée par des rôles jamais nettoyés. Selon la DSI de GIPHAR, ces surprises viennent d'un cadrage trop léger. La valeur se cherche maintenant sur cette fondation, avec l'intégration et l'IA.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Projet SAP : les coûteuses leçons d'Asda](2026-12-15-itforbusiness-asda-sap-lecons.md) (dérive massive en cumulant séparation et modernisation), la fiche [Arquus](2026-12-01-lemagit-arquus-erp-cloud-souverain.md) (greenfield « fit-to-standard ») et la fiche [Gendarmerie](2026-12-21-itforbusiness-bereziat-gendarmerie-sap.md) (intégration internalisée, sur site). Discours dominant : les migrations S/4 dérapent à cause des développements spécifiques et de la qualité des données.
- **Le coût caché est dans les licences, pas dans le projet** : le budget, supérieur à un million d'euros, a été tenu grâce à une provision pour aléas, mais le coût d'exploitation a augmenté à cause des FUE (Full Use Equivalent), l'unité de licence S/4HANA, qui facture les droits attribués à chaque utilisateur. Les rôles accumulés au fil des ans ont dû être nettoyés après coup. Les fiches précédentes ne parlaient pas de licences.
- **Le périmètre exclu revient par les interfaces** : l'OMS maison, connu comme obsolète mais laissé hors projet, s'est révélé incompatible ; l'équipe a dû terminer une version en microservices développée plus de deux ans avant et jamais recettée. C'est un argument concret pour cartographier les applications voisines avant de cadrer.
- **Un décisionnel éclaté par la migration** : la base HANA sur site servait à la fois au reporting opérationnel et décisionnel ; GIPHAR a trié ses rapports et migré vers Snowflake, et se retrouve avec trois outils (Tableau, Power BI, BusinessObjects).
- **Une leçon sur l'ordre des achats** : le DSI recommande de choisir l'intégrateur par appel d'offres avant le cadrage, pour qu'il le mène lui-même ; GIPHAR a changé de partenaire. Cela nuance le modèle d'Arquus et de la Gendarmerie.

## 3. Résumé
GIPHAR, coopérative de 1 250 pharmacies, a basculé de SAP ECC à S/4HANA en conversion technique (brownfield) les 4 et 5 juillet 2026, avec un peu d'avance selon son DSI, Rodolphe Sallio. L'enjeu interdisait un long arrêt : une commande non livrée peut laisser un patient sans traitement et ouvre la porte aux concurrents, rappelle Alexis Dolci, directeur Business Solutions. D'où un go-live à blanc deux mois avant, plus de 3 500 cas de test passés par les utilisateurs clés, et des pharmacies invitées à faire un peu de stock. Le flux de commandes a été coupé le vendredi, rouvert le lundi, pleinement le mardi ; la vague a été absorbée. Avec l'infrastructure désormais chez RISE, l'équipe craignait pour le pic de 17 h à 20 h, mais un audit de SAP n'a recommandé aucun changement. L'article détaille ensuite trois surprises : l'OMS incompatible, sauvé par une version en microservices terminée pour l'occasion ; le décisionnel, migré vers Snowflake avec Datasphere comme lien vers SAP ; les licences, dont le coût d'exploitation a augmenté à cause des FUE, avec un nettoyage des rôles mené par un expert SAP recruté en interne. Leçons : un cadrage « un peu light », fait vite pour négocier avec SAP avant la fin d'année ; un éditeur sollicité trop tard (avril pour juillet) ; des licences et des rôles à clarifier avant. L'article se termine sur l'IA (outil de comptes rendus et accès à plusieurs LLM pour 120 personnes, adoption prévue de Claude connecté à SAP, « fabrique IA » au stade de MVP, Joule pour les processus internes à l'ERP, projet d'« agent coach » pour les pharmaciens) et sur le chantier de 2027 : l'intégration, avec deux iPaaS testés pour sortir des flux point à point, renforcée par le rachat de PharmaPlatinum.

## 4. Citations et noms
**Citations** :
- « Le projet était plus costaud que ce qu'on imaginait au départ. », Rodolphe Sallio, DSI de GIPHAR
- « C'est maintenant qu'on va aller chercher la valeur de cette fondation. », Alexis Dolci, directeur Business Solutions de GIPHAR
- « On a rangé la chambre. », Rodolphe Sallio

**Noms cités** :
- *GIPHAR* : coopérative pharmaceutique de 1 250 officines, objet du retour d'expérience.
- *Rodolphe Sallio* : DSI de GIPHAR, tire les leçons du cadrage et des licences.
- *Alexis Dolci* : directeur Business Solutions, explique l'enjeu de continuité et la suite.
- *SAP (ECC, S/4HANA, RISE, Datasphere, Joule, FUE)* : éditeur et briques du projet ; FUE est l'unité de licence qui a fait monter le coût d'exploitation.
- *Snowflake, Tableau, Power BI, BusinessObjects* : nouvelle architecture décisionnelle.
- *Anthropic (Claude)* : assistant que GIPHAR prévoit d'adopter et de connecter à SAP.
- *PharmaPlatinum* : société rachetée en septembre, qui renforce l'enjeu d'intégration.

## 5. Mots-clés
modernisation ERP, retour d'expérience, licences, rationalisation applicative, interopérabilité, coût total de possession

## Lecture CPO
- **Implications** :
  - Dans un dossier de migration ERP, chiffrer le coût d'exploitation des licences après bascule (rôles, droits par utilisateur) et pas seulement le coût du projet : c'est là qu'est apparu l'écart chez GIPHAR.
  - Cartographier les applications voisines (commandes, décisionnel) avant le cadrage, même si elles sont hors périmètre : elles reviennent par les interfaces.
  - Pour le pilotage de portefeuille, un projet de conversion technique n'apporte pas de valeur métier par lui-même ; prévoir dès le départ les initiatives qui l'exploiteront (ici intégration par iPaaS et IA).
- **Fiabilité** : journaliste spécialisé ; témoignage de deux dirigeants de l'entreprise, donc présentation favorable de la bascule, mais qui reconnaît ses erreurs de cadrage. Peu de chiffres (budget « supérieur à un million d'euros », hausse des licences non chiffrée).
- **Maturité** : Pratique établie : les migrations S/4HANA en conversion technique sont courantes, et les difficultés décrites (périmètre, licences, décisionnel) sont connues.
- **Réutilisation** : présentation client DSI sur la migration S/4 (avec Asda, Arquus et Gendarmerie : quatre modèles) ; post LinkedIn « le coût caché d'une migration S/4 est dans la licence ».
