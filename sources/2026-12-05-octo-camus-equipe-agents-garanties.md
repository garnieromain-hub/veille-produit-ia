# Quand les agents réalisent de plus en plus, comment l'équipe doit-elle évoluer ?

**Référence** : Claude Camus, OCTO Talks (blog OCTO), 3 décembre 2026, article de doctrine, https://blog.octo.com/quand-les-agents-realisent-de-plus-en-plus-comment-lequipe-doit-elle-evoluer

**Axe** : Product management (Transformation des entreprises)

## 1. L'idée clé
Plus une équipe délègue aux agents, plus sa forme doit changer, mais quatre garanties restent fixes : les décisions sont tracées, une personne répond de chaque résultat, la vérification est indépendante de celui qui produit, et le savoir ne tient pas à une seule personne. On choisit son modèle d'équipe sur ce qu'on sait prouver, et jamais en dessous de deux personnes par flux.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche du même auteur [Un agent ou un comité ?](2026-11-13-octo-camus-agent-ou-comite.md) (l'accord entre agents n'est pas une preuve ; il faut un relecteur neuf), la fiche [Pizza team au régime](2026-11-30-itforbusiness-pizza-team-regime.md) (des équipes plus petites) et le discours dominant qui annonce des équipes d'une personne pilotant des agents.
- **Trois modèles d'équipe distincts de la capacité technique** : assistance (l'humain valide tout), délégation bornée (l'agent fait des tâches aux frontières fixées, un responsable nommé), orchestration (l'humain traite les exceptions). Lancer dix agents en parallèle est une capacité, pas un modèle d'équipe.
- **Des rôles nommés, surtout augmentés** : préparateur de tâche (PO ou business analyst), contrôleur de preuve indépendant, responsable de délégation ; en orchestration, arbitre des exceptions, AgentOps et FinOps des agents (coût par résultat accepté).
- **Des tailles d'équipe proposées** : dix au plus en assistance, quatre à sept en délégation bornée, trois à cinq par flux en orchestration, avec un plancher de deux. Ce sont des estimations de l'auteur, sans enquête, mais elles donnent un ordre de grandeur rare dans le débat.
- **Des indicateurs de pilotage** : part des tâches déléguées avec un nom humain, part des résultats vérifiés indépendamment, résultats repris après acceptation, coût par résultat accepté.

## 3. Résumé
L'auteur définit l'agent (programme qui exécute des tâches sans qu'on lui dicte chaque étape) et la skill (savoir-faire écrit mis à disposition d'agents et de personnes), puis rappelle que l'usage est passé de l'aide ponctuelle à l'exécution de tâches entières, puis à leur enchaînement. Les questions d'équipe d'avant restent valables, mais leurs réponses supposaient qu'une personne voie chaque production. Il pose un invariant (l'équipe est jugée sur des résultats, pas sur sa production, qui ne coûte presque plus rien) et quatre garanties : orienter, répartir, maîtriser, durer. Les règles et droits des agents se programment, mais une vérification indépendante et un savoir partagé demandent une deuxième personne : c'est là que l'autonomie bute. Les skills accélèrent chaque rôle mais propagent leurs erreurs à la vitesse de l'agent, d'où un propriétaire et une version pour chacune. Produire devient bon marché alors que vérifier et décider ne baissent pas au même rythme : le goulot passe au contrôle et à l'arbitrage. Viennent ensuite les trois modèles d'équipe, les rôles par modèle, le rôle des managers (peu d'indicateurs) et des coachs (du backlog à la tâche délégable, de « terminé » à la preuve). L'auteur décrit la trajectoire d'une équipe produit de six rôles et précise que ce n'est pas un plan de réduction d'effectifs : la baisse de taille se fait par réorientation et départs naturels. Il conclut que monter en autonomie suppose d'abord des personnes capables de contrôler. L'article signale avoir été corédigé avec des agents et relu par l'auteur.

## 4. Citations et noms
**Citations** :
- « Un agent ne répond pas de ses actes : il n'a ni réputation ni compte à rendre. » (Claude Camus)
- « Monter en autonomie suppose d'abord des personnes capables de contrôler ; les agents supplémentaires viennent ensuite. » (Claude Camus)

**Noms cités** :
- *Scrum Guide* : référence pour la taille d'équipe en mode assistance.
- *AgentOps* : exploitation des agents (traces, dérive), proche du SRE.
- *FinOps des agents* : suivi du coût rapporté aux résultats acceptés.

## 5. Mots-clés
organisation produit, agents IA, vérification, rôle du PM, compétences, autonomie des agents

## Lecture CPO
- **Implications** :
  - Avant d'augmenter l'autonomie des agents, vérifier que chaque flux a un responsable nommé et un contrôleur indépendant.
  - Le PO devient « préparateur de tâche » : écrire ce qu'on délègue, avec des critères de preuve.
  - Ajouter au pilotage d'équipe le coût par résultat accepté et le taux de reprise après acceptation.
- **Fiabilité** : doctrine d'un consultant OCTO (employeur de Romain), cohérente et argumentée, sans données d'enquête : les tailles d'équipe sont des propositions. Article corédigé avec des agents, signalé par l'auteur.
- **Maturité** : Tendance émergente : la question est partout, les modèles proposés ne sont pas encore éprouvés.
- **Réutilisation** : grille des trois modèles et des quatre garanties pour un atelier client sur l'organisation produit ; post LinkedIn sur « deux personnes par flux, minimum ».
