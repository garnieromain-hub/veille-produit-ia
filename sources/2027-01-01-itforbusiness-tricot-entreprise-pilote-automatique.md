# L'entreprise en pilote automatique

**Référence** : Christophe Tricot (cofondateur et CEO de La Forge), tribune publiée par Laurent Delattre, IT for Business, 31 décembre 2026, tribune, https://www.itforbusiness.fr/agents-ia-entreprise-pilote-automatique-111629

**Axe** : Transformation des entreprises (IA appliquée au produit)

**Avertissement** : l'auteur dirige La Forge, une entreprise qui vend des solutions d'IA. Sa tribune défend un modèle où l'humain reste au centre, ce qui est aussi son positionnement commercial.

## 1. L'idée clé
La promesse d'une entreprise « qui se conduit seule » (self-driving company) est une impasse : une activité entièrement confiée aux agents est facile à copier et ne produit que de la commodité, négociée sur le prix et le délai. La valeur durable vient des savoir-faire que les humains créent avec la machine. Il faut donc régler, activité par activité et de façon réversible, la part confiée aux agents, et construire une architecture qui permette de reprendre la main.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Quel usage de l'IA renforce la confiance au sein d'une équipe ?](2026-12-25-maddyness-tricot-ia-confiance-equipes.md) du même auteur (transmission des savoirs entre seniors et juniors), la fiche [Adjedj, jusqu'où déléguer sans perdre la maîtrise de son SI](2026-12-22-informatiquenews-adjedj-deleguer-agents-maitrise.md) et la fiche [Ketty Zakariasy, « l'avantage des API, c'est qu'elles ne vont pas mentir »](2026-12-28-itforbusiness-zakariasy-api-metier-agents.md). Discours dominant des éditeurs : les agents exécutent, les humains fixent le cap.
- **Un argument stratégique contre l'entreprise sans salarié** : ce n'est pas le risque qui est mis en avant, mais la concurrence. Une offre générée à partir d'une phrase se copie aussi vite, et seul celui qui produit des savoir-faire plus vite qu'ils ne se banalisent garde un avantage. Confier les cas nouveaux aux agents coupe ce cycle d'apprentissage.
- **Un curseur en quatre postures** : augmenter, piloter, substituer, entraîner. Le « pilote automatique » n'est que la posture « piloter » ; le geste singulier relève de l'augmentation ou de l'entraînement, le travail répétitif et documenté peut être substitué. Plus fin que l'opposition habituelle entre « humain dans la boucle » et autonomie.
- **La réversibilité comme principe de conception** : une tâche gardée par l'humain peut passer à l'agent à la génération de modèles suivante, et il faut pouvoir revenir en arrière si un agent dérape. La fiche précédente de l'auteur portait sur l'équipe ; celle-ci porte sur l'architecture.
- **Trois règles d'architecture** : le métier écrit en un seul endroit qui appartient à l'entreprise, une seule porte d'entrée par fonction (API ou serveur MCP, jamais un branchement direct sur la base de l'ERP), des agents et des modèles remplaçables. Rejoint la thèse API de la fiche Zakariasy, avec la formule de Decathlon « platformize before you agentize ».

## 3. Résumé
Tricot part de l'analogie du pilote automatique : les éditeurs d'agents promettent que la direction fixe le cap et que les agents exécutent, certains annonçant des sociétés sans salarié. Replit définit ce modèle (les personnes fixent les objectifs et restent responsables) et prédit que toutes les entreprises du Fortune 500 fonctionneront ainsi fin 2030. Polsia et NanoCorp vont plus loin avec des entreprises « tenues par des agents » : le fondateur de Polsia revendique près de 10 M$ de revenus récurrents avec une seule personne, chiffre invérifiable, et une utilisatrice évoque environ 80 % d'autonomie. L'auteur rapproche ces promesses de la voiture autonome : selon une enquête du New York Times, Cruise mobilisait 1,5 personne par véhicule à distance, intervenait tous les 2 à 5 km, et rien ne permettait à un policier ou un pompier de reprendre la main. Il attaque ensuite le modèle économique : une offre décrite par des prompts se copie facilement (argument repris d'Habib Guergachi), Yves Caseau arrive à la même conclusion dans son livre sur la réindustrialisation par l'IA, et sans humain l'entreprise ne produit que de la commodité. D'où sa proposition d'un curseur en quatre postures, réglé activité par activité, en s'appuyant sur la « marge de variation » d'un dispositif technique (Gregory Chatonsky, reprenant Canguilhem). Ce réglage doit rester réversible dans les deux sens. La tribune se termine sur trois règles d'architecture qui rendent ce réglage possible, illustrées par la formule du directeur technique de Decathlon.

## 4. Citations et noms
**Citations** :
- « Sans humain, une entreprise produit de la commodité, où seuls le prix et le délai se négocient. » (Christophe Tricot)
- « Platformize before you agentize » (directeur technique de Decathlon, cité par Christophe Tricot ; « construire la plateforme avant d'ajouter des agents »)

**Noms cités** :
- *Christophe Tricot* : cofondateur et CEO de La Forge, auteur de la tribune.
- *La Forge* : entreprise de l'auteur, qui vend des solutions d'IA.
- *Replit* : éditeur qui définit la « self-driving company » et prédit sa généralisation au Fortune 500 d'ici fin 2030.
- *Polsia, NanoCorp* : plateformes d'entreprises « tenues par des agents », aux chiffres invérifiables.
- *Cruise, New York Times* : l'enquête sur les robotaxis sert d'analogie (supervision humaine cachée, pas de reprise en main possible).
- *Habib Guergachi* : argument de la copie facile d'une activité décrite par des prompts.
- *Yves Caseau* : livre sur la réindustrialisation par l'IA, même conclusion que l'auteur.
- *Gregory Chatonsky, Georges Canguilhem* : notion de marge de variation d'un dispositif technique.
- *Decathlon* : son directeur technique fournit la formule « platformize before you agentize ».

## 5. Mots-clés
autonomie des agents, avantage concurrentiel, transmission des savoirs, architecture, réversibilité, contrepoint

## Lecture CPO
- **Implications** :
  - Avant d'automatiser un parcours par des agents, se demander s'il porte un savoir-faire différenciant : si oui, viser l'augmentation ou l'entraînement, pas la substitution.
  - Utiliser le curseur en quatre postures comme grille d'atelier pour cartographier les activités d'une équipe produit ou d'un processus métier.
  - Exiger des équipes techniques une porte d'entrée unique par fonction (API ou MCP) avant de brancher des agents : c'est la condition de la réversibilité et du remplacement des modèles.
- **Fiabilité** : tribune d'un dirigeant d'entreprise d'IA, dont le message (garder l'humain, gouverner par l'architecture) sert son offre. Les chiffres des éditeurs (Replit, Polsia) sont signalés comme invérifiables par l'auteur lui-même ; les données Cruise viennent du New York Times. Pas de données propres.
- **Maturité** : Signal faible : l'entreprise sans salarié reste une promesse d'éditeurs sans preuve, et le curseur proposé est une grille de réflexion, sans retour d'expérience.
- **Réutilisation** : post LinkedIn « sans humain, une entreprise produit de la commodité » ; table ronde en contrepoint des promesses d'autonomie ; article OCTO sur l'agent comme produit (réversibilité, porte d'entrée unique, « platformize before you agentize »).
