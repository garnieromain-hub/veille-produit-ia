# Le vibe coding ne tue pas le cahier des charges : il le rend obligatoire

**Référence** : Eliel Tzamanis (Eliel Studio), Journal du Net, 21 décembre 2026, chronique, https://www.journaldunet.com/intelligence-artificielle/1560643-le-vibe-coding-ne-tue-pas-le-cahier-des-charges-il-le-rend-obligatoire/

**Axe** : Product management (IA appliquée au produit)

## 1. L'idée clé
L'IA a fait chuter le coût du code, pas celui d'une demande floue, qu'elle rend même plus cher parce qu'elle comble les vides avec assurance. Le cahier des charges devient donc obligatoire, mais court (cinq pages pour une petite structure) et centré sur le besoin plutôt que sur la solution.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Talbot, le vibe coding cache les décisions](2026-10-16-talbot-vibe-coding-decisions-cachees.md), qui dit déjà que le modèle tranche par défaut ce qu'on n'a pas spécifié, et la fiche [Fandre, le citizen developer à l'ère de l'IA](2026-11-25-thiga-fandre-citizen-developer-ia.md) sur la surface de risque.
- **Une donnée sur la nature des failles** : selon l'étude de Tenzai (décembre 2025), 69 failles sur quinze applications générées par cinq outils, aucune dans les familles classiques connues depuis vingt ans ; les plus graves portent sur les droits d'accès et les règles métier, c'est-à-dire précisément le contenu d'un cahier des charges. Talbot posait l'idée sans chiffre.
- **Une liste minimale de questions, pensée pour une PME** : problème en une phrase et son coût, utilisateurs et appareils, déroulé actuel avec les fichiers utilisés, données et droits (voir, modifier, supprimer), comportement en cas d'incident, critère de réussite fixé avant de commencer.
- **Le document à double usage** : le même texte guide l'IA pour un prototype et sert à comparer les réponses de prestataires.
- **Le lien avec des références françaises** : norme NF EN 16271 (« expression fonctionnelle du besoin »), CNIL, ANSSI et BSI, là où le débat est surtout nourri de sources américaines.

## 3. Résumé
L'auteur reprend la distinction de Simon Willison : faire du vibe coding, c'est construire avec une IA sans relire le code ; dès qu'on relit, teste et explique, on revient au développement classique. L'IA écrit bien écrans, formulaires et tests, mais décider à quoi ils servent, pour qui et avec quelles limites reste humain. Or elle exécute aussi les oublis : elle ne devine pas une règle non écrite et ne signale pas qu'elle l'ignore. L'étude de Tenzai le montre : 69 failles sur quinze applications, concentrées sur « qui a le droit de faire quoi » et sur les règles propres à l'activité. Dans une PME, ces règles vivent dans de vieux tableurs, dans la mémoire de quelques salariés ou dans des habitudes (remise au client historique, double validation au-delà d'un montant, confidentialité des salaires) ; un prestataire humain finit par les découvrir à force de questions, l'IA ne pose que celles qu'on l'invite à poser. L'auteur ne défend pas pour autant le document de cinquante pages : cinq pages suffisent, à condition de décrire le besoin et non la solution (« il nous faut un CRM » choisit l'outil avant d'avoir compris le problème). Il liste les questions à couvrir, insiste sur le double usage du document, puis cantonne le vibe coding à la maquette et à l'outil personnel sans données de tiers : dès que l'outil touche clients, salariés ou argent, ANSSI et BSI rappellent que les assistants de code ne remplacent pas des développeurs expérimentés. Conclusion : formuler son problème en une phrase ; si elle ne vient pas, l'IA ne la trouvera pas à votre place.

## 4. Citations et noms
**Citations** :
- « L'IA a fait chuter le coût du code. Elle n'a rien changé au coût d'une demande floue. » (Eliel Tzamanis)
- « Elle ne devine pas la règle qu'on a oublié d'écrire, et elle ne signale pas qu'elle l'ignore. » (Eliel Tzamanis)
- « Ce qui manque n'est plus le code, mais la description exacte de ce qu'on attend. » (Eliel Tzamanis)

**Noms cités** :
- *Simon Willison* : développeur, auteur de la définition stricte du vibe coding (sans relecture du code).
- *Tenzai* : société de sécurité, étude de décembre 2025 sur les failles de cinq outils de vibe coding.
- *Norme NF EN 16271 (AFNOR)* : cadre de l'expression fonctionnelle du besoin.
- *CNIL* : recommande de cartographier le parcours des données dès le début.
- *ANSSI et BSI* : recommandations sur les assistants de code et leurs risques de sécurité.

## 5. Mots-clés
vibe coding, expression du besoin, sécurité, prototypage, product discovery

## Lecture CPO
- **Implications** :
  - Le travail de cadrage du PM ou du PO ne disparaît pas avec le vibe coding, il devient l'entrée directe de la construction : à valoriser dans le rôle plutôt qu'à réduire.
  - Avant de laisser des métiers générer des applications, exiger un cadrage court (problème, utilisateurs, droits, incident, critère de succès) : c'est aussi la meilleure protection contre les failles de droits d'accès.
  - Fixer une frontière claire : prototype libre, mais revue technique obligatoire dès qu'il y a données de clients, de salariés ou flux d'argent.
- **Fiabilité** : chronique d'un dirigeant de studio qui vend probablement du développement ou du conseil aux PME, donc intérêt à valoriser le cadrage ; chiffres sourcés (Tenzai, sans détail de méthode ni noms des outils), références institutionnelles exactes.
- **Maturité** : Tendance émergente : le retour de la spécification comme contrepartie du code généré se diffuse (« spec-driven development »), sans être encore une pratique installée dans les PME.
- **Réutilisation** : post LinkedIn sur « le code est devenu bon marché, pas la demande floue » ; présentation client sur le cadrage d'un projet de vibe coding métier, avec la liste des six questions ; article OCTO sur le retour de l'expression de besoin.
