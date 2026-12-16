# IA en entreprise : pourquoi un processus automatisé ne doit pas nécessairement devenir un agent IA

**Référence** : Sami Couqui (Cs consulting), Journal du Net, 15 décembre 2026, chronique, https://www.journaldunet.com/intelligence-artificielle/1560429-ia-en-entreprise-pourquoi-un-processus-automatise-ne-doit-pas-necessairement-devenir-un-agent-ia/

**Axe** : Transformation des entreprises (Portefeuille numérique)

## 1. L'idée clé
Un processus fondé sur des règles stables relève de l'automatisation classique, moins chère et plus facile à déboguer ; l'agent ne se justifie que face à des demandes ambiguës et multi-sources. Pour une PME, la meilleure architecture est souvent hybride (l'IA lit, les règles contrôlent, l'humain traite les anomalies), et le choix doit se faire sur des critères économiques mesurés, pas sur l'effet de mode.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Benhamou, l'IA automatise des étapes](2026-12-10-jdn-benhamou-ia-automatise-etapes.md) (classer chaque étape en machine, validation ou humain), la fiche [Savariello, trois chantiers IA pour les PME](2026-12-11-jdn-savariello-ia-pme-trois-chantiers.md) et le discours dominant qui fait de l'agent la cible par défaut de toute automatisation.
- **Un arbre de décision par type de tâche** : règles stables pour l'automatisation, ambiguïté et contexte dispersé pour l'agent, hybride entre les deux. Benhamou découpait les processus en étapes ; Couqui choisit la technologie par étape, avec trois exemples concrets (commandes, demande commerciale, factures fournisseurs).
- **Cinq critères économiques avant d'investir** : temps hebdomadaire réellement passé, fréquence et conséquences des erreurs, part automatisable de façon fiable, coût de fonctionnement et de maintenance, temps de supervision résiduel. Utile pour un arbitrage de portefeuille, mais sans chiffres.
- **Sinon, redite** : distinguer préparer et envoyer (validation humaine sur l'action engageante) et partir de l'observation du travail réel sont déjà présents dans les fiches précédentes.

## 3. Résumé
L'auteur constate que la place prise par les agents fait passer l'automatisation classique pour dépassée, alors qu'une entreprise peut améliorer ses opérations sans mettre de l'IA partout. Premier exemple : le traitement des commandes dans une PME (stock, facture, CRM, comptabilité) suit des règles précises ; une automatisation classique suffit, maîtrise mieux les coûts et facilite la recherche d'erreurs, l'IA pouvant seulement intervenir en amont pour lire un e-mail ou un document au format variable. Deuxième exemple : une demande commerciale imprécise, multi-besoins, avec pièce jointe et historique ; là, un agent peut analyser, consulter le CRM, chercher les manques et préparer une réponse, à condition de borner ses droits (préparer un devis oui, l'envoyer sous validation commerciale), surtout s'il touche des données sensibles ou des décisions financières. Troisième exemple, présenté comme le plus intéressant pour les PME : les factures fournisseurs, où un modèle extrait les informations, des règles contrôlent montants, doublons et rapprochement avec les commandes, et les anomalies vont à un collaborateur ; cette architecture évolue sans tout refaire à chaque changement de modèle. L'auteur rappelle ensuite que le prix du modèle n'est qu'une part du coût (développement, intégrations, maintenance, supervision) et propose cinq critères pour comparer les solutions sur une base économique, en insistant sur la mesure de la charge initiale. Il conclut par un retour aux fondamentaux : observer où les équipes perdent du temps, ressaisissent, attendent des données, et ne retenir que des solutions utilisées et mesurables.

## 4. Citations et noms
**Citations** :
- « Il n'est pas nécessaire de confier l'intégralité du processus à un agent », Sami Couqui
- Le dirigeant doit d'abord se demander « quels problèmes leur utilisation permettrait de résoudre », Sami Couqui

**Noms cités** :
- *Sami Couqui (Cs consulting)* : chroniqueur, cabinet de conseil.
- *Système hybride* : combinaison extraction par IA, contrôles par règles et traitement humain des anomalies.

## 5. Mots-clés
agents IA, automatisation, pme, roi de l'ia, supervision humaine, arbitrage

## Lecture CPO
- **Implications** :
  - Dans l'instruction des initiatives, ajouter une question systématique « règles, agent ou hybride ? » par étape, avant de chiffrer.
  - Reprendre les cinq critères comme grille minimale de business case pour une automatisation, en exigeant la mesure de la charge actuelle comme ligne de base.
  - Privilégier les architectures hybrides découplées du modèle : elles réduisent le coût de changement de fournisseur.
- **Fiabilité** : chronique d'un consultant, sans chiffres ni cas client nommé ; exemples génériques mais réalistes. Intérêt du cabinet à vendre du cadrage plutôt que de la technologie.
- **Maturité** : Pratique établie : la combinaison règles plus IA et le cadrage économique sont du bon sens d'architecture, réaffirmé face à l'engouement agentique.
- **Réutilisation** : présentation client PME ou ETI « tout ne doit pas devenir un agent », avec les trois exemples ; post LinkedIn court sur l'agent comme exception et non comme défaut ; complément à la fiche Benhamou dans une note sur le découpage des processus.
