# Ingénierie logicielle : la pizza team passe au régime

**Référence** : Reynald Fléchaux, IT for Business, 27 novembre 2026, article d'analyse (compilation de McKinsey, Gartner, Cigref et LeadDev), https://www.itforbusiness.fr/ingenierie-logicielle-agents-ia-petites-equipes-110453

**Axe** : Product management (Transformation des entreprises)

## 1. L'idée clé
Avec les agents, l'équipe « two-pizza » devient trop grosse : les organisations les plus avancées passent à des équipes de deux à cinq personnes, aux rôles élargis, où la valeur se déplace vers la spécification et la validation. Mais écrire le code plus vite ne livre pas plus vite : sans refonte des processus ni plateforme partagée, le gain d'exécution est mangé par la vérification, et la réduction des juniors menace la relève des seniors qui supervisent les agents.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Pragmatic Engineer avec Katelyn Lesse](2026-11-26-pragmatic-engineer-anthropic-lesse.md) (chez Anthropic, les équipes « two-pizza » restent inchangées), la fiche [Thiga sur le Product Builder](2026-11-25-thiga-product-builder-2027.md) (un rôle qui couvre cadrage et production), la fiche [Sahni sur dev et QA](2026-11-23-cio-sahni-dev-qa-code-ia.md) (le goulot se déplace vers la vérification) et la fiche [Nadella sur le code bon marché](2026-11-19-pragmatic-engineer-nadella-code-bon-marche.md) (talents juniors).
- **Des chiffres sur la taille des équipes** : selon McKinsey (août), 79 % des répondants des organisations les plus avancées constatent des équipes plus petites, médiane passée d'environ 10 à 7, près de 20 % des leaders en équipes de 1 à 4 ; Gartner prévoit 60 % d'organisations en « tiny teams » à l'échelle en 2029, contre 15 % en 2026. Lesse décrivait l'inverse chez Anthropic : le débat est ouvert, pas tranché.
- **Une configuration PM + développeur + essaims d'agents** : chez Just Eat (via LeadDev), le PM fixe les objectifs métier, le développeur tranche l'architecture, les agents exécutent. C'est la version « binôme » du Product Builder de Thiga, avec deux personnes au lieu d'une.
- **Quatre rôles émergents selon un membre industriel du Cigref** : architecte de systèmes agentiques, spécialiste du context engineering (présenté comme successeur du product owner), product engineer augmenté et ingénieur FinOps IA. La filiation explicite PO vers context engineer est nouvelle dans la veille.
- **Le paradoxe chiffré** : expérience attribuée à Meta (via LeadDev) en équipes de 3 à 5, changements de code +220 %, fonctionnalités livrées +36 %, incidents techniques et sécurité +40 % ; McKinsey ajoute que ceux qui ont refondu leurs processus avant d'ajouter l'IA ont au moins deux fois plus de chances de dépasser 20 % de gain. Cela chiffre le goulot décrit par Sahni.
- **Gartner ne lie pas petites équipes et baisse d'effectifs** : on peut multiplier les petites équipes pour construire plus d'applications. Un contrepoint utile au récit « moins de monde ».

