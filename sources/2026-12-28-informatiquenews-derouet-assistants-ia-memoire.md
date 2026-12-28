# Dots, Muse et compagnie : les IA qui commencent à nous connaître

**Référence** : Thierry Derouet, InformatiqueNews, 25 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 15 sur 63), https://www.informatiquenews.fr/dots-muse-assistants-ia-memoire-307810

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Les assistants personnels ne se contentent plus de répondre : ils apprennent les habitudes de l'utilisateur et travaillent sans lui. La question qui s'ouvre est celle de la sortie : que devient ce que l'assistant a appris quand on change d'outil, ou quand un salarié quitte l'entreprise ?

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [standards de portabilité du contexte](2026-12-09-cio-standards-portabilite-contexte-agents.md) (la mémoire accumulée exclue de la portabilité), la fiche [Muse contre Dots](2026-12-15-jdn-polge-muse-vs-dots-match-agents.md) (test des deux agents sur des tâches), la fiche [Boidin, la mémoire des agents](2026-12-10-jdn-boidin-memoire-agents.md) et la fiche [Gemini Agent et Claude Duet](2026-12-16-next-gemini-agent-claude-duet.md).
Pour l'essentiel, l'article récapitule l'année des assistants à mémoire, déjà couverte dans ces fiches. Apports :
- **Ce que dit la documentation des Dots** : déconnecter une application ne supprime pas ce que l'agent en a retenu, et on ne peut pas modifier un souvenir individuellement. La fiche CIO pointait la mémoire comme verrou entre fournisseurs ; ici, c'est aussi un problème d'effacement.
- **L'activité invisible chiffrée** : selon la société de sécurité Geordie, un seul Dot a enchaîné 155 séquences d'activité et consommé plus de 300 000 tokens en une journée, sans sollicitation humaine. L'auteur précise que ce n'est ni une moyenne ni un coût facturé.
- **La question RH du départ** : pour les DSI et les DRH, que deviennent les connaissances professionnelles accumulées par l'assistant d'un salarié qui part ? On sait récupérer son ordinateur, pas encore ce que son assistant a appris.

## 3. Résumé
L'article s'ouvre sur deux lancements de décembre : Muse de Meta en France le 7 décembre, les Dots d'OpenAI une semaine plus tard. Il rappelle les étapes précédentes : en janvier, Google permet à Gemini de croiser Gmail, Photos et YouTube (Personal Intelligence) ; en mai, Gemini Spark poursuit des tâches en arrière-plan. Il décrit ensuite une IA qui apprend entre deux conversations : Meta présente Muse le 8 septembre, OpenAI ses Dots le 29 septembre, tous deux dotés d'un ordinateur virtuel dans le cloud ; Anthropic annonce Claude Duet le 21 octobre en préversion limitée ; en novembre, des chercheurs d'Anthropic décrivent un agent qui réorganise ses souvenirs entre deux sessions selon sa mission, sans réentraîner le modèle. Revers de l'autonomie : le test de Geordie (155 séquences, plus de 300 000 tokens en une journée sans humain) montre que l'activité d'un assistant ne se limite plus aux conversations visibles. Dernière partie : peut-on « licencier » son assistant sans perdre sa mémoire ? Le 7 décembre, OpenAI, Microsoft, Nvidia et Notion s'engagent sur la portabilité du contexte, sans viser explicitement les souvenirs ; la documentation des Dots indique que les souvenirs survivent à la déconnexion d'une application et ne sont pas modifiables un par un ; Google lance son agent Gemini le 14 décembre dans quatre pays, sans la France. Conclusion : il faudra apprendre à récupérer, séparer ou effacer ce que l'assistant d'un salarié a appris.

## 4. Citations et noms
**Citations** :
- « On sait récupérer son ordinateur. », Thierry Derouet, à propos du départ d'un salarié

**Noms cités** :
- *Thierry Derouet* : auteur, signe la série « Les signaux de 2026 ».
- *Meta (Muse)* : assistant à mémoire lancé en France le 7 décembre.
- *OpenAI (Dots)* : agents personnels dont la documentation fonde la question de l'effacement.
- *Google (Gemini, Personal Intelligence, Gemini Spark, agent Gemini)* : étapes de l'année vers l'assistant qui connaît son utilisateur.
- *Anthropic (Claude Duet)* : assistant annoncé en préversion ; ses chercheurs décrivent la réorganisation des souvenirs entre sessions.
- *Geordie* : société de sécurité, auteur du test sur l'activité autonome d'un Dot.
- *OpenAI, Microsoft, Nvidia, Notion* : signataires de l'engagement sur la portabilité du contexte des agents.

## 5. Mots-clés
agents personnels, mémoire des agents, portabilité, réversibilité, gouvernance des données

## Lecture CPO
- **Implications** :
  - Pour un produit avec mémoire, la capacité à consulter, corriger et effacer un souvenir précis devient une fonction à concevoir, pas un détail de conformité.
  - Côté DSI et DRH, prévoir dans le processus de départ d'un salarié le sort de la mémoire de ses assistants (récupération, séparation pro et perso, effacement).
  - Dans les choix de fournisseurs, ajouter la réversibilité de la mémoire aux critères de portabilité du contexte.
  - Mesurer l'activité autonome des agents (tâches, tokens) et pas seulement les conversations, pour le coût comme pour la sécurité.
- **Fiabilité** : journaliste, synthèse de l'année rédigée avec une recherche assistée par IA validée par la rédaction (mention de l'article). Le chiffre Geordie vient d'un test unique d'une société de sécurité, présenté avec ses limites. Cette fiche est rédigée par un modèle d'Anthropic, l'un des éditeurs cités parmi d'autres.
- **Maturité** : Tendance émergente : tous les grands éditeurs ont lancé des assistants à mémoire en 2026, mais la gouvernance de cette mémoire (effacement, départ d'un salarié) n'est encore qu'une question posée.
- **Réutilisation** : post LinkedIn « on sait récupérer l'ordinateur d'un salarié qui part, pas ce que son assistant a appris » ; table ronde DSI-DRH sur la mémoire des assistants ; section mémoire et réversibilité d'un article OCTO sur l'agent comme produit.
