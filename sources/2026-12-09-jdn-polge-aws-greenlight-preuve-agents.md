# Avec Greenlight, AWS a-t-il résolu le plus gros problème des agents IA ?

**Référence** : Benjamin Polge, Journal du Net, 8 décembre 2026, article (prise en main et entretien), https://www.journaldunet.com/intelligence-artificielle/1559947-avec-greenlight-aws-a-t-il-resolu-le-plus-gros-probleme-des-agents-ia/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Le principal frein au passage en production des agents est leur comportement aléatoire, hérité du caractère probabiliste des LLM. AWS Greenlight y répond en traduisant les règles métier en politiques formelles et en bloquant, avant exécution, tout appel d'outil qui les enfreint : la décision repose sur une preuve mathématique, pas sur une probabilité. Pour l'auteur, c'est l'illustration de l'essor de l'IA neurosymbolique.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [AWS re:Invent 2026, la tour de contrôle des agents](2026-12-07-itforbusiness-reinvent-2026-tour-controle-agents.md), qui présentait déjà Greenlight comme un garde-fou déterministe hors du modèle, en une ligne parmi d'autres annonces, et la fiche [Orchestration agentique et DSI](2026-11-20-itsocial-orchestration-agentique-dsi.md) (pile de couches de contrôle des agents).
- **Le mécanisme est expliqué** : des LLM proposent les politiques, un moteur de raisonnement automatisé (SMT, satisfiability modulo theories) cherche une séquence d'appels qui violerait chaque règle et détecte les incohérences ; Lean, langage de preuve, doit suivre. La fiche re:Invent ne disait pas comment la garantie était obtenue.
- **La mise en œuvre est décrite pas à pas** : plugin dans Claude Code, Codex ou Kiro, langage de politiques open source Dogwood, deux politiques IAM générées, commande « govern my agent » qui fait arbitrer les règles floues et produit un rapport des règles retenues et écartées. Le travail de spécification des règles devient une étape outillée, menée depuis l'agent de code.
- **Un mode de déploiement progressif recommandé** : d'abord « log only » (on enregistre ce qui aurait été bloqué), puis « enforce ». C'est une pratique de mise en production, pas seulement une fonctionnalité.
- **Le coût est assumé par AWS** : pas de facturation dédiée en préversion, mais Marvin Theimer reconnaît que le raisonnement formel a un coût en jetons, comparé au CPU de la vérification.

## 3. Résumé
L'article part de l'annonce de Greenlight en préversion à re:Invent : un service qui traduit des règles métier en politiques formelles et bloque toute action d'agent qui les viole, installable comme plugin dans Claude Code, Codex ou Kiro. Marvin Theimer, VP et distinguished engineer chez AWS, explique que les tests ne suffisent plus quand les politiques se complexifient, d'où le recours au raisonnement automatisé. Le principe : des LLM proposent des politiques, la logique mathématique vérifie leur cohérence et contrôle chaque appel d'outil à partir des traces de l'agent ; le cœur technique est un solveur SMT, et Lean doit s'y ajouter. Exemple : un assistant de compagnie aérienne qui ne rebooke qu'un passager sur deux ; la règle « pas d'annulation tant que tous les voyageurs n'ont pas de billet confirmé » bloque l'annulation. Le journaliste décrit ensuite l'installation : agents sur Amazon Bedrock AgentCore Gateway ou Strands Box (bac à sable open source), script d'installation, Dogwood CLI, deux politiques IAM (en évitant un rôle administrateur), puis « govern my agent » qui guide le choix de l'agent, des sources documentaires et des règles ambiguës. AWS conseille de commencer en « log only » avant « enforce ». Le produit n'est pas facturé en préversion, seules les ressources cloud le sont ; la préversion sert à comprendre les usages. Conclusion : l'outil est très pertinent tant il reste difficile de déployer un agent fiable et traçable, et il illustre l'IA neurosymbolique, où le LLM traduit le langage naturel en logique et le moteur formel apporte la preuve.

## 4. Citations et noms
**Citations** :
- « Notre seul espoir, c'est le raisonnement automatisé », Marvin Theimer (AWS)
- La décision de bloquer repose sur une preuve, non sur une probabilité, Benjamin Polge (paraphrase)

**Noms cités** :
- *Marvin Theimer* : VP et distinguished engineer chez AWS, porte-parole du produit.
- *AWS Greenlight* : service de vérification formelle des actions d'agents, en préversion.
- *SMT (satisfiability modulo theories), Lean* : techniques de raisonnement automatisé et langage de preuve utilisés ou prévus.
- *Dogwood* : langage open source dans lequel sont écrites les politiques.
- *Amazon Bedrock AgentCore Gateway, Strands Box* : environnements d'exécution des agents compatibles.
- *Claude Code, Codex, Kiro* : agents de code dans lesquels s'installe le plugin.
- *IA neurosymbolique* : courant qui combine LLM et logique formelle, cadre d'interprétation de l'auteur.

## 5. Mots-clés
agents IA, gouvernance IA, garde-fous, fiabilité, vérification, mise en production

## Lecture CPO
- **Implications** :
  - Pour un produit agentique, les règles métier (ce que l'agent ne doit jamais faire) deviennent un livrable produit à part entière, à écrire, arbitrer et versionner comme des critères d'acceptation : c'est le PM qui détient ce savoir.
  - Adopter la séquence « observer puis bloquer » (log only, puis enforce) comme rituel de mise en production d'un agent.
  - Distinguer dans les arbitrages ce qui relève de règles prouvables (annulation, paiement, accès) et ce qui relève d'évaluations probabilistes (ton, pertinence) : les deux outils sont complémentaires.
  - Intégrer le coût de vérification (jetons) au coût par tâche de l'agent.
- **Fiabilité** : article de prise en main d'un journaliste spécialisé, appuyé sur un porte-parole d'AWS ; aucun chiffre d'efficacité ni retour client, produit en préversion. La conclusion favorable est celle du journaliste.
- **Maturité** : Signal faible : un seul éditeur, en préversion, sans retour d'usage ; l'idée de garde-fous déterministes hors du modèle progresse cependant chez les hyperscalers.
- **Réutilisation** : post LinkedIn « vos règles métier sont la nouvelle spec de l'agent » ; présentation client sur la mise en production des agents (log only puis enforce), avec la fiche re:Invent ; table ronde sur la confiance dans les agents.
