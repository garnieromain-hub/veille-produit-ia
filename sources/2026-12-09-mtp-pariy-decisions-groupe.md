# Why a room full of smart people makes worse decisions, and what to do about it

**Référence** : Oleksandra Pariy, Mind the Product, 8 décembre 2026, article (billet de praticienne), https://www.mindtheproduct.com/why-a-room-full-of-smart-people-makes-worse-decisions-and-what-to-do-about-it-by-oleksandra

**Axe** : Product management

## 1. L'idée clé
Réunir des personnes compétentes n'améliore une décision que si chacune juge de façon indépendante avant d'en parler. En réunion, la discussion détruit cette indépendance : l'information partagée par tous écrase celle qu'un seul détient. Il faut donc recueillir les jugements individuels, par écrit, avant toute discussion.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Emily Andrews, les trois vaches sacrées du leadership produit](2026-11-23-mtp-andrews-trois-vaches-sacrees.md) (même média : la qualité de la décision compte plus que la question de savoir qui décide) et le discours dominant sur la prise de décision en équipe (sécurité psychologique, écriture avant réunion façon « memo » Amazon).
- **Un diagnostic précis, la condition d'indépendance du théorème du jury de Condorcet** : la compétence des participants est rarement le problème, c'est l'indépendance des jugements qui manque. Andrews posait la question de la qualité de la décision ; Pariy donne le mécanisme et le remède.
- **Un cas d'incident concret** : une réunion de cinq personnes choisit un rollback inutile ; la vraie cause (un service de prix tiers passé de la virgule au point décimal) n'apparaît qu'en interrogeant trois spécialistes séparément. L'auteure le relie au problème du « profil caché » (« hidden profile »).
- **Le tour de table comme piège** : un vote rapide en séquence donne le même poids à trois avis survolés qu'à une analyse approfondie, et fait douter celle qui l'a menée.
- **Une séquence de réunion « vouloir, savoir, faire »** : s'accorder sur le résultat voulu et les critères de succès, puis rassembler ce qu'on sait, et seulement ensuite produire des options.
- Le reste (sécurité psychologique, écrire avant de parler) est connu ; l'apport tient dans le cadrage par l'indépendance et dans l'exemple.

## 3. Résumé
L'auteure part d'un constat de carrière : plus il y a de gens compétents dans la salle, plus la décision est parfois mauvaise, à rebours de l'idée, issue du théorème du jury de Condorcet, qu'un groupe converge vers la bonne réponse. Elle raconte une panne : son entreprise exploite une place de marché d'objets du jeu CS2 qui achète automatiquement aux utilisateurs ; un mercredi, plus aucun achat. Un appel à cinq (deux ingénieurs backend, une data scientist, deux PM) décide vite de revenir sur la mise en production de la veille ; rien ne change, et l'entreprise perd des utilisateurs et de l'argent un deuxième jour. Un PM reprend alors l'analyse avec trois spécialistes, un par un : un service de prix externe avait changé son format décimal sans prévenir, les prix étaient mal lus et les achats ignorés, sans déploiement ni erreur dans les logs. Elle explique ensuite trois mécanismes qui enfouissent l'information utile : l'effet de connaissance commune (on parle de ce que tous savent), le blocage de production et la peur d'être jugé, et le coût social du désaccord, illustré par une étude de Tom Gole et Simon Quinn sur des juges de tournois de débat, plus enclins à suivre le favori après avoir été en désaccord. Le principe qui en découle : restaurer l'indépendance des jugements. Les techniques suivent : écrire avant de parler (dans la panne, chacun aurait dû lister les signaux observés, pas proposer une cause) ; éviter le tour de table, illustré par trois collègues qui disent « non » après lecture rapide face à une quatrième qui dit « oui » après analyse ; séquencer la réunion en « vouloir, savoir, faire ». Elle conclut sur la sécurité psychologique, nécessaire mais insuffisante : sans exigence on obtient un « club de loisirs », sans sécurité une « usine à anxiété ».

## 4. Citations et noms
**Citations** :
- « Le jugement indépendant d'abord, la discussion ensuite. » (« Independent judgment first, discussion second. »), Oleksandra Pariy
- La sécurité seule produit un « club de loisirs », l'exigence seule une « usine à anxiété » (« hobby club », « anxiety factory »), Oleksandra Pariy

**Noms cités** :
- *Oleksandra Pariy* : CPO de Skins.Cash, place de marché de biens numériques, auteure et témoin de la panne.
- *Théorème du jury de Condorcet* : fondement de l'idée que le groupe décide mieux, à deux conditions (compétence, indépendance).
- *Problème du profil caché* (« hidden profile ») : l'information clé est détenue par une seule personne et ne sort pas en groupe.
- *Effet de connaissance commune* (« common knowledge effect ») : l'information partagée par plusieurs est surreprésentée dans la discussion.
- *Blocage de production et appréhension de l'évaluation* : limites du brainstorming oral.
- *Tom Gole et Simon Quinn* : économistes, étude sur le coût social du désaccord chez des juges de tournois de débat.
- *Sécurité psychologique* : socle que les techniques compensent en partie.

## 5. Mots-clés
prise de décision, leadership produit, sécurité psychologique, gestion d'incident, facilitation

## Lecture CPO
- **Implications** :
  - Rituels produit (priorisation, go/no-go, post-mortem) : imposer un temps d'écriture individuelle avant la discussion, et supprimer le tour de table d'ouverture.
  - En gestion d'incident, demander d'abord à chacun la liste des signaux observés, pas une hypothèse de cause ; interroger les spécialistes séparément quand le groupe s'enlise.
  - Structurer les réunions de décision en trois temps (objectif et critères, connaissances, options) : utile aussi pour les comités de portefeuille.
- **Fiabilité** : billet de praticienne, fondé sur une expérience personnelle et sur des concepts connus de psychologie sociale ; l'étude citée n'est pas détaillée (pas de référence complète). Pas d'intérêt commercial apparent.
- **Maturité** : Pratique établie : l'écriture avant la réunion et la sécurité psychologique sont des pratiques connues ; l'article les justifie par un principe unique.
- **Réutilisation** : atelier OCTO School of Product sur les rituels de décision ; post LinkedIn « Le tour de table tue l'analyse la plus approfondie » ; à associer à la fiche Andrews dans un article OCTO sur la qualité de la décision produit.
