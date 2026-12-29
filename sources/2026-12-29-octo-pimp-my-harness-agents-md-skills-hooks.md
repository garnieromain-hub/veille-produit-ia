# Pimp my harness : AGENTS.md, skills et hooks pour fiabiliser votre agent

**Référence** : Blog OCTO (OCTO Talks), 28 décembre 2026, article de pratique (guide), https://blog.octo.com/pimp-my-harness

**Axe** : IA appliquée au produit

## 1. L'idée clé
Quand un agent de code répète les mêmes erreurs, il faut regarder le harnais qui l'entoure avant d'accuser le modèle. La méthode est une boucle « erreur → garde-fou » : à chaque erreur, on ajoute une protection qui l'empêche de revenir, sous forme de hook si un script peut la détecter (déterministe), sinon sous forme de règle dans AGENTS.md (probabiliste). Le bon indicateur de progrès est la baisse des corrections manuelles.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Le Ticket, c'est quoi un harnais en IA ?](2026-12-05-le-ticket-harnais-ia-definition.md) (définition), la fiche [Harnais d'IA, gouverner les agents](2026-12-15-informatiquenews-harnais-gouverner-agents.md) (vue sécurité et gouvernance), la fiche OCTO [Du Software Craftsmanship à l'artisanat logiciel augmenté](2026-12-15-octo-boucard-artisanat-logiciel-augmente.md) (harness engineering en doctrine), la fiche [Thiga, citizen developer](2026-11-25-thiga-fandre-citizen-developer-ia.md) (skills, hooks et CI en trois couches) et la fiche [conseils des ingénieurs d'OpenAI](2026-11-24-jdn-openai-conseils-agents-de-code.md) (peu de règles, objectifs vérifiables).
Les fiches précédentes définissaient le harnais ou en faisaient une doctrine ; celle-ci est le premier mode d'emploi pas à pas. Apports :
- **Une règle de décision simple entre hook et règle de contexte** : détectable par script, on écrit un hook ; sinon une ligne dans AGENTS.md ; et si l'agent récidive, on supprime du code l'exemple qu'il imite. Plus opérationnel que les « trois couches » de Thiga, qui ne disait pas quoi mettre où.
- **Le code existant comme guide plus fort que les règles** : l'agent reproduit les patterns du dépôt, même mauvais (OpenAI, madewithlove, théorie de la vitre brisée). D'où la consigne de désigner un module de référence et de corriger le code plutôt que d'empiler des règles.
- **Contre le AGENTS.md généré** : selon une étude ETH Zurich (Gloaguen et al., 2026), les fichiers générés par LLM n'améliorent pas le taux de réussite et augmentent le coût d'inférence de plus de 20 %. Partir d'un fichier presque vide, rester sous 200 lignes, charger le reste à la demande. Prolonge le « peu de règles » d'OpenAI avec un chiffre.
- **Protéger les garde-fous contre l'agent lui-même** : l'agent peut modifier un test, ajouter un `@Disabled` ou éditer le script du hook ; d'où un hook qui bloque l'écriture dans la configuration et la suppression de tests, et une CI qui rejoue les contrôles.
- **Une revue humaine graduée et pilotée par des indicateurs** : modèle ship / show / ask (sensibilité, complexité, couverture de tests), avec bascule d'une catégorie à l'autre tant que les bugs après merge et les corrections manuelles baissent. C'est une réponse concrète à la question de la revue comme goulot.

## 3. Résumé
L'article part d'un agent qui répète les mêmes erreurs (import interdit, tests cassés, lint rouge) et reprend la formule de Vivek Trivedy (LangChain) : « Agent = Model + Harness ». Il explique ce que fait un harnais (envoyer le contexte, lire la réponse, exécuter les outils, garder l'historique) et distingue, avec Birgitta Böckeler (Thoughtworks), les guides qui agissent avant l'appel au modèle des sensors qui observent après. Il rappelle qu'aucun développeur ne travaille sans harnais (connaissances, linters, tests) et que les modèles doivent en hériter. Pour choisir un harnais, il cite le benchmark FrontierHarness Eval v1.1 (plus de 27 000 runs, cinq modèles), où OpenCode, Pi, Codex et Z Code ressortent sur le rapport coût/réussite, et conseille de commencer par un harnais clé en main (OpenCode, Claude Code, Codex) avant un harnais minimaliste. Il détaille ensuite AGENTS.md : ne pas le générer avec `/init`, ne pas le surcharger, y mettre le contexte métier, l'architecture, les conventions, une arborescence et le lien vers le Makefile, sous 200 lignes (l'auteur en a une soixantaine), avec des pointeurs vers des fichiers lus seulement si besoin. Puis les skills : seul le frontmatter est chargé au démarrage, les scripts s'exécutent sans coûter de tokens ; ce qui sert à toutes les tâches va dans AGENTS.md, le reste dans un skill. Il insiste sur le code comme guide, puis sur les hooks, déterministes, en particulier le Stop hook déclenché quand l'agent croit avoir fini : exemple d'un script shell qui vérifie les imports entre couches et remplace des tests ArchUnit de 20 secondes. Il montre comment protéger ces garde-fous, applique la boucle erreur → garde-fou à deux exemples (un import interdit détectable par grep, une sur-abstraction non détectable), puis traite l'isolation (micro-VM avec Docker Sandboxes, limites sur les clés d'API) et la revue humaine (ship / show / ask). Il conclut sur deux premiers gestes, une règle dans AGENTS.md et un Stop hook d'architecture, et annonce un prochain article sur les coûts, la latence des hooks et l'évolution du harnais quand les modèles en auront moins besoin.

## 4. Citations et noms
**Citations** :
- « Agent = Model + Harness » (Vivek Trivedy, LangChain, cité dans l'article)
- « Si vous n'êtes pas le modèle, vous êtes le harnais » (« If you're not the model, you're the harness »), Vivek Trivedy, cité dans l'article
- « fais la solution la plus simple ; pas d'abstraction tant qu'il n'y a pas plus de 3 implémentations » (exemple de règle AGENTS.md proposé dans l'article)

**Noms cités** :
- *Vivek Trivedy (LangChain)* : auteur de la formule « modèle + harnais ».
- *Birgitta Böckeler (Thoughtworks)* : distinction entre guides et sensors.
- *FrontierHarness Eval v1.1, Harness Leaderboard (Hugging Face)* : benchmarks de harnais sur le coût et le taux de réussite.
- *OpenCode, Pi, Codex, Z Code, Claude Code, DeepSeek Harness, Unharnessed, Zed* : harnais comparés ou cités.
- *Gloaguen et al. (ETH Zurich, 2026)* : étude sur les AGENTS.md générés par LLM.
- *OpenAI, madewithlove* : constats sur l'agent qui reproduit les patterns existants.
- *The Pragmatic Programmer* : théorie de la vitre brisée.
- *Matt Pocock (skill grill-me)* : exemple de skill universel.
- *ArchUnit* : tests d'architecture remplacés par des scripts plus rapides.
- *Docker Sandboxes, devcontainers, Daytona* : options d'isolation de l'agent.
- *Rouan Wilsenach (site de Martin Fowler)* : modèle de revue ship / show / ask.

## 5. Mots-clés
harnais agentique, ingénierie du contexte, agents de code, vérification, sécurité, qualité

## Lecture CPO
- **Implications** :
  - Mesurer la fiabilité d'un agent par le nombre de corrections manuelles et de relances, pas par une impression : c'est l'indicateur proposé pour élargir son autonomie.
  - Organiser la revue humaine par catégorie de changement (ship / show / ask) et faire glisser les catégories selon des indicateurs : un vrai sujet de gouvernance d'équipe produit, pas seulement d'ingénierie.
  - Traiter AGENTS.md, skills et hooks comme un actif d'équipe entretenu au fil des erreurs, avec un responsable, plutôt qu'un fichier généré une fois.
  - La qualité du code existant conditionne ce que produisent les agents : la dette technique devient un frein direct à la productivité agentique, argument pour la financer.
- **Fiabilité** : article de praticien OCTO (conflit d'intérêts maison) et **conflit d'intérêts à signaler** : les exemples de configuration reposent sur l'outillage Claude Code (fichier `.claude/settings.json`, champ `stop_hook_active`), l'outil de l'éditeur dont le modèle rédige cette fiche ; l'article cite toutefois plusieurs harnais concurrents et ne classe pas Claude Code parmi les meilleurs du benchmark. Retour d'expérience sur un projet exemple (une application fictive), sans mesure de résultat ; chiffres repris de sources tierces (benchmark, étude ETH Zurich) non vérifiés ici.
- **Maturité** : Tendance émergente : AGENTS.md, skills et hooks sont désormais outillés dans les principaux harnais, mais leur usage discipliné en boucle erreur → garde-fou reste une pratique de pionniers.
- **Réutilisation** : article OCTO « l'agent comme produit » (le harnais comme actif entretenu, indicateurs de confiance) ; post LinkedIn « un hook plutôt qu'une règle » ; présentation client sur la revue graduée ship / show / ask pour les équipes qui adoptent les agents de code.
