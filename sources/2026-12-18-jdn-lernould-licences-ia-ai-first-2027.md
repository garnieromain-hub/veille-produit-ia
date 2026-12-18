# En 2027, distribuer des licences IA ne suffira plus pour se dire AI-First

**Référence** : Xavier Lernould (chroniqueur, dirigeant tech), Journal du Net, 17 décembre 2026, chronique, https://www.journaldunet.com/intelligence-artificielle/1560567-en-2027-distribuer-des-licences-ia-ne-suffira-plus-pour-se-dire-ai-first/

**Axe** : Transformation des entreprises (Product management)

## 1. L'idée clé
Être « AI-First » ne se mesure pas au nombre de licences distribuées mais à la maîtrise de ce qui part en production. En 2027, les directions tech, produit et financières devront partager les mêmes indicateurs (stabilité en production, coût d'inférence rapporté à la marge, conformité, rythme réel de livraison) et faire trois arbitrages : un référentiel d'AI Fluency, la séparation entre fabrique logicielle et produit, un nouveau rôle pour les partenaires externes.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Dompé, le goulot passe à l'amont et à l'aval du SDLC](2026-12-05-octo-dompe-goulot-amont-aval-sdlc.md) (la revue devient le goulot), la fiche [Numeum et Xerfi, marges des ESN sous pression](2026-12-09-lmi-numeum-xerfi-marges-sous-pression.md), et le discours dominant qui mesure la transformation IA au taux d'équipement et d'adoption.
- **Le coût de la revue chiffré à partir des métriques DORA** : selon une étude 115K (novembre 2026), dans le quart supérieur des cas les revues sont jusqu'à cinq fois plus longues et des reprises apparaissent 30 à 90 jours après la mise en production. Dompé décrivait le déplacement du goulot ; ici on a un ordre de grandeur et un effet retard.
- **L'agent qui surdimensionne l'infrastructure** : sans revue d'architecture, les agents choisissent un serveur permanent là où du serverless suffirait. Un coût caché de l'IA rarement cité, qui relie qualité du code et FinOps.
- **Une prime de valorisation associée au niveau d'IA** : le fonds 115K classe les entreprises en AI-Enabled, AI-Enhanced et AI-Native, ce dernier niveau captant un à trois points de multiple de chiffre d'affaires en plus. Le sujet passe des équipes à la valorisation de l'entreprise.
- **Un écart de gains selon le secteur** : deux à trois mises en production par ingénieur et par jour sur une plateforme C2C grand public, contre environ 20 % de gain net dans le médical ou le nucléaire, où la double relecture humaine est obligatoire. Utile contre les promesses de gains uniformes.
- **La gouvernance IA comme coût de transaction** : selon la grille KPMG « AI Due Diligence », un défaut de gouvernance peut allonger une audit d'investissement de 30 à 45 jours.

## 3. Résumé
L'auteur ouvre sur les plus de 700 manuscrits mathématiques générés par IA publiés par OpenAI sur GitHub en octobre 2026, dont le médaillé Fields Hugo Duminil-Copin a interrogé la fiabilité : produire vite ne dispense pas de vérifier. Il constate que presque tous les dirigeants tech et data se disent « AI-First », alors que le panorama Numeum et KPMG d'octobre 2026 montre que 26 % des organisations en sont encore aux outils individuels sans cadre commun et que seules 6 % des grandes entreprises et ETI (8 % des PME) proposent des formations avancées. Il rappelle qu'un modèle génératif est probabiliste, contrairement à un compilateur, et qu'une hypothèse fausse se propage dans tout le code ; il relit lui-même les contrats qu'une IA lui pré-structure. Il cite ensuite l'étude 115K sur les métriques DORA (revue comme frein, reprises tardives, infrastructure surdimensionnée par les agents) et le passage de l'AI Literacy à l'AI Fluency, avec la grille AI-Enabled, AI-Enhanced, AI-Native. Sur le vibe coding, il distingue générer une application et tenir un produit durable, compare les gains d'un acteur C2C et ceux des secteurs régulés (seuil franchi par 38 % des acteurs selon Numeum et KPMG), et plaide pour le retour des profils complets qui gardent la main sur les choix techniques. Côté sociétés de services, 58 % des dirigeants anticipent un fort impact sur leur modèle et 62 % voient monter le conseil amont. Il termine par trois arbitrages pour 2027 : un référentiel d'AI Fluency (l'esprit critique et la responsabilité passent devant la maîtrise des outils, 39 % contre 17 %), la séparation entre fabrique logicielle (AI-DLC : plans d'exécution, règles partagées, tests automatisés) et produit ouvert aux agents via des serveurs MCP, et des partenaires recentrés sur le cadrage d'architecture, la modernisation de l'existant, l'IA générative branchée sur les données propres et le transfert de compétences. Conclusion : tech, produit et finance suivront les mêmes indicateurs.

