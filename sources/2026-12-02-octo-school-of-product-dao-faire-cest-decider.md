# CR SoPo 2026 - Faire, c'est décider : le craft à l'ère de l'IA, quel rôle pour le designer ?

**Référence** : Nhat Minh Phan, Blog OCTO, 1er décembre 2026, article (compte rendu de la conférence de Romain Dao, designer autodidacte et formateur Figma et design systems, à la School of Product 2026), https://blog.octo.com/cr-sopo-2026--faire-cest-decider--le-craft-a-lere-de-lia-quel-role-pour-le-designer

**Axe** : Product management (IA appliquée au produit)

## 1. L'idée clé
L'IA rend au designer le pouvoir de tout faire seul, du parcours au code déployé, mais ce qui fait sa valeur reste le choix : savoir ce qu'on demande, découper, reporter le superflu, reprendre à la main et vérifier. L'IA accélère la production ; elle ne doit pas déposséder le designer de sa capacité de décision.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Louise Gazeau à la School of Product](2026-12-01-octo-school-of-product-gazeau-artisan-produit.md) (même journée, même thèse de l'artisan qui garde « l'art » et délègue « la vaisselle ») et la fiche [Talbot sur le vibe coding](2026-10-16-talbot-vibe-coding-decisions-cachees.md) (le vibe coding cache les décisions au lieu de les supprimer).
- **Un cas complet de designer qui construit seul** : l'application « Chicken Arena » est déroulée étape par étape (récit oral à l'IA, parcours dans FigJam, découpage des demandes, abandon d'une arène 3D trop lourde, personnages générés, reprise dans Figma, nettoyage du code). Gazeau parlait de la place du designer dans une équipe ; Dao montre le geste de bout en bout.
- **Un coût et un gain chiffrés, même approximatifs** : les personnages prennent une journée au lieu d'un mois avec Claude Design ; la pile d'outils (Cursor, Claude, Lovable, Supabase, Vercel, Figma…) coûte 350 à 400 € d'abonnements par mois.
- **Comprendre la technique sans être développeur** : là où Talbot défend la friction avec l'ingénieur, Dao propose au designer d'acquérir le vocabulaire de base (fichier trop lourd, fonction dupliquée, stockage) pour faire lui-même des choix éclairés, et d'ajouter des vérifications automatiques du CSS.
- Pour le reste (expérience vécue comme singularité, méfiance envers les évidences), redite du discours dominant sur le jugement humain face à l'IA.

## 3. Résumé
Point de départ : si l'IA permet au designer de tout faire, qu'est-ce qui distingue encore son travail ? Romain Dao répond par son parcours. Autodidacte, il apprend Flash et Photoshop, puis HTML et CSS, en refaisant des maquettes ; il en retient que chercher et poser les bonnes questions est la compétence première. Après Criteo, il cofonde « Lâche ta gratte », location d'instruments entre particuliers arrêtée pour des raisons d'assurance. Vers 2013-2014, le développement web se complexifie, il devient freelance et formateur ; dix ans plus tard, l'IA lui rend la capacité de créer seul, ce qui l'oblige à interroger sa valeur ajoutée. Avec *Good Will Hunting*, il oppose le savoir livresque de l'IA à l'expérience vécue. L'histoire d'un puits jamais utilisé, parce que la marche vers l'ancien point d'eau était le seul moment de calme des femmes du village, illustre le danger des idées évidentes. Il compare l'apprentissage à la cuisine (aucun chef n'a commencé par les étoiles) et dit avoir progressé au contact des développeurs et de leurs « et si… ? » : un bon designer est un peu un « emmerdeur ». Le piège avec l'IA est de tout valider par facilité et de se retrouver avec du code incompris : il faut relire et vérifier. Vient le cas « Chicken Arena », né d'un jeu de « killer » raté à un mariage : contrainte sans réseau (Bluetooth ou NFC), besoin d'un arbitre révélé dans FigJam, version 3D sur Lovable abandonnée, personnages et variantes générés en une journée, fichiers repris un par un dans Figma, avatars fantaisistes pour faire rire, code nettoyé. Le premier résultat est médiocre, mais la base est saine. Conclusion : apprendre à chercher, c'est apprendre à demander ; garder le choix ; crafter et faire, même ce qui existe déjà.

## 4. Citations et noms
**Citations** :
- « L'IA accélère la production, mais elle ne doit pas vous déposséder de votre capacité de choix. », Romain Dao
- « Dans la vie, toutes les réussites sont des échecs qui ont raté. », Romain Gary, cité par Romain Dao
- Un bon designer est un peu un « emmerdeur », Romain Dao

**Noms cités** :
- *Romain Dao* : designer autodidacte, formateur Figma et design systems, intervenant.
- *Nhat Minh Phan* : auteur du compte rendu (OCTO).
- *School of Product 2026* : événement où la conférence a été donnée.
- *Criteo* : ancien employeur de l'intervenant.
- *Lâche ta gratte* : startup de location d'instruments cofondée par l'intervenant, arrêtée.
- *Chicken Arena* : application mobile servant d'étude de cas.
- *Claude Design* : outil utilisé pour générer les personnages (une journée au lieu d'un mois).
- *Figma, FigJam, Lovable, Cursor, Claude, Supabase, GitHub, Vercel* : outils de la chaîne de construction.
- *Good Will Hunting, Worms* : références culturelles (expérience vécue ; clin d'œil graphique).

## 5. Mots-clés
product builder, prototypage ia, design produit, jugement produit, vibe coding

## Lecture CPO
- **Implications** :
  - Les designers peuvent livrer seuls un prototype fonctionnel : le CPO doit dire où s'arrête le prototype et où commence le produit (relecture, nettoyage, reprise par l'ingénierie).
  - Former les designers et les PM à un vocabulaire technique minimal (poids des fichiers, duplication, stockage) plutôt qu'au code.
  - Budgéter la pile d'outils IA par personne (ordre de grandeur cité : 350 à 400 € par mois).
- **Fiabilité** : retour de praticien, formateur dont la notoriété repose sur ces outils ; projet personnel sans enjeu de production ; chiffres déclaratifs (une journée contre un mois). Compte rendu publié par OCTO, organisateur de l'événement.
- **Maturité** : Tendance émergente : le designer qui construit seul avec l'IA se répand, mais les garde-fous restent individuels.
- **Réutilisation** : à combiner avec la conférence Gazeau dans un article OCTO ou un post LinkedIn sur « le designer à l'ère de l'IA : construire seul sans abdiquer le choix » ; le cas Chicken Arena peut servir d'exemple en présentation client.
