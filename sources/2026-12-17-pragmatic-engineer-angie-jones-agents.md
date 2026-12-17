# Building AI agents with Angie Jones

**Référence** : Gergely Orosz (animateur) avec Angie Jones (VP Developer Experience de l'Agentic AI Foundation, mainteneuse de Goose), The Pragmatic Engineer, 16 décembre 2026, podcast (environ 1 h 22 min) ; fiche établie à partir de la page de l'épisode (points clés, chapitrage, références), la transcription n'étant pas présente sur la page, https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones

**Axe** : IA appliquée au produit

## 1. L'idée clé
Une adoption massive de l'IA ne fait pas gagner en vitesse tant qu'elle se limite à l'autocomplétion : chez Block, 95 % des ingénieurs utilisaient l'IA sans livrer plus vite, et la productivité n'a monté qu'à mesure que les agents devenaient autonomes, jusqu'à prendre des tickets comme des membres de l'équipe. Pour Angie Jones, savoir construire des agents deviendra vite une attente de base, et pas seulement pour les ingénieurs.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [How Ramp builds with AI](2026-12-07-pragmatic-engineer-ramp-builds-with-ai.md) (même podcast, retour d'expérience d'une entreprise outillée), la fiche [AI agents are running into a busywork problem](2026-12-16-techcrunch-agents-busywork.md) et la fiche [Orchestration agentique et DSI](2026-11-20-itsocial-orchestration-agentique-dsi.md) (Goose, AGENTS.md et l'Agentic AI Foundation comme couche de normes).
- **L'écart adoption-résultat chiffré** : environ 95 % de 3 500 ingénieurs utilisaient l'IA chez Block fin 2025, sans effet notable sur la vitesse de livraison, l'usage étant surtout de l'autocomplétion. Un contre-exemple direct aux tableaux de bord qui mesurent l'adoption.
- **Une échelle de maturité en six niveaux** : de 0 (pas d'IA) à 5 (l'agent choisit et livre son propre travail), en passant par l'autocomplétion, la conversation, la délégation d'une partie de tâche puis d'un lot entier. Un outil simple pour situer une équipe.
- **Les briques d'un agent, nommées par une praticienne** : boucle (harnais), modèle sans état et non déterministe, instructions système, outils (CLI et MCP), contexte et mémoire ; plus la combinaison tests unitaires et evals, et le red-teaming.
- **Le lien IA et licenciements, posé de l'intérieur** : Block a licencié 40 % de ses effectifs en février 2026, y compris l'équipe d'Angie Jones, qui se demande si la forte adoption de l'IA y a contribué.
- **La concurrence des non-ingénieurs** : qu'est-ce qui distingue un ingénieur d'un « Bob du marketing » très bon avec les agents ? Angie Jones prévoit le recul des entretiens de code au profit de la preuve d'agents construits et déployés.

## 3. Résumé
L'épisode part du constat fait chez Block : presque tous les ingénieurs utilisaient l'IA, mais la vitesse de livraison bougeait à peine, l'usage restant de l'autocomplétion. L'équipe d'Angie Jones s'est alors fixé de faire des agents des membres des équipes de sprint qui prennent des tickets, et la productivité a suivi l'autonomie. Angie Jones raconte son parcours : experte C++ et Java, devenue mainteneuse de Goose et cinquième contributrice en lignes modifiées sans connaître Rust, grâce aux agents ; et son billet de 2018 qui annonçait que les systèmes d'IA demandent bien plus de tests que le logiciel déterministe. Goose a été le premier client MCP, Block ayant aidé Anthropic à concevoir la première version du protocole. Viennent l'échelle de maturité en six niveaux, puis les briques d'un agent (boucle, modèle, instructions, outils, contexte et mémoire) et des sujets connexes : skills contre AGENTS.md, tests unitaires et evals, red-teaming de Goose, routage de modèles, commerce agentique. L'épisode présente l'Agentic AI Foundation (fondée par Anthropic, OpenAI et Block, plus de 300 membres, 10 projets dont MCP, AGENTS.md et Goose ; Visa, Shopify et Stripe y travaillent un protocole de commerce agentique). Il aborde ensuite le licenciement de 40 % des effectifs de Block en février 2026, qui a touché l'équipe, dont les membres ont vite retrouvé un emploi. Il conclut sur le recrutement (moins d'entretiens de code, plus de preuves de construction d'agents) et un conseil : construire un agent dès maintenant, par exemple avec Mastra, de préférence pour autre chose que du code.

## 4. Citations et noms
**Citations** :
- « Le moment approche très vite où l'on attendra de vous que vous créiez des agents pour votre entreprise » (« The time is coming very soon when you'll be expected to create agents for your company »), Angie Jones
- Qu'est-ce qui différencie un ingénieur « du "Bob" du marketing, qui est une bête avec ces agents ? » (« from the 'Bob' in marketing, who's a beast at using these agents? »), Angie Jones

**Noms cités** :
- *Angie Jones* : VP Developer Experience de l'Agentic AI Foundation, Java Champion, mainteneuse de Goose, invitée.
- *Gergely Orosz* : animateur du podcast.
- *Block* : entreprise où l'équipe a mené la bascule vers les agents, puis a licencié 40 % de ses effectifs.
- *Goose* : agent open source de Block, premier client MCP.
- *Agentic AI Foundation (AAIF)* : fondation créée par Anthropic, OpenAI et Block, qui héberge MCP, AGENTS.md et Goose.
- *MCP, AGENTS.md, skills* : standards et formats d'instructions des agents.
- *Visa, Shopify, Stripe* : partenaires d'un protocole de commerce agentique.
- *Mastra* : framework recommandé pour construire un premier agent.
- *« The Reality of Testing in an Artificial World »* : billet d'Angie Jones de 2018 sur le test des systèmes d'IA.
- *Thinking in Systems (Donella H. Meadows)* : livre recommandé.
- *turbopuffer, WorkOS, Linear, Antithesis* : sponsors de l'épisode.

## 5. Mots-clés
agents IA, adoption IA, autonomie des agents, evals, emploi, compétences

## Lecture CPO
- **Implications** :
  - Arrêter de piloter l'IA par le taux d'adoption : mesurer le niveau de délégation (échelle 0 à 5) et l'effet sur le délai de livraison.
  - Intégrer les agents au fonctionnement des équipes (tickets, sprints) plutôt qu'à l'outillage individuel : c'est là que la productivité est apparue chez Block.
  - Former PM et métiers à construire des agents simples, hors code : la frontière entre ingénieur et non-ingénieur se déplace vers la capacité à concevoir et déployer des agents.
  - Revoir les critères de recrutement des profils techniques et produit (preuves d'agents construits plutôt qu'exercices de code).
- **Fiabilité** : praticienne reconnue mais aujourd'hui salariée d'une fondation qui promeut les standards agentiques ; chiffres de Block (95 %, 3 500 ingénieurs) déclaratifs ; lien entre IA et licenciements posé comme une question, pas démontré. Podcast sponsorisé. Fiche fondée sur la page de l'épisode : transcription non lue.
- **Maturité** : Tendance émergente : agents membres des équipes et échelles de maturité se diffusent dans les entreprises de pointe, sans être généralisés.
- **Réutilisation** : présentation client avec l'échelle de maturité 0 à 5 ; post LinkedIn « 95 % d'adoption, zéro gain de vitesse » ; table ronde sur l'emploi et le recrutement des ingénieurs et PM à l'ère des agents.
