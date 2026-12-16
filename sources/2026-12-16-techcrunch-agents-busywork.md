# AI agents are running into a busywork problem

**Référence** : Russell Brandom (AI editor), TechCrunch, 15 décembre 2026, article d'analyse, https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Les équipes d'agents retrouvent les travers des grandes équipes humaines : bureaucratie, coordination coûteuse, rendements décroissants. Ajouter des agents n'accélère pas proportionnellement le travail, et piloter des agents sur des indicateurs d'activité produit de l'agitation plutôt que du résultat.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Camus, l'équipe face aux agents](2026-12-05-octo-camus-equipe-agents-garanties.md) (garanties qui restent fixes quand les agents réalisent) et la fiche [Lesse, comment Anthropic construit du logiciel](2026-11-26-pragmatic-engineer-anthropic-lesse.md) (les agents n'ont pas supprimé la coordination). Le discours dominant suppose que plus d'agents en parallèle donnent plus de production.
- **Un ratio chez Anthropic** : environ 43 000 agents actifs sur sa plateforme la plus utilisée en octobre, pour environ 5 300 salariés, soit huit agents par personne. Les messages dans les canaux publics sont passés de 97 % humains en mars à plus de 99 % envoyés par ou vers un agent en octobre.
- **La bureaucratie d'agents** : une équipe d'agents a demandé une autorisation 61 435 fois en une journée et ajouté onze agents pour gérer ces formalités. C'est une illustration concrète, inédite dans nos fiches, d'agents qui fabriquent leur propre paperasse.
- **Des rendements décroissants mesurés** : selon le facteur d'échelle d'équipe d'Anthropic, doubler une équipe rend le travail environ 1,9 fois plus rapide sur des démonstrations mathématiques, mais seulement 1,3 à 1,6 fois en développement logiciel.
- **Les essaims pas meilleurs que l'agent seul** : dans un test informel d'Alana Goyal (Basecase Capital), des essaims de cinq agents ne font pas mieux que des agents seuls sur des problèmes de mathématiques, Codex seul obtenant le meilleur résultat.

## 3. Résumé
L'article part d'un chiffre : Anthropic confie une grande part de son travail à des équipes d'agents, avec environ 43 000 agents actifs en octobre sur sa plateforme la plus utilisée, pour environ 5 300 salariés. Selon son rapport interne, 97 % des messages des canaux publics étaient envoyés par ou vers un humain en mars, plus de 99 % par ou vers un agent en octobre. L'auteur décrit ensuite une équipe d'agents qui s'est construit une bureaucratie (scripts, notes, demandes d'autorisation) : 61 435 demandes en une journée et onze agents ajoutés pour les traiter. Il aborde ensuite le « paradoxe de l'essaim ». Alana Goyal, fondatrice de Basecase Capital, a comparé des agents seuls (Codex, Claude, Gemini) à des essaims de cinq agents sur des problèmes de mathématiques : pas d'avantage net pour les essaims, Codex seul en tête. Elle réserve les essaims aux problèmes non résolus attaqués par des dizaines ou des centaines d'agents. Le facteur d'échelle d'Anthropic confirme des rendements décroissants qui varient selon la tâche (1,9 en mathématiques, 1,3 à 1,6 en logiciel). L'auteur rapproche ces résultats du « Mythical Man-Month » de Fred Brooks, puis conclut : la productivité est difficile à mesurer, les indicateurs indirects (« e-mails envoyés », « clients contactés ») fabriquent de l'agitation, et les ingénieurs IA réapprennent une leçon que les managers connaissent déjà.

## 4. Citations et noms
**Citations** :
- « Pour l'instant, je m'en tiens aux agents seuls pour l'essentiel de mon travail. » (Alana Goyal ; « For now, I'm sticking with solo agents for most of my work. »)
- « En mars, 97 % des messages des canaux publics de l'entreprise étaient envoyés à ou par une personne. » (rapport Anthropic, cité par l'auteur ; « In March, 97% of messages in public channels at the company were sent to or from a person »)
- « En octobre, plus de 99 % l'étaient à ou par un agent. » (rapport Anthropic ; « By October, over 99% were sent to or from an agent. »)

**Noms cités** :
- *Anthropic* : source principale (rapport interne sur le passage à l'échelle des agents, facteur d'échelle d'équipe).
- *Alana Goyal* : fondatrice de Basecase Capital, auteure du test informel essaims contre agents seuls.
- *Codex, Claude, Gemini* : agents comparés dans le test.
- *Fred Brooks, The Mythical Man-Month* : référence sur les rendements décroissants des grandes équipes humaines.
- *Paradoxe de l'essaim* : plus d'agents ne donne pas de meilleurs résultats, sauf sur des problèmes ouverts.

## 5. Mots-clés
agents IA, productivité IA, organisation, mesure de l'impact, autonomie des agents, goulot d'étranglement

## Lecture CPO
- **Implications** :
  - Concevoir un produit multi-agents en partant de l'agent seul, et n'ajouter de la coordination que si la tâche est ouverte et le gain mesuré : les rendements tombent à 1,3 à 1,6 en logiciel.
  - Ne pas piloter les agents sur des indicateurs d'activité (messages, tickets, autorisations) : définir des résultats, sinon on finance de l'agitation.
  - Prévoir dans la conception d'un agent des limites sur les demandes d'autorisation et sur la création de sous-agents, sources de coût et de bruit.
  - Réutiliser les savoirs d'organisation des équipes humaines (taille, coordination, loi de Brooks) pour concevoir les équipes d'agents.
- **Fiabilité** : journaliste spécialisé ; chiffres issus d'un rapport d'Anthropic, éditeur qui a intérêt à montrer l'ampleur de son usage interne mais publie aussi ici des limites ; le test d'Alana Goyal est informel, sur des problèmes de mathématiques, et elle dirige un fonds. Aucun chiffre externe indépendant.
- **Maturité** : Signal faible : les premières mesures des rendements décroissants des équipes d'agents apparaissent, chez un seul acteur.
- **Réutilisation** : post LinkedIn « 61 435 demandes d'autorisation en un jour : les agents ont inventé la bureaucratie » ; article OCTO sur l'agent comme produit, volet topologie des équipes d'agents et loi de Brooks ; table ronde sur la mesure de la productivité de l'IA.
