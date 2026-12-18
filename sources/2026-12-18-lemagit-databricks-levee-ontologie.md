# Databricks lève 4 milliards de dollars et libère son ontologie

**Référence** : Gaétan Raoul, LeMagIT, 17 décembre 2026, article d'actualité, https://www.lemagit.fr/actualites/366656037/Databricks-leve-4-milliards-de-dollars-et-libere-son-ontologie

**Axe** : Investissement tech (IA appliquée au produit)

## 1. L'idée clé
Databricks lève 4 Md$ à 236 Md$ de valorisation, repousse son introduction en Bourse et investit 3 Md$ en EMEA ; en parallèle, il verse dans l'open source Unity Ontology, une couche de contexte ontologique exposée aux agents par MCP. La bataille des plateformes de données se déplace vers la gouvernance du contexte et le pilotage des agents.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Crunchbase T3 2026](2026-11-13-crunchbase-q3-2026-capital-risque.md), où Databricks figurait parmi les plus grosses levées (5 Md$), et les fiches sur la couche de contexte ([Sacolick](2026-12-02-cio-sacolick-couche-contexte-ia.md), [Larmaraud et le socle de données](2026-12-15-lmi-larmaraud-palantir-socle-donnees.md)), qui posaient le besoin sans offre d'éditeur précise.
- **Une trajectoire de valorisation complète** : 62 Md$ (décembre 2024), 134 Md$ (décembre 2025), 190 Md$ (août 2026), 236 Md$ aujourd'hui, pour plus de 8 Md$ de revenus annualisés projetés (+70 %). L'IPO est repoussée faute de conditions de marché.
- **Une ontologie d'éditeur, ouverte et outillée pour les agents** : Unity Ontology (ex-Genie Ontology) extrait des « snippets » de connaissance (wiki, glossaires, Markdown), les fait valider par des humains, les classe par popularité (OntoRank), les type en RDF/OWL et les expose via un serveur MCP. La couche de contexte devient un produit concret, encore à l'état de prototype.
- **Un chiffrage du marché et un contrepoint** : Futurum prévoit 26,7 % de croissance annuelle des couches de contexte et sémantiques (9,3 Md$ en 2025, 38,4 Md$ en 2031) ; BARC US rappelle qu'une taxonomie ou un glossaire suffit souvent.
- **Un engagement chiffré en France** : 300 M$ sur 3 Md$ EMEA, environ 200 salariés avant-vente, et 90 % du CAC 40 revendiqués comme clients.

## 3. Résumé
L'article ouvre sur la levée : 4 Md$ menés par TPG, Clearlake, J.P. Morgan Asset Management et T. Rowe Price, avec a16z, BlackRock, Coatue et Insight Partners, à 236 Md$ de valorisation. Databricks projette plus de 8 Md$ de revenus annualisés, 70 % de croissance et 20 000 clients ; Ali Ghodsi repousse l'IPO sans l'exclure. Comparaison avec Snowflake, coté, qui vise 6,23 Md$ (+39 %) pour son exercice 2027, et rappel d'une polémique entre les deux CEO sur la revente de tokens, que Databricks chiffre à 10 % de ses revenus. Deuxième partie : 3 Md$ en EMEA sur trois ans, dont 300 M$ en France annoncés à Choose France, recrutements, 500 000 personnes formées d'ici 2030, et des clients français (Axa, Schneider Electric, Stellantis, TotalEnergies, Sodexo). Troisième partie, la plus technique : Unity Ontology, adossée à Unity Catalog et versée dans sa version open source, encore prototype. Elle transforme des fragments de connaissance en pages validées par des humains et organisées par domaines métiers, avec des pages typées compatibles RDF et OWL, un serveur MCP pour les agents tiers (chercher, lire, proposer des brouillons, la validation restant humaine) et un Ontology Manager en disponibilité générale. L'article confronte deux analystes, Bradley Shimmin (Futurum), qui juge l'automatisation de la couche de connaissance indispensable aux agents, et Kevin Petrie (BARC US), plus prudent. Conclusion : les éditeurs se différencieront moins sur les couches basses que sur la gouvernance et le pilotage des agents.

## 4. Citations et noms
**Citations** : pas de citation littérale marquante ; deux positions à reprendre en les attribuant : l'automatisation de la couche de connaissance est essentielle aux agents autonomes (Bradley Shimmin, Futurum Group) ; pour de nombreux cas d'usage, une taxonomie ou un glossaire suffit et une ontologie peut être excessive (Kevin Petrie, BARC US).

**Noms cités** :
- *Databricks* : plateforme de données et d'IA, auteur de la levée et de l'ontologie.
- *Ali Ghodsi* : CEO de Databricks, qui repousse l'IPO.
- *TPG, Clearlake, J.P. Morgan Asset Management, T. Rowe Price* : investisseurs qui mènent le tour ; *Andreessen Horowitz, BlackRock, Coatue, Insight Partners* : autres participants.
- *Snowflake* : concurrent coté, point de comparaison financier et porteur initial d'Apache Ossie.
- *Unity Catalog, Unity Ontology, OntoRank, Ontology Manager* : couche de gouvernance, couche ontologique, algorithme de classement et outil de gestion.
- *RDF, OWL, Apache Ossie, Open Knowledge Format* : standards sémantiques pris en charge ou prévus.
- *Microsoft, Starburst, Huwise, Google Cloud* : autres acteurs du marché des couches sémantiques.
- *Bradley Shimmin (Futurum Group), Kevin Petrie (BARC US)* : analystes, pour et contre.
- *Axa, Schneider Electric, Stellantis, TotalEnergies, Sodexo* : clients français cités.

## 5. Mots-clés
capital-risque, valorisation, couche de contexte, gestion des connaissances, gouvernance des données, agents IA

## Lecture CPO
- **Implications** :
  - Pour un CDO ou un DSI sur Databricks : la couche de contexte des agents peut s'adosser au catalogue existant ; tester le prototype sur un domaine métier avant d'acheter une couche sémantique séparée.
  - Ne pas viser l'ontologie par principe : commencer par un glossaire validé, n'ajouter de la sémantique formelle (RDF/OWL) que si les agents en ont besoin.
  - Le modèle « l'agent propose, l'humain valide » s'applique aussi à la connaissance de l'entreprise : prévoir des rôles de validation par domaine.
  - Côté investissement, la valorisation de Databricks confirme la concentration du capital sur quelques plateformes et l'attentisme sur les IPO.
- **Fiabilité** : article de presse spécialisée, chiffres financiers fournis par l'entreprise (valorisation déclarée, revenus projetés) ; prévision de marché Futurum sans méthodologie exposée ; ontologie décrite d'après l'éditeur, encore prototype ; licence non précisée.
- **Maturité** : Tendance émergente : les couches de contexte pour agents deviennent des produits d'éditeurs, mais restent en prototype et débattues.
- **Réutilisation** : présentation client sur la couche de contexte des agents (exemple d'offre concrète, à croiser avec Sacolick et Larmaraud) ; diapositive sur la concentration du capital-risque.
