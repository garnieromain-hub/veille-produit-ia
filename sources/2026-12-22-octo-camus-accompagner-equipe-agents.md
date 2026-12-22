# Accompagner une équipe vers l'usage des agents : ce qui évolue et les nouveaux champs à couvrir

**Référence** : Claude Camus, OCTO Talks (blog OCTO), 21 décembre 2026, article de doctrine, https://blog.octo.com/accompagner-une-equipe-vers-lusage-des-agents--ce-qui-evolue-et-les-nouveaux-champs-a-couvrir

**Axe** : Transformation des entreprises (Product management)

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude ; l'article cite Claude Code parmi les outils. Les faits sont repris tels que publiés.

## 1. L'idée clé
Accompagner une équipe vers les agents ne demande pas de nouveaux moyens (coach, ateliers, objectifs, rituels restent les mêmes), mais quatre nouveaux champs : une destination écrite avec une trajectoire agentique, une évolution de l'équipe déduite du mode visé, une porte de vérification avant toute délégation, et les rôles et la mesure traités comme des chantiers à part entière. On vise « un mode d'autonomie tenu plutôt qu'un mode d'autonomie affiché ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche du même auteur [Quand les agents réalisent de plus en plus, comment l'équipe doit-elle évoluer ?](2026-12-05-octo-camus-equipe-agents-garanties.md) (trois modèles d'équipe, quatre garanties, rôles et tailles d'équipe), la fiche [Un agent ou un comité ?](2026-11-13-octo-camus-agent-ou-comite.md) et le discours dominant qui présente l'adoption des agents comme un déploiement d'outils suivi d'une formation.
- **Le passage de la cible à la conduite du changement** : la fiche du 5 décembre décrivait la forme de l'équipe ; celle-ci dit comment l'y amener, avec un build de trois mois par mode (un objectif par mois), une stabilisation d'un à deux mois et une évaluation tous les trois à quatre mois.
- **Une porte de sept critères avant de déléguer** : invariants, périmètre, spécifications, rôles, sécurité, contexte, mesure. Si un critère manque, l'équipe reste au palier actuel. C'est un contrôle d'entrée explicite, là où le discours dominant pousse à monter en autonomie le plus vite possible.
- **Des seuils chiffrés pour décider du point d'entrée** : 80 % d'engagements tenus comme cible, et en dessous de 50 % on traite d'abord la cause en simple assistance, car un fonctionnement fragile accéléré par les agents aggrave ses défauts.
- **Le cadre suit le mode, pas l'inverse** : PDLC (cycle du produit), SDD (spécification versionnée, adaptée à la délégation bornée) et ADLC (cycle des agents eux-mêmes) sont rattachés chacun à un mode ; le mode se choisit d'après l'objectif, l'effort et le risque, pas en gravissant des marches.
- **Deux nouvelles responsabilités en orchestration et une hypothèse sur le coaching** : Agent Workflow Owner et Context Engineer ; et si l'orchestration tient, le delivery pourrait devenir un « non-sujet », ce qui remettrait en question les frameworks à l'échelle (SAFe, LeSS, Nexus) et recentrerait le coach sur la clarification du besoin et des décisions.

## 3. Résumé
L'auteur part de ce que fait un accompagnement d'équipe classique : viser des résultats (efficacité, qualité, sens) et des invariants (qui décide, qui répond, qui vérifie, savoir partagé), avec des moyens connus, quel que soit le cadre (Scrum, cycle en V, flux). Il insiste sur un modèle cible (TOM) écrit avant le premier atelier, sans quoi « on accompagne vers un flou », sur la vérification du fonctionnement réel (au moins 80 % d'engagements tenus, feuille de route à jour, rituels utiles) et sur trois phases : construire (trois mois), stabiliser (un à deux mois, la phase « qu'on est tenté de sauter »), soutenir.

Il rappelle ensuite ce que changent les agents : trois modes (assistance, délégation bornée, orchestration), quatre garanties fixes, des rôles d'abord augmentés puis de nouveaux rôles en orchestration (arbitre des exceptions, FinOps des agents, AgentOps), la skill comme consigne d'équipe versionnée, et une chaîne de delivery en six maillons où le travail humain se concentre aux deux extrémités.

Les conséquences pour l'accompagnement : réutiliser un TOM existant, valider quatre points avant de commencer (modèle compris, paliers écrits, sponsor nommé, rôles nommés), déduire le mode de l'objectif, traiter quatre douleurs (spécifications floues, qualité inégale, tests insuffisants, run qui absorbe l'équipe) en sachant que chaque mode apporte aussi ses difficultés (facture de tokens, « obésité » des consignes). On consolide avant de déléguer, on entre par un POC hors du cœur de métier ou par une équipe qui souffre d'un problème précis, et on franchit la porte des sept critères.

Le dernier chapitre détaille un build de trois mois par mode, avec des cadences indicatives (deux à trois semaines en assistance, une à deux en délégation bornée, une en orchestration), le passage à l'échelle (socle commun, contrats d'interface entre équipes, gouvernance transverse, déploiement par vagues) et le rôle futur du coach d'organisation. Conclusion : les moyens restent, les champs s'élargissent ; écrire le palier actuel et le palier visé, et les faire tenir par un sponsor.

## 4. Citations et noms
**Citations** :
- « Sans modèle cible, on accompagne vers un flou. » (Claude Camus)
- « Une équipe produit des résultats, pas seulement de la production. » (Claude Camus)
- « Quand chacun peut tout faire, tout le monde fait tout, et on ne sait plus qui doit faire quoi. » (Claude Camus)

**Noms cités** :
- *TOM (target operating model)* : modèle cible à écrire avant le premier atelier (valeur et flux, rôles, gouvernance, outils et données, mesure).
- *PDLC, SDD (Spec-Driven Development), ADLC (Agent Development Life Cycle)* : trois cadres rattachés chacun à un mode d'usage des agents.
- *Agent Workflow Owner, Context Engineer* : responsabilités confiées à des membres de l'équipe en orchestration.
- *Spec Steward, référent sécurité, champions* : autres rôles mobilisés selon le mode et le passage à l'échelle.
- *AgentOps, FinOps des agents, arbitre des exceptions* : nouveaux rôles de l'orchestration.
- *Scrum, SAFe, LeSS, Nexus, scrum of scrums* : cadres existants, dont les frameworks à l'échelle seraient à questionner si l'orchestration tient.
- *Kiro, BMAD, GitHub Spec Kit, GitHub Copilot, Claude Code* : outils cités comme supports des pratiques.

## 5. Mots-clés
conduite du changement, agents IA, organisation produit, autonomie des agents, vérification, coaching agile

## Lecture CPO
- **Implications** :
  - Avant de lancer un programme « agents » sur des équipes produit, écrire le palier actuel et le palier visé de chaque équipe, et nommer un sponsor qui les tient.
  - Mesurer d'abord la santé de l'équipe (engagements tenus) : sous 50 %, rester en assistance et traiter la cause.
  - Utiliser la porte des sept critères comme revue de passage avant toute délégation à des agents.
  - Prévoir dans les fiches de poste les responsabilités d'Agent Workflow Owner et de Context Engineer pour les équipes qui visent l'orchestration.
- **Fiabilité** : doctrine d'un consultant OCTO (employeur de Romain), structurée et cohérente avec ses articles précédents ; seuils et durées sont des propositions de praticien, sans données d'enquête ni retour d'expérience chiffré.
- **Maturité** : Tendance émergente : l'accompagnement d'équipes vers les agents commence, mais la méthode proposée n'a pas encore de retours publiés.
- **Réutilisation** : présentation client sur la trajectoire d'adoption des agents (trois modes, porte des sept critères, build de trois mois) ; table ronde sur l'avenir du coaching agile et des frameworks à l'échelle ; post LinkedIn « un mode d'autonomie tenu plutôt qu'affiché ».
