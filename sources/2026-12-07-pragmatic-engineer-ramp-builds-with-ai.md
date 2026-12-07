# How Ramp builds with AI

**Référence** : Gergely Orosz (animateur) avec Rahul Sengottuvelu (CTO de Ramp) et Veeral Patel (ingénieur fondateur, Head of Applied AI de Ramp), The Pragmatic Engineer, 2 décembre 2026, podcast (environ 1 h 34 min) ; fiche établie à partir des notes d'épisode publiques (12 points clés, chapitrage, outils cités), la transcription n'étant pas présente sur la page, https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Chez Ramp, l'IA n'est pas un outil ajouté à l'ingénierie : l'entreprise a construit son propre agent de code, sa revue de code par agents et ses outils internes, puis les a mis sur le marché. Ce qui compte autant que la puissance des modèles, ce sont les abstractions (MCP, compétences d'agents, API de décision) et la maîtrise du coût, piloté comme une longue traîne.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Anthropic, Katelyn Lesse](2026-11-26-pragmatic-engineer-anthropic-lesse.md) (même podcast, un agent décide quelle PR mérite un humain), la fiche [Uber, budget IA et réglages des agents](2026-11-20-uber-budget-ia-reglages-agents-code.md) et la fiche [VentureBeat-LeadDev sur la revue de code par agents](2026-11-25-venturebeat-leaddev-revue-code-agents.md).
- **Des outils internes devenus produits** : agent de code (Inspect), plateforme d'agents managés (Laminar), routeur de modèles (Ramp Router) et espace de travail IA (Glass) sont lancés auprès des clients. Anthropic décrivait l'usage de ses propres produits ; Ramp, une fintech, devient éditeur d'outils IA à partir de son usage interne.
- **La profondeur de la revue de code a un prix** : une revue très approfondie peut coûter des dizaines de milliers de dollars en tokens par PR, donc la profondeur se règle. Review Buddy (revue) et Stamp Buddy (décision de faire relire par un humain) sont le même agent configuré autrement ; c'est le classifieur d'Anthropic, avec en plus un arbitrage explicite coût-profondeur.
- **Piloter le coût comme une longue traîne** : quelques usages font l'essentiel de la dépense, donc quelques optimisations ciblées valent mieux que des dizaines de retouches ; bascule automatique sur les tarifs « flex » d'OpenAI et d'Anthropic, environ deux fois moins chers la nuit et le week-end ; un modèle donné environ 50 fois moins cher qu'un autre pour une même tâche. Uber réglait des paramètres ; Ramp choisit où optimiser.
- **Abandon du fine-tuning** : à refaire à chaque nouvelle version, données opaques, modèles qui réagissent mal aux corrections ; réservé à de rares cas à fort volume. Un contrepoint aux stratégies « notre modèle maison ».
- **Pas d'engineering manager, jamais** : modèle « joueur-coach » où les responsables codent ; le CTO fusionne lui-même 100 à 300 PR par mois, en bonne partie issues d'automatisations. L'évaluation privilégie l'impact métier sur le nombre de PR.

## 3. Résumé
L'épisode suit le chapitrage suivant. Les invités racontent leur arrivée chez Ramp, puis le CTO explique qu'il fusionne des centaines de PR par mois, dont beaucoup produites par des automatisations Inspect. Viennent l'IA dans le produit (formulaires, listes déroulantes, noms de marchands), Ramp Labs et le choix des modèles : Ramp combine son propre service d'inférence (embeddings, rerankers, petits modèles sur SGLang ou vLLM) et des fournisseurs externes, et a abandonné le fine-tuning. L'épisode présente ensuite Laminar, la plateforme d'agents managés, et Ramp Router, qui suit et route la dépense IA ; les invités expliquent la réduction des coûts par la longue traîne, les tarifs « flex » hors pics et le choix de modèles beaucoup moins chers pour une même tâche. Ils notent que de nouvelles abstractions (chat completions, MCP, compétences d'agents, API de décision de Jev) ont autant aidé que des modèles plus capables. Côté pratiques : les nouveaux ingénieurs n'installent plus d'environnement local et travaillent dans Inspect, dans le cloud ; la revue de code se fait entre agents ; un assistant d'astreinte aide aux rollbacks, la responsabilité restant humaine ; des vidéos avant-après commentées par IA documentent les corrections de bugs. Des PR poussées en production sans humain, pour des changements à très faible risque, sont en expérimentation, pas encore en production. La dernière partie traite de Glass, des contributions de code par des non-ingénieurs, des responsables qui codent encore, du recrutement et de l'évaluation d'ingénieurs qui travaillent avec l'IA, de la mise sur le marché des outils internes et de l'évolution du métier d'ingénieur.

## 4. Citations et noms
**Citations** :
- « Un petit pourcentage de personnes, de fonctionnalités ou de modèles représente l'essentiel de la dépense. » (« A small percentage of people or features or models contribute to the vast majority of the spend. »), notes d'épisode
- Ramp n'a pas de rôle d'engineering manager et n'en a jamais eu, selon les notes d'épisode (reformulé).

**Noms cités** :
- *Rahul Sengottuvelu* : CTO de Ramp, invité.
- *Veeral Patel* : ingénieur fondateur et Head of Applied AI de Ramp, invité.
- *Gergely Orosz* : animateur du podcast.
- *Ramp* : fintech de gestion des dépenses, entreprise décrite ; *Ramp Labs* : cellule d'exploration des modèles.
- *Inspect* : agent de code et environnement de développement cloud de Ramp.
- *Laminar* : plateforme d'agents managés de Ramp ; *Ramp Router* : routeur de modèles et suivi de la dépense IA ; *Glass* : espace de travail IA de l'entreprise.
- *Review Buddy, Stamp Buddy* : agent de revue et agent qui décide d'une relecture humaine (même agent, deux configurations).
- *OpenAI, Anthropic* : fournisseurs, cités pour leurs tarifs « flex » ; *Luna, Astra* : modèles OpenAI comparés sur le coût (Luna environ 50 fois moins cher qu'Astra pour une tâche donnée).
- *Jev* : API de décision citée comme brique peu coûteuse et fiable.
- *MCP, Agent Skills* : abstractions qui ont amélioré la productivité.
- *SGLang, vLLM* : moteurs d'inférence de l'infrastructure maison.
- *Cohere.io* : entreprise acquise par Ramp, selon les notes.
- *Joueur-coach* : modèle d'encadrement sans engineering manager.

## 5. Mots-clés
agents IA, retour d'expérience, coûts des tokens, routage de modèles, vérification, organisation

## Lecture CPO
- **Implications** :
  - Traiter la profondeur de la revue par agents comme un réglage de coût et de risque, décidé par type de changement, plutôt que de tout faire relire au maximum.
  - Côté FinOps IA : chercher les quelques usages qui font la dépense, exploiter les tarifs hors pics pour les traitements non urgents et router vers des modèles moins chers.
  - Réexaminer les projets de fine-tuning : le cas Ramp montre qu'ils se périment à chaque génération de modèles.
  - Un outil interne bien conçu peut devenir un produit : piste à étudier pour un portefeuille, avec la question de qui en porte la vision produit.
- **Fiabilité** : des dirigeants techniques qui décrivent leurs pratiques et vendent désormais les outils dont ils parlent (Inspect, Router, Glass), donc intérêt commercial direct ; chiffres (PR fusionnées, ratio de coût, coût d'une revue) non vérifiables. Podcast sponsorisé (turbopuffer, WorkOS, Linear, Antithesis). Fiche fondée sur les notes d'épisode : transcription non lue.
- **Maturité** : Tendance émergente : pratiques en place chez une entreprise de pointe, déjà vues chez Anthropic et Uber, pas encore généralisées.
- **Réutilisation** : article OCTO sur le FinOps de l'IA (longue traîne, tarifs hors pics, coût de la revue) ; table ronde DSI « de l'outil interne au produit » ; post LinkedIn sur la fin du fine-tuning maison.