## 3. Résumé
L'article part de l'image de l'équipe « deux pizzas », qui pourrait bientôt paraître surdimensionnée : chez Just Eat, un responsable de l'ingénierie décrit dans LeadDev un dispositif d'un PM, d'un développeur et d'essaims d'agents, modèle encore émergent. Il appuie ce constat sur deux chiffres : l'étude McKinsey d'août (79 % d'équipes plus petites chez les plus avancés, médiane de 10 à 7, près de 20 % en équipes de 1 à 4) et la prévision Gartner du 7 juillet 2026 (15 % d'organisations en « tiny teams » en 2026, 60 % en 2029, équipes de 4 à 5 personnes, parfois 2 ou 3), Gartner précisant que cela n'implique pas forcément moins d'informaticiens. Une note du Cigref de novembre décrit ensuite le passage de l'exécution manuelle à l'orchestration d'une production largement automatisée : approche « spec-first », code presque accessoire, voire « jetable », agents chargés de la génération, de la documentation, des tests et de la maintenance. Les projets demandent moins de personnes aux compétences plus larges : le développeur spécialiste devient product software engineer, et un membre industriel du Cigref liste quatre rôles émergents. Côté productivité, certaines organisations parlent désormais de facteurs 2 à 10 plutôt que de 10 à 30 % (une entreprise vise x10, sans point d'étape). Retournement : automatiser l'écriture du code ne suffit pas, spécifications, revues, tests de sécurité et déploiement deviennent les nouveaux goulots ; d'où le chiffre McKinsey sur la refonte des processus et l'expérience Meta, à prendre avec prudence selon l'auteur. Gartner insiste sur l'infrastructure partagée (automatisation des tests, plateformes en libre-service, contrôles de sécurité, supervision des agents). L'article termine sur les talents : un membre du Cigref privilégie curiosité, adaptabilité et maîtrise des outils d'IA à l'expertise pure, et Gartner met en garde contre l'arrêt des recrutements juniors, puisque les seniors qui supervisent les agents ont appris en faisant ce que l'IA automatise. Question finale : comment organiser cet apprentissage dans des équipes où l'exécution est déléguée aux machines.

## 4. Citations et noms
**Citations** : rien de notable (la restitution ne fait pas apparaître de citation directe exploitable).

**Noms cités** :
- *Just Eat* : un responsable de l'ingénierie y décrit, dans LeadDev, le trio PM, développeur et essaims d'agents.
- *LeadDev* : média source des témoignages Just Eat et Meta.
- *McKinsey* : étude d'août sur la taille des équipes et rapport sur la refonte des processus avant l'IA.
- *Gartner* : communiqué du 7 juillet 2026 sur les « tiny teams » (60 % en 2029), conditions d'infrastructure et alerte sur les juniors.
- *Cigref* : note de novembre sur l'approche « spec-first » et les rôles émergents, avec le témoignage anonymisé d'un membre industriel.
- *Meta* : expérience rapportée par LeadDev (+220 % de changements, +36 % de fonctionnalités, +40 % d'incidents).
- *Two-pizza team* : format d'équipe de référence que l'article juge en voie de réduction.
- *Spec-first, code jetable* : approche où la spécification prime et le code devient remplaçable.

## 5. Mots-clés
organisation produit, agents IA, goulot d'étranglement, talents juniors, compétences, productivité IA

## Lecture CPO
- **Implications** :
  - Avant de réduire la taille des équipes, refondre le flux (spécification, revue, tests, déploiement) : sinon le gain d'écriture de code se perd en vérification et en incidents.
  - Revoir le rôle du PO : si le context engineering en devient la suite, ce sont la qualité des spécifications et du contexte fourni aux agents qui comptent, plus la gestion du backlog.
  - Mesurer les fonctionnalités livrées et les incidents, pas le volume de changements (l'écart +220 % / +36 % de Meta en est l'illustration).
  - Garder un flux de juniors et un parcours d'apprentissage explicite dans les petites équipes.
- **Fiabilité** : article de presse IT qui compile des sources secondes (McKinsey et Gartner, cabinets qui vendent du conseil sur ces sujets ; Cigref, association de grandes entreprises ; LeadDev). Le chiffre Meta est de seconde main et l'auteur lui-même appelle à la prudence ; l'ambition x10 n'est pas documentée. Méthodologies non détaillées dans l'article.
- **Maturité** : Tendance émergente : plusieurs cabinets convergent sur la réduction des équipes, mais Gartner ne la place à l'échelle que chez 15 % des organisations en 2026 et Anthropic garde ses équipes « two-pizza ».
- **Réutilisation** : table ronde « la topologie des équipes produit à l'ère des agents » en opposant Anthropic (équipes inchangées) et Just Eat (PM + dev + agents) ; post LinkedIn sur le chiffre Meta (+220 % de code, +36 % de fonctionnalités) ; présentation client sur les quatre rôles du Cigref et la filiation PO vers context engineer.
