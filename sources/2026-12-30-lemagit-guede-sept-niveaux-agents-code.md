# Développer avec des agents d'IA : sept niveaux de maturité

**Référence** : David Guede (Partner Data & IA, Converteo), LeMagIT, 29 décembre 2026, chronique (rubrique Conseil, collaboration éditoriale non rémunérée), https://www.lemagit.fr/conseil/Developper-avec-des-agents-dIA-sept-niveaux-de-maturite

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
On ne passe pas d'un assistant qui suggère du code à des agents qui livrent seuls d'un seul bond : il y a sept niveaux, de 0 à 6, et chacun se franchit en remplaçant une relecture humaine par un contrôle automatique ou une règle écrite. Plus l'équipe monte, plus le travail humain se déplace de « faire » vers « cadrer, décider et contrôler ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Pimp my harness](2026-12-29-octo-pimp-my-harness-agents-md-skills-hooks.md) (boucle « erreur → garde-fou » pour un agent), la fiche [Quatre niveaux d'autonomie de l'IA](2026-11-19-mtp-quatre-niveaux-autonomie-ia.md) (niveaux d'autonomie côté produit, pas côté équipe de développement) et la fiche [LeadDev, revue de code par les agents](2026-11-25-venturebeat-leaddev-revue-code-agents.md) (près de la moitié des agents relisent leur propre code).
- **Une échelle de maturité pour l'équipe, pas pour l'outil** : les fiches précédentes décrivaient un harnais ou un niveau d'autonomie du produit ; ici, chaque niveau a un signal observable qui dit quand on est prêt à passer au suivant (la même erreur corrigée deux fois, des tests qui ne couvrent que le cas prévu, deux fonctions presque identiques…).
- **La règle « le modèle qui teste n'est pas celui qui écrit »** (niveau 2) : réponse directe au constat LeadDev, avec un mécanisme simple.
- **Le « mur de l'équipe » (niveau 4)** : au-delà d'un développeur, ajouter des personnes n'accélère plus, parce que la spécification devient le facteur limitant ; doublons et code mort se multiplient (deux formulaires d'import identiques à 95 %). C'est le passage de l'individu à l'équipe que la fiche Pimp my harness ne traitait pas.
- **Un ordre de grandeur pour le cadre gouverné (niveau 5)** : environ un an de préparation pour une grande DSI, avec trois mécanismes (skills partagés, interdits tenus par des contrôles, revue par un second modèle avec validation humaine sur déclencheur).

## 3. Résumé
L'auteur déroule sept niveaux, chacun avec son signal de passage.
1. **Niveau 0, tout relire** : l'assistant suggère ligne à ligne, le développeur relit tout ; gain modeste. Signal : la même erreur corrigée deux fois, qui doit devenir un test ou une règle.
2. **Niveau 1, relire moins** : la relecture devient sélective, à condition que chaque relecture abandonnée soit remplacée par un contrôle automatique (formatage, analyse statique, typage, tests).
3. **Niveau 2, générer sans relire** : l'agent produit une fonctionnalité entière, mais ses tests partagent sa mauvaise interprétation. Règle : le modèle qui teste ne doit pas être celui qui a écrit. Signal : des tests qui ne couvrent que le cas prévu.
4. **Niveau 3, spécifier d'abord** : l'intention est posée avant le code, avec des critères d'acceptation et des tests écrits en amont, qui doivent d'abord échouer. Signal d'alerte : un collègue ne trouve l'intention que dans la conversation avec l'agent.
5. **Niveau 4, le mur de l'équipe** : doublons et code mort se multiplient, ajouter des développeurs n'accélère plus, la spécification devient le goulot (exemple de deux formulaires d'import identiques à 95 %).
6. **Niveau 5, le cadre gouverné** : des règles écrites une fois, avec un propriétaire, vérifiées par des systèmes ; trois mécanismes (skills partagés, interdits tenus par des contrôles, PR relue par un second modèle avec validation humaine sur déclencheur) ; environ un an de préparation pour une grande DSI. Signal : la part des PR qui appellent un humain reste basse et stable.
7. **Niveau 6, des agents qui se passent la main** : plan, construction, relecture et correction s'enchaînent entre agents ; l'humain valide l'intention, le résultat et quelques portes. Signal : un relais qui échoue deux fois pour la même raison.

L'auteur conclut que le métier se déplace de « faire » vers « cadrer, décider et contrôler », et annonce une chronique sur la conduite du changement à l'échelle d'une organisation.

## 4. Citations et noms
**Citations** :
- Les agents « ne décident jamais », David Guede (niveau 6)
- Le métier passe de « faire » à « cadrer, décider et contrôler », David Guede

**Noms cités** :
- *David Guede* : Partner Data & IA chez Converteo, auteur de la chronique.
- *Converteo* : cabinet de conseil de l'auteur, déjà positionné sur le « product builder ».
- *LeMagIT (TechTarget)* : média qui publie la chronique.
- *Skills partagés* : instructions réutilisables par les agents, l'un des trois mécanismes du niveau 5.

## 5. Mots-clés
agents IA, harnais agentique, gouvernance des agents, qualité, vérification, autonomie des agents

## Lecture CPO
- **Implications** :
  - Pour situer une équipe : utiliser les signaux de passage comme diagnostic rapide (où en est-on, qu'est-ce qui bloque le niveau suivant ?).
  - Pour les PM et PO : à partir du niveau 3, la spécification (intention, critères d'acceptation, tests écrits avant) devient le facteur limitant ; c'est une compétence produit autant que technique.
  - Pour une DSI : prévoir environ un an pour un cadre gouverné (niveau 5), avec des règles qui ont un propriétaire.
  - Séparer le modèle qui écrit du modèle qui teste ou relit : une règle simple à imposer dès maintenant.
- **Fiabilité** : chronique d'un associé de cabinet de conseil qui vend l'accompagnement à ce type de démarche. Grille tirée de l'expérience de l'auteur, sans données ni retour d'expérience client nommé ; l'estimation d'un an n'est pas étayée.
- **Maturité** : Tendance émergente : les pratiques décrites (contrôles automatiques, spécification d'abord, revue par un second modèle) se retrouvent dans d'autres sources, mais les niveaux 5 et 6 restent rares en entreprise.
- **Réutilisation** : article OCTO sur la maturité des équipes de développement avec agents, à croiser avec la boucle « erreur → garde-fou » de Pimp my harness ; présentation client (diagnostic de niveau) ; post LinkedIn sur le « mur de l'équipe » : quand ajouter des développeurs n'accélère plus.
