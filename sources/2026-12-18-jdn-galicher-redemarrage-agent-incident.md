# IA agentique : qui peut autoriser le redémarrage après un incident ?

**Référence** : Jacky Galicher (associé, Jgconsultants), Journal du Net, 17 décembre 2026, chronique, https://www.journaldunet.com/intelligence-artificielle/1560471-ia-agentique-qui-peut-autoriser-le-redemarrage-apres-un-incident/

**Axe** : Transformation des entreprises

## 1. L'idée clé
Suspendre un agent d'IA ne prouve ni le retrait de ses droits ni la maîtrise de ses effets. Le moment critique de la gouvernance n'est pas l'arrêt mais la décision de reprise, qui doit être documentée comme une preuve et rester entre les mains de l'organisation, pas du seul fournisseur.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Hubert, gouverner l'autonomie des agents](2026-12-16-jdn-hubert-gouverner-autonomie-agents.md) (mandat opérationnel révocable, arrêt et réversibilité), la fiche [Harnais d'IA pour gouverner les agents](2026-12-15-informatiquenews-harnais-gouverner-agents.md) (identité, privilèges, révocation) et la fiche du même auteur sur [la réversibilité dans le secteur public](2026-12-14-alliancy-galicher-reversibilite-secteur-public.md) (« un exercice de sortie réussi en est la preuve »).
- **Le redémarrage comme angle mort** : les fiches précédentes s'arrêtaient à la capacité de couper un agent. Ici, l'incident n'est pas clos à l'arrêt : l'agent a pu créer des tâches différées, déléguer une partie de son mandat ou garder plusieurs identités et jetons, que la console de révocation ne montre pas.
- **Un brouillon IETF qui formalise la preuve de reprise** : *Restoration Evidence Records for AI Agent Incident Response* (2 novembre 2026) propose cinq catégories d'enregistrements, dont les limites où la révocation n'a pas pu être démontrée. L'auteur précise que ce n'est ni une norme adoptée ni une obligation.
- **Trois niveaux de maîtrise** : déclaré (engagements du fournisseur), mobilisable (capacité réelle d'interrompre et révoquer en mode dégradé), vérifié (exercice daté avec preuves conservées). C'est la même logique que sa chronique sur la réversibilité, appliquée aux agents.
- **Cinq questions réutilisables en appel d'offres** : pour écrire des clauses d'imputabilité et de révocabilité, et éviter que seul le fournisseur puisse diagnostiquer ou autoriser le retour en production.

## 3. Résumé
L'auteur part d'un scénario : un agent qui traite des demandes et déclenche des opérations dans plusieurs applications se comporte de façon anormale ; on suspend ses accès, mais le métier pousse à le remettre vite en service. Il montre que l'arrêt contient le problème sans prouver que ses effets sont maîtrisés : instructions transmises, tâches différées, délégations, identités et jetons multiples échappent à une révocation faite dans une console. La reprise mobilise métier, DSI, sécurité et fournisseur, chacun ne détenant qu'une partie de l'information. Il présente alors le brouillon IETF *Restoration Evidence Records*, qui fait de la remise en service un objet de preuve en cinq catégories (autorisation de l'action de réponse, vérification de la portée des révocations, décision de remise en service, attribution de l'autorité entre organisations, limites non démontrées), dans le sillage du document *AIMS* du groupe WIMSE de l'IETF, qui pose notamment que le modèle de langage ne doit pas accéder aux identifiants de l'agent. Il reprend son « Indice de Capital de Maîtrise » (déclaré, mobilisable, vérifié), puis propose cinq questions avant tout redémarrage : qui a autorité pour arrêter et reprendre, quelles identités et délégations existent, comment les révocations se propagent, la correction a-t-elle été testée sur le scénario de l'incident, les preuves et risques résiduels sont-ils conservés et exportables. Il met en garde contre la dépendance : si seul le fournisseur peut révoquer ou autoriser la reprise, l'organisation perd sa souveraineté opérationnelle. Conclusion : la gouvernance d'un agent se vérifie au moment où quelqu'un décide qu'il peut reprendre.

## 4. Citations et noms
**Citations** :
- « Suspendre un agent d'IA ne prouve ni le retrait de ses droits ni la maîtrise de ses effets », Jacky Galicher.
- « La gouvernance d'un agent ne s'achève pas lorsqu'il est arrêté », Jacky Galicher.
- « Le modèle de langage ne doit pas avoir accès aux identifiants de l'agent », principe repris par Jacky Galicher du document AIMS.

**Noms cités** :
- *Jacky Galicher* : auteur, associé de Jgconsultants, ancien DSI d'académies (voir sa fiche précédente).
- *Restoration Evidence Records for AI Agent Incident Response* : brouillon IETF du 2 novembre 2026, cinq catégories d'enregistrements pour documenter la reprise.
- *IETF, groupe WIMSE, AIMS (AI Identity Management System, draft-ietf-wimse-aims-01)* : travaux de normalisation sur l'identité des agents.
- *Indice de Capital de Maîtrise* : grille en trois niveaux (déclaré, mobilisable, vérifié) utilisée par l'auteur.

## 5. Mots-clés
gouvernance des agents, identité des agents, autonomie des agents, réversibilité, gestion des incidents, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Pour un produit agentique, prévoir dès la conception une procédure de reprise après incident : inventaire des délégations et tâches différées, propagation des révocations, preuves exportables. C'est une exigence produit, pas seulement d'exploitation.
  - Nommer qui a l'autorité de redémarrer un agent, et avec quel test préalable, avant le premier incident.
  - Côté achats, intégrer les cinq questions dans les appels d'offres d'agents pour ne pas dépendre du fournisseur pour le diagnostic et la reprise.
- **Fiabilité** : chronique d'un consultant (intérêt commercial à promouvoir sa grille de maîtrise), mais appuyée sur des documents IETF publics, présentés honnêtement comme des brouillons. Aucun chiffre ni cas réel.
- **Maturité** : Signal faible : la reprise après incident d'agent n'existe encore qu'à l'état de brouillon de normalisation et de grille de consultant.
- **Réutilisation** : table ronde gouvernance des agents avec les fiches Hubert et Harnais ; checklist « avant de redémarrer un agent » dans une présentation client DSI ; thème « l'agent comme produit » (le cycle de vie d'un agent inclut l'incident et la reprise).
