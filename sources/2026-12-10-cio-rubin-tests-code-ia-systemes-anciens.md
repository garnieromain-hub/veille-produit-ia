# When the fix becomes the failure, Part 1: Aging systems, AI-generated code and the forgotten discipline of software testing

**Référence** : Howard A. Rubin (Rubin Worldwide), CIO.com, 9 décembre 2026, tribune (rubrique Opinion, première partie d'une série de deux), https://www.cio.com/article/4257994/when-the-fix-becomes-the-failure-part-1-aging-systems-ai-generated-code-and-the-forgotten-discipline-of-software-testing.html

**Axe** : Portefeuille numérique (Transformation des entreprises)

## 1. L'idée clé
Les pannes en série de novembre 2026 ne s'expliquent ni par l'âge des systèmes ni, à ce jour, par du code généré par l'IA : ce sont des changements qui ont franchi ou contourné les contrôles. Le vrai risque de l'ère de l'IA est que la vitesse de changement dépasse la capacité de vérification ; le remède est de remettre à niveau l'assurance indépendante (tests de bout en bout, déploiement contrôlé, responsabilité), pas d'interdire l'IA.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Forrester sur les pannes de novembre](2026-11-27-register-forrester-pannes-maintenance.md) (cause commune : dette technique et sous-investissement), la fiche [Anderson sur la panne de la FAA](2026-11-24-cio-anderson-faa-dette-technique-ia.md) (l'IA produit plus vite que l'on ne teste) et la fiche [Stephens sur l'usure des systèmes hérités](2026-11-26-cio-stephens-legacy-usure.md) (l'âge n'est pas la cause, l'entretien l'est).
- **Une autopsie incident par incident** : FAA (travaux sur un routeur, environ 1 000 tentatives de connexion toutes les quatre à cinq secondes qui saturent des équipements télécoms anciens, 17 centres de contrôle sur 22 touchés), Microsoft 365 (défaut latent d'une mise à jour révélé par un basculement), Workday (des tests de reprise connectés par erreur aux bases de production), JPMorgan Chase, United Airlines, Apple, réseau de la NSA. Là où Forrester voyait une tendance unique, Rubin montre des mécanismes distincts.
- **Quatre dangers qui produisent la même panne** : incompatibilité entre neuf et ancien (y compris hypothèses non documentées), défauts latents activés par la charge ou le basculement, mécanismes de résilience qui partagent des dépendances avec la production, changements approuvés un à un mais dangereux ensemble. Une grille de diagnostic plus fine que « dette technique ».
- **Une position nuancée sur le code IA** : aucune preuve publique (au 23 novembre) que du code généré ait causé ces pannes ; les études montrent des gains de productivité (environ 26 % de tâches en plus dans une étude randomisée sur 4 867 développeurs), des faiblesses de sécurité et parfois aucun effet ; il n'existe pas de « taux de bugs de l'IA ». Le danger est le code qui compile et paraît juste mais cache un défaut propre à l'environnement de l'entreprise.
- **La « pile d'assurance » en sept couches** : exigences et analyse des dangers, revue indépendante, tests unitaires à régression, sécurité et chaîne d'approvisionnement, tests orientés panne (charge, injection de fautes, basculement), ingénierie de mise en production (canari, retour arrière testé), apprentissage opérationnel. L'IA peut écrire des tests, mais ne doit pas être à la fois auteur, exécutant et juge d'une livraison.

## 3. Résumé
Rubin part des pannes de mi-novembre 2026 (contrôle aérien, compagnies aériennes, banques, outils collaboratifs) et de l'explication officielle : correctifs et mises à niveau de systèmes anciens, connectés à des technologies plus récentes. Il la juge crédible mais insuffisante : une mise à niveau ratée est un changement qui a franchi ou évité les contrôles, et la vraie question est pourquoi ces contrôles ont laissé la panne se propager. Il précise qu'au 23 novembre, rien ne montre publiquement que du code généré par l'IA ou une cyberattaque coordonnée soit en cause. Il détaille ensuite les incidents du 12 au 17 novembre comme autant de mécanismes distincts, puis en tire quatre dangers capables de produire la même panne. Pour la FAA, l'isolement des sites et la désactivation d'une fonction de diffusion du routeur ont contenu la crise : un problème d'intégration et de confinement, pas un bug de code avéré. L'âge, insiste-t-il, est un facteur de risque, pas un diagnostic : un système ancien peut être bien gouverné, un neuf fragile. Il en vient à l'IA : gains de productivité réels mais qui ne mesurent ni la sécurité ni la fiabilité ; garde-fous, bibliothèques sûres, revue humaine et vérification indépendante font une différence mesurable. L'erreur organisationnelle principale est d'accélérer la production sans dimensionner les tests, le contrôle des changements et la réponse aux incidents. Il défend le test piloté par des humains non par nostalgie du manuel mais comme jugement indépendant sur ce qu'il faut tester et le risque acceptable, puis propose sa pile d'assurance en sept couches, en notant que pour l'infrastructure ancienne, les tests d'interface et de charge comptent plus que le générateur de code. La seconde partie, « An integrity compact for AI-era modernization », proposera dix exigences pour les opérateurs d'infrastructures critiques, les grandes banques, les fournisseurs à l'échelle nationale et les administrations.

## 4. Citations et noms
**Citations** :
- Le risque central est que la vitesse de changement dépasse la capacité de vérification (paraphrase de la thèse de l'auteur).
- L'âge est un facteur de risque, pas un diagnostic de cause racine (paraphrase).
- L'IA peut aider à écrire des tests, mais ne doit pas être seule auteure, exécutante et juge d'une mise en production (paraphrase).

**Noms cités** :
- *Howard A. Rubin* : économiste de la technologie, fondateur et PDG de Rubin Worldwide ; auteur.
- *FAA* : panne du 13 novembre, saturation d'équipements télécoms anciens, 17 centres en route sur 22 touchés.
- *Microsoft 365* : défaut latent d'une mise à jour antérieure, révélé par le trafic de basculement (12-13 novembre).
- *Workday* : maintenance ou test de reprise ayant connecté des services aux bases de production (13-14 novembre).
- *JPMorgan Chase* : bug logiciel sur des systèmes sur site (16 novembre).
- *United Airlines* : incident du système de masse et centrage (16 novembre).
- *Apple* : mise à jour interne (17 novembre), cause détaillée non publiée.
- *NSA* : dégradation de réseau pendant une maintenance programmée (17 novembre).
- *Étude randomisée sur 4 867 développeurs dans trois entreprises* : environ 26 % de tâches achevées en plus avec un assistant de code (étude non nommée dans l'article).

## 5. Mots-clés
dette technique, résilience, qualité, code généré par l'ia, tests logiciels, contrôle des changements

## Lecture CPO
- **Implications** :
  - Quand l'IA accélère le développement, dimensionner en proportion les tests, le contrôle des changements et la réponse aux incidents : c'est une ligne budgétaire du portefeuille, pas un coût caché des équipes.
  - Utiliser les quatre dangers comme grille de revue des changements sur les produits adossés à des systèmes anciens, en particulier les interfaces, la charge et les mécanismes de reprise.
  - Garder une vérification indépendante de l'auteur du code (humain ou IA) dans la définition de « fini » : l'IA qui écrit, teste et valide seule est un point de rupture.
- **Fiabilité** : tribune d'un consultant et économiste de la technologie (Rubin Worldwide vend du conseil et des analyses aux DSI) ; conflit d'intérêts modéré, aucune offre promue. Le récit des incidents s'appuie sur les communications publiques des organisations, l'auteur signale lui-même les limites (cause d'Apple non publiée). Le chiffre de 26 % vient d'une étude randomisée réelle mais non nommée ; l'auteur souligne qu'elle mesure la productivité, pas la fiabilité.
- **Maturité** : Pratique établie : les disciplines de test et de mise en production décrites sont connues ; l'apport est leur remise au premier plan face à l'accélération par l'IA et la grille des quatre dangers.
- **Réutilisation** : article OCTO sur « vitesse de changement contre capacité de vérification », en série avec Forrester, Anderson et Stephens ; présentation client DSI sur la pile d'assurance en sept couches ; à suivre : la seconde partie et ses dix exigences.