## 4. Citations et noms
**Citations** :
- « La question ne sera plus d'équiper les équipes, mais de maîtriser ce qui part en production », Xavier Lernould.
- « Même sur des raisonnements formels, produire vite ne dispense pas de vérifier », Xavier Lernould.
- « Seul le contrat signé m'engage, jamais les instructions que j'ai saisies », Xavier Lernould.

**Noms cités** :
- *Xavier Lernould* : auteur, dirigeant tech, chroniqueur au Journal du Net.
- *OpenAI* : publication de plus de 700 manuscrits mathématiques générés par IA, exemple d'ouverture.
- *Hugo Duminil-Copin* : médaillé Fields, qui a alerté sur la fiabilité de ces manuscrits.
- *Numeum et KPMG* : panorama d'octobre 2026, source de la plupart des pourcentages.
- *115K* : fonds cité pour une étude sur les métriques DORA (novembre 2026) et la grille AI-Enabled, AI-Enhanced, AI-Native.
- *DORA* : métriques de performance de livraison logicielle utilisées par l'étude.
- *KPMG « AI Due Diligence »* : grille d'audit d'investissement, source des 30 à 45 jours.
- *AI Literacy, AI Fluency* : passage de la connaissance des outils à leur usage critique et responsable.
- *AI-DLC* : cycle de développement logiciel outillé par l'IA (plans d'exécution, règles partagées, tests).
- *MCP* : protocole par lequel le produit s'ouvre aux agents.

## 5. Mots-clés
adoption ia, revue de code, compétences, gouvernance ia, mesure de la valeur, vibe coding

## Lecture CPO
- **Implications** :
  - Arrêter de piloter la transformation au taux de licences : mettre au tableau de bord commun produit, tech et finance la stabilité en production, le coût d'inférence rapporté à la marge et le rythme réel de livraison.
  - Distinguer deux chantiers dans la feuille de route : outiller la fabrique (AI-DLC) et ouvrir le produit aux agents (MCP). Ce ne sont ni les mêmes équipes ni les mêmes indicateurs.
  - Mesurer les reprises à 30-90 jours : le gain de vitesse peut se payer plus tard, hors du sprint où il est compté.
  - Dans un référentiel de compétences PM, l'esprit critique et la responsabilité pèsent plus que la maîtrise des outils.
- **Fiabilité** : chronique d'un dirigeant tech (intérêt possible dans le conseil ou l'investissement, non précisé). Chiffres attribués à Numeum et KPMG, à 115K et à KPMG, sans lien ni méthodologie ; les exemples C2C et médical ne sont pas nommés.
- **Maturité** : Tendance émergente : le passage de l'adoption à la maîtrise en production fait consensus, mais les indicateurs et la grille AI-Native restent des propositions.
- **Réutilisation** : post LinkedIn « Des licences ne font pas une entreprise AI-First » ; présentation client DSI et CFO sur un tableau de bord commun ; table ronde sur la revue comme nouveau goulot avec la fiche Dompé.
