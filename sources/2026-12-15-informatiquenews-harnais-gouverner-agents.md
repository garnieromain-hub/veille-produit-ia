# Harnais d'IA : la nouvelle brique logicielle pour sécuriser et gouverner les agents IA

**Référence** : Louis Derouet, InformatiqueNews, 14 décembre 2026, analyse, https://www.informatiquenews.fr/harnais-agent-ia-securiser-gouverner-agents-290056

**Axe** : IA appliquée au produit (Investissement tech)

## 1. L'idée clé
Un agent d'IA, c'est un modèle plus un harnais : outils, mémoire, permissions, contrôle et mesure. Le modèle ne peut pas être le seul garde-fou ; les règles doivent être appliquées techniquement dans le harnais (identité, privilèges, journalisation, révocation), et la dépendance fournisseur risque de glisser du modèle vers toute l'infrastructure agentique.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Le harnais, l'angle mort de la souveraineté de l'IA](2026-11-26-jdn-clair-harnais-souverainete-ia.md) (le harnais comme lieu de la dépendance), la fiche [Le Ticket, c'est quoi un harnais en IA ?](2026-12-05-le-ticket-harnais-ia-definition.md) (définition pédagogique) et la fiche [Filev sur les permissions d'agents](2026-12-11-cio-filev-permissions-agents.md) (garde-fous dans le code du harnais).
- **Des chiffres sur l'écart de gouvernance** (enquête Gravitee, 900 responsables tech aux États-Unis et au Royaume-Uni) : 52 % ont constaté ou suspecté un incident lié à un agent dans l'année, 17 % donnent une identité propre à chaque agent, 9,5 % ont un responsable désigné du comportement des agents, 6 % savent révoquer tous les accès d'un agent en moins d'une heure. Les fiches précédentes argumentaient ; celle-ci mesure, avec une source intéressée.
- **Harnais et framework distingués** : le framework fournit les briques ; le harnais est le dispositif opérationnel propre à l'entreprise, avec ses accès et contraintes. Clarification que Le Ticket n'apportait pas.
- **Le harnais pèse sur la performance mesurée** : LangChain passe de 52,8 % à 66,5 % sur Terminal-Bench 2.0 en ne modifiant que le harnais.
- **Une tension avec Filev** : l'article traite l'agent comme un nouveau collaborateur (identité, habilitations, responsable), alors que Filev juge l'identité propre par agent intenable pour un agent généraliste et préfère l'héritage des permissions de l'utilisateur.

## 3. Résumé
L'article définit le harnais comme tout ce qui entoure le modèle d'un agent (outils, mémoire, permissions, contrôle, mesure) et reprend la formule « agent = modèle + harnais » de Vivek Trivedy (LangChain, mars 2026). Il le distingue du framework : l'un fournit les briques, l'autre est le dispositif opérationnel de l'entreprise. Il rassemble ensuite des retours de développeurs : Mitchell Hashimoto, Anthropic sur les agents de longue durée, OpenAI et son logiciel interne d'environ un million de lignes généré par Codex, LangChain et son gain sur Terminal-Bench 2.0 obtenu par le seul harnais. Vient la sécurité : le modèle ne doit pas être le seul garde-fou, les règles doivent être imposées techniquement (gestion des identités, moindre privilège, journalisation, révocation), en s'appuyant sur l'Australian Signals Directorate et l'OWASP. L'enquête Gravitee (collecte du 8 au 19 octobre 2026, datée de « novembre » dans le corps du texte) chiffre l'écart : 29 % définissent le périmètre d'accès avant production, 23 % des agents tournent en moyenne sans supervision humaine, 6 % peuvent révoquer leurs accès en moins d'une heure. Côté gouvernance, l'article compare les agents à de nouveaux collaborateurs, avec identité, habilitations et responsable, en citant Raghu Valipireddy (RSSI d'Axos) dans CIO.com. Il conclut sur la dépendance, qui pourrait se déplacer du modèle vers toute l'infrastructure agentique : l'enjeu est de maîtriser des règles communes plutôt que de chercher un harnais universel.

## 4. Citations et noms
**Citations** :
- « agent d'IA = modèle + harnais » (formule attribuée à Vivek Trivedy, LangChain)

**Noms cités** :
- *Vivek Trivedy (LangChain)* : auteur de la formule « modèle + harnais ».
- *LangChain* : gain de 52,8 % à 66,5 % sur Terminal-Bench 2.0 par le seul harnais.
- *Mitchell Hashimoto* : développeur, retour d'expérience sur le harnais.
- *Anthropic, OpenAI (Codex)* : retours sur les agents longs et sur un logiciel interne d'environ un million de lignes généré par agent.
- *Gravitee* : éditeur de solutions de gouvernance, auteur de l'enquête (intérêt commercial signalé par l'article).
- *Australian Signals Directorate, OWASP* : références de sécurité sur les agents.
- *Raghu Valipireddy (Axos)* : RSSI cité dans CIO.com, agents vus comme des collaborateurs.
- *GAO* : rapport sur les risques liés aux harnais.

## 5. Mots-clés
harnais agentique, gouvernance des agents, identité des agents, sécurité, dépendance fournisseur, agents IA

## Lecture CPO
- **Implications** :
  - Traiter le harnais comme un produit à part entière (propriétaire, roadmap, evals), distinct du choix de modèle.
  - Avant toute mise en production d'agent : périmètre d'accès défini, responsable nommé, révocation testée. Les chiffres Gravitee montrent que c'est rare.
  - Trancher explicitement entre identité propre par agent et héritage des permissions de l'utilisateur (voir Filev) : c'est une décision d'architecture, pas un détail.
  - Côté achats, la dépendance se joue sur la plateforme agentique entière : en tenir compte dans les contrats.
- **Fiabilité** : média IT professionnel, analyse bien sourcée (éditeurs, agences de sécurité, presse) ; chiffres clés issus d'un éditeur qui vend de la gouvernance, incohérence de date sur l'enquête relevée.
- **Maturité** : Tendance émergente : le vocabulaire du harnais s'installe et les pratiques de gouvernance restent minoritaires selon les chiffres cités.
- **Réutilisation** : présentation client sur la gouvernance des agents (les six chiffres Gravitee, avec réserve sur la source) ; article OCTO « l'agent comme produit » sur le harnais comme actif ; post LinkedIn « 6 % savent couper un agent en moins d'une heure ».
