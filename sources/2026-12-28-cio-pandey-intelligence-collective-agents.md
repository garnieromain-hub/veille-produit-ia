# Making AI intelligence a collective effort

**Référence** : Vijoy Pandey (SVP et directeur général d'Outshift by Cisco), CIO.com, 25 décembre 2026, tribune, https://www.cio.com/article/4263166/making-ai-intelligence-a-collective-effort.html

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Les progrès de l'IA ont consisté à construire des modèles individuels toujours plus puissants ; la contrainte devient maintenant la capacité de nombreux agents hétérogènes à travailler ensemble. Les protocoles résolvent la connexion, pas la compréhension mutuelle : il faut passer d'une coordination syntaxique à une coordination sémantique, ce qui relève de l'architecture des systèmes plus que des modèles.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [OCTO, un agent ou un comité ?](2026-11-13-octo-camus-agent-ou-comite.md) (l'accord entre agents n'est pas une preuve), la fiche [Muse Network de Meta](2026-12-23-next-meta-muse-network-agents.md) (agents qui dialoguent entre eux) et la fiche [Gross, marché agentique et chaos](2026-12-01-cio-gross-marche-agentique-chaos.md) (prolifération de plateformes d'agents à cadrer).
- **Un chiffre sur le consensus erroné** : sur 880 débats à cinq agents, 75 % des cas où les agents ne vérifiaient pas leurs conclusions finissaient sur une même mauvaise réponse unanime. Confirme par une mesure l'intuition de la fiche OCTO (l'accord ne prouve rien), mais le chiffre vient d'un billet de l'éditeur, sans méthode publiée.
- **La distinction connexion et cognition** : MCP, A2A et Agntcy règlent la découverte et l'échange de messages, mais des agents peuvent échanger parfaitement et comprendre autre chose. Les fiches précédentes traitaient l'interopérabilité comme un problème de protocole.
- **Des briques nommées pour la coordination** : « contrats d'intention » (définitions et limites partagées), négociation des compromis en temps réel, télémétrie sémantique pour détecter les agents qui divergent.
- **Une gouvernance fondée sur la « théorie de l'esprit »** : modéliser l'intention et le raisonnement des agents pour repérer la manipulation, le consensus artificiel et les agents déviants, au-delà des garde-fous statiques. Ambition prospective, présentée comme un espoir.

## 3. Résumé
Pandey part du constat que l'IA a progressé en construisant des modèles individuels plus grands, plus rapides et plus capables ; à mesure qu'ils mûrissent, la limite devient la façon dont modèles et agents travaillent ensemble. Premier argument : connexion n'est pas coordination. MCP, A2A et le cadre ouvert Agntcy gèrent la plomberie, mais des agents peuvent mal interpréter les mêmes messages ou réussir chaque sous-tâche et rater l'objectif. Deuxième argument, chiffré : sur 880 débats à cinq agents étudiés par Outshift, 75 % des débats sans vérification se terminent par un accord unanime sur une mauvaise réponse, alors que messages, outils et tableaux de bord semblaient sains. Troisième argument : l'hétérogénéité sera la norme (modèles de plusieurs éditeurs, agents de conformité entraînés sur des données propres, agents de partenaires dans d'autres clouds) ; la diversité couvre plus de problèmes que des copies d'un même modèle, à condition que le coût de coordination reste inférieur au gain. La solution proposée est une coordination sémantique : contrats d'intention, négociation en temps réel, télémétrie sémantique. Il formule ensuite trois espoirs : des « sociétés d'agents » en 2027 capables de se trouver et de former des collectifs entre entreprises, portées par un « Internet of Cognition » (couche de coordination et de gouvernance) ; un « seuil supercoopératif » où chaque agent ajouté rend tous les autres plus productifs, dont il admet ne pas savoir s'il est atteignable ; et une gouvernance capable de modéliser l'intention des agents. Il conclut que le travail passe du prompt engineering sur un modèle à l'ingénierie de systèmes collectifs, et que les organisations qui réussiront en 2027 bâtiront gouvernance ouverte, coordination sémantique et architecture zero trust.

## 4. Citations et noms
**Citations** :
- « La connexion n'est pas la cognition. » (« connection isn't cognition. »), Vijoy Pandey
- « Des agents peuvent échanger des messages parfaitement et repartir avec des interprétations complètement différentes de ce qui a été communiqué. » (« Agents can exchange messages perfectly and walk away with entirely different interpretations of what was communicated. »), Vijoy Pandey
- « Le travail passe déjà du prompt engineering sur des modèles individuels à l'ingénierie de systèmes collectifs. » (« The work is already shifting from prompt engineering on individual models to collective systems engineering. »), Vijoy Pandey

**Noms cités** :
- *Vijoy Pandey* : auteur, dirigeant d'Outshift by Cisco.
- *Outshift by Cisco* : source de l'étude sur les 880 débats (billet « Cognitive challenges in multi-agent systems »).
- *MCP, Agent-to-Agent (A2A)* : protocoles de connexion entre agents et outils, jugés insuffisants pour la coordination.
- *Agntcy* : cadre ouvert d'interopérabilité entre agents, cité avec MCP et A2A.
- *Internet of Cognition* : concept d'Outshift pour une couche de coordination et de gouvernance entre agents.
- *Seuil supercoopératif* : point hypothétique où chaque agent ajouté améliore tous les autres.

## 5. Mots-clés
systèmes multi-agents, interopérabilité, gouvernance des agents, vérification, observabilité

## Lecture CPO
- **Implications** :
  - Pour un produit multi-agents, prévoir une étape de vérification indépendante : l'accord entre agents n'est pas un critère de qualité (75 % de consensus erronés sans vérification, selon l'éditeur).
  - Avant d'assembler des agents de plusieurs éditeurs, définir explicitement les termes et objectifs partagés (le « contrat d'intention ») : c'est un travail de conception produit, pas seulement d'intégration.
  - Les tableaux de bord techniques (messages passés, outils appelés) ne disent rien de la réussite de la tâche : les evals doivent porter sur le résultat final.
- **Fiabilité** : dirigeant d'un éditeur qui promeut ses propres concepts (Internet of Cognition) ; seul chiffre issu d'un billet maison, sans méthode publiée ; les ruptures annoncées pour 2027 sont présentées comme des espoirs.
- **Maturité** : Signal faible : les systèmes multi-agents interentreprises restent rares, et la coordination sémantique est une proposition d'éditeur plus qu'une pratique observée.
- **Réutilisation** : post LinkedIn « Cinq agents d'accord sur la mauvaise réponse » (en citant la fiche OCTO sur le comité d'agents) ; article OCTO sur « l'agent comme produit » et l'interopérabilité sémantique ; présentation client architecture sur la vérification dans les chaînes d'agents.
