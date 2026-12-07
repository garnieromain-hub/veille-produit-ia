# Product Builder Night : le récap' des 3 cas IA et Product présentés

**Référence** : Kevin Deniau, Le Ticket, 6 décembre 2026, article (compte rendu de la Product Builder Night #2, co-organisée avec Converteo le 24 novembre à l'école Noé), https://www.le-ticket.fr/product-builder-night-recap-cas-ia-product/151992/. Lecture partielle : la suite de l'article est réservée aux abonnés Premium. Cette fiche couvre le chapeau, le cas Dayuse en entier et l'introduction du cas Converteo. La démarche détaillée de Converteo et le cas Malt (plateforme agentique Malt Mind, nouveaux rôles) n'ont pas été lus.

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Dayuse automatise son service client en quatre étapes (observer en parallèle des humains, formaliser les règles, augmenter, automatiser) et garde l'intelligence en interne : une couche d'agents maison au-dessus de Zendesk, HubSpot ou Notion, plus de dix fois moins chère que l'IA native de l'éditeur. Le préalable n'est pas technique : « si une équipe ne sait pas expliquer un cas, aucun agent ne le pourra ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [T-Mobile sur le contexte des agents](2026-11-23-venturebeat-t-mobile-contexte-agents.md) (une documentation de support complète mais contradictoire égare les agents), la fiche [Cutler TBM 452](2026-11-19-cutler-tbm-452-contexting.md) (le savoir des experts se formule mal), la fiche [Colisto sur le build versus buy](2026-11-23-cio-colisto-build-versus-buy-ia.md) et la précédente couverture de Le Ticket, [School of Product 2026](2026-11-23-le-ticket-school-of-product-2026.md).
- **Un déploiement catégorie par catégorie, après une phase « shadow »** : les agents IA répondent en parallèle des humains, les réponses sont comparées, et une catégorie n'est ouverte qu'une fois la qualité atteinte. C'est une méthode de mise en production progressive, là où T-Mobile documentait surtout un échec.
- **Des chiffres d'une ETI française** : 41 % des quelque 7 400 tickets mensuels traités par l'IA, 29 % de tickets en moins pour les humains, 70 % des quelque 5 000 appels américains mensuels ; 40 % d'automatisation aujourd'hui, objectif 70 % d'ici la fin de l'année. Avec une équipe IA de deux personnes.
- **Garder ses outils, posséder l'intelligence** : un build ciblé au-dessus des SaaS existants, justifié par le coût (plus de dix fois moins cher que l'IA native de Zendesk) et par le fait que « l'IA devient core business ». Colisto et Medjaoui opposaient construire et acheter ; ici on achète l'outil et on construit la couche d'agents.
- **Formaliser avant d'automatiser** : 146 règles métier écrites avec l'équipe service client. Réponse pratique à la difficulté d'expliciter le savoir pointée par Cutler : on l'écrit avec l'équipe, catégorie par catégorie.

## 3. Résumé
La deuxième Product Builder Night, co-organisée par Le Ticket et Converteo, a reçu plus de 450 demandes pour 100 places ; trois cas y ont été présentés (Dayuse, Converteo, Malt). Dayuse, service de réservation d'hôtels à la journée (environ 120 personnes, 10 000 hôtels partenaires, 3 millions de réservations par an, 40 % de l'activité aux États-Unis, présent dans 30 pays), peine à recruter pour couvrir tous les fuseaux horaires de son service client. Victor Barnouin, Head of AI & Innovation à la tête d'une équipe IA de deux personnes, présente un cadre en quatre étapes, répliqué ensuite avec d'autres équipes :
1. *Shadow* : les agents IA tournent en parallèle des humains et leurs réponses sont comparées ; chaque catégorie est déployée quand la qualité est atteinte.
2. *Standardize* : formaliser les règles métier (146 règles écrites avec le service client).
3. *Augment* et 4. *Automate* : un module IA maison intégré dans Zendesk, en barre latérale pour les agents humains, pour faciliter l'adoption.
Résultats : 41 % des tickets traités par l'IA, 29 % de tickets en moins pour les humains, 70 % des appels américains traités. Enseignements : garder les outils existants mais posséder l'intelligence (couche d'agents au-dessus de Zendesk, HubSpot, Notion, téléphonie et back-office), et faire travailler des flottes d'agents en relais (un bug signalé dans Zendesk devient un ticket, qu'un autre agent traite en proposant une pull request). Le deuxième cas, celui d'Amélie Gouthier (AI Product Builder chez Converteo), part d'un constat : chez un client, un développeur équipé de Cursor fait passer les tickets à tester de 6 à 30 ou 40 par semaine, et la PM devient le goulot ; elle automatise la recette en laissant Claude piloter un navigateur via une extension Chrome. La suite (démarche, quatre vidéos) et le cas Malt sont réservés aux abonnés.

## 4. Citations et noms
**Citations** :
- « Si une équipe ne sait pas expliquer un cas, aucun agent ne le pourra », Victor Barnouin (Dayuse)
- « L'enjeu principal, c'est l'adoption. », Victor Barnouin
- « L'IA devient core business pour toute la boîte. », Victor Barnouin

**Noms cités** :
- *Dayuse* : réservation d'hôtels à la journée, cas détaillé d'automatisation du service client.
- *Victor Barnouin* : Head of AI & Innovation de Dayuse, intervenant.
- *Amélie Gouthier* : AI Product Builder chez Converteo, cas d'automatisation de la recette (lecture partielle).
- *Converteo* : cabinet co-organisateur de l'événement.
- *Malt, Malt Mind* : troisième cas (transformation IA, plateforme agentique, nouveaux rôles), non lu.
- *Zendesk, HubSpot, Notion* : outils existants au-dessus desquels Dayuse place sa couche d'agents.
- *Cursor, Claude, Chromium* : outils du cas Converteo (génération de code côté développeur, pilotage du navigateur pour la recette).
- *Kevin Deniau* : auteur, fondateur de Le Ticket.

## 5. Mots-clés
agents IA, retour d'expérience, build vs buy, adoption IA, goulot d'étranglement, product builder

## Lecture CPO
- **Implications** :
  - Pour automatiser un processus avec des agents, commencer par une phase en parallèle des humains et ouvrir catégorie par catégorie, avec un seuil de qualité explicite.
  - Budgéter la formalisation des règles métier avec l'équipe concernée : c'est le préalable, pas un livrable annexe.
  - Arbitrer « IA native de l'éditeur » contre « couche d'agents maison » au cas par cas : Dayuse annonce un facteur de coût supérieur à dix en faveur du maison, à vérifier sur son propre contexte (maintenance comprise).
  - Quand le développement accélère, la recette côté PM devient le goulot : prévoir son automatisation (cas Converteo).
- **Fiabilité** : compte rendu d'un média produit, d'un événement co-organisé par Converteo (cabinet qui vend des missions de product builder). Chiffres déclarés par Dayuse, sans méthodologie (définition d'un ticket « traité », qualité, coût de maintenance de la solution maison non publiés). Lecture partielle : deux cas sur trois non lus en entier.
- **Maturité** : Tendance émergente : l'automatisation du service client par agents se diffuse, mais les retours chiffrés d'ETI restent rares et déclaratifs.
- **Réutilisation** : présentation client sur la mise en production progressive d'agents (méthode en quatre étapes) ; post LinkedIn « garder ses outils, posséder l'intelligence » ; article OCTO sur le build or buy de la couche agentique, avec Mikrut et Colisto.
