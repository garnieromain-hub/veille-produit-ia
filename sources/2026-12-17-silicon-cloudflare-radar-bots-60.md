# Les bots génèrent 60 % des requêtes HTML en 2026

**Référence** : la rédaction de Silicon.fr, 16 décembre 2026, article (compte rendu du bilan annuel Cloudflare Radar 2026 publié le même jour), https://www.silicon.fr/cloud-1370/cloudflare-radar-2026-les-bots-generent-60-des-requetes-html-231205

**Axe** : IA appliquée au produit

## 1. L'idée clé
En 2026, environ 60 % des requêtes HTML reçues par Cloudflare viennent de robots, et ceux-ci croissent bien plus vite que les humains (+94 % contre +27 % sur les sites à trafic stable). Les robots de collecte pour l'entraînement des modèles talonnent désormais l'indexation des moteurs de recherche, et Claude a dépassé ChatGPT parmi les agents IA qui consultent des pages pour le compte d'un utilisateur.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Leboncoin veut devenir la plateforme préférée des agents IA](2026-12-14-jdn-retourne-leboncoin-agents-ia.md) (l'agent comme canal de distribution, trafic encore impossible à mesurer), la fiche [Wysistat, AI Overviews et Discover](2026-11-27-siecle-digital-wysistat-ai-overviews-discover.md) (la baisse du trafic humain des médias) et la fiche [Cloudflare Everywhere](2026-12-16-lmi-cloudflare-everywhere-cpu-agents.md) (le même fournisseur, côté offre d'exécution des agents).
- **Une mesure de la part machine du web** : 60 % des requêtes HTML sont automatisées. Leboncoin disait ne pas pouvoir encore mesurer le trafic venu des agents ; Cloudflare fournit un ordre de grandeur à l'échelle de son réseau.
- **Les robots ne remplacent pas les humains, ils les dépassent en croissance** : +94 % contre +27 %. Le discours dominant parle de trafic humain qui s'effondre ; ici, le trafic humain croît encore, mais devient minoritaire.
- **L'entraînement des modèles au niveau de l'indexation** : en novembre, 18 % des requêtes de bots vérifiés pour l'entraînement contre 19 % pour l'indexation, après un dépassement dès février. La part de Google parmi les bots vérifiés recule de 37 % à 26 % au profit de Meta et d'Anthropic.
- **Les agents « à la demande » ont leur propre classement** : Claude capte en moyenne 50 % des requêtes d'agents IA au quatrième trimestre, après avoir dépassé ChatGPT en septembre. Un indicateur d'usage réel des agents, distinct des parts de marché déclarées.
- Le reste du bilan (Starlink, coupures d'Internet, routage, post-quantique) est hors périmètre de la veille.

## 3. Résumé
L'article ouvre sur les chiffres clés du bilan Cloudflare Radar : 60 % de requêtes HTML d'origine robotique, Claude premier agent IA, Starlink dans le top 5 des fournisseurs d'accès de 114 pays, 137 coupures d'Internet recensées, 73 % des connexions humaines protégées par le chiffrement post-quantique. Il pose ensuite le constat central : sur les sites à trafic stable, les requêtes automatisées progressent de 94 % en un an, contre 27 % pour les requêtes humaines. Première partie : chez les bots vérifiés, les robots d'indexation ont triplé leur part et pèsent 19 % des requêtes en novembre, juste devant les robots d'entraînement (18 %), qui avaient dépassé Googlebot dès février ; Google reste le premier émetteur mais passe de 37 % à 26 %, Meta et Anthropic augmentant leurs volumes. Pour les agents qui consultent des pages à la demande d'un utilisateur, Claude prend la tête. Les parties suivantes, hors périmètre, traitent de la percée de Starlink dans les pays aux réseaux terrestres lents, des coupures d'Internet (102 sur 137 dues à l'électricité, aux conflits ou aux gouvernements, dont 31 jours de perturbation de la région AWS des Émirats après des frappes iraniennes), puis du routage (ROA, ASPA) et du chiffrement post-quantique, dont Cloudflare avance la migration complète à fin 2027.

## 4. Citations et noms
**Citations** :
- « Les robots ne chassent pas les internautes du web : ils croissent plus vite. », Cloudflare, cité par Silicon.fr

**Noms cités** :
- *Cloudflare, Cloudflare Radar* : fournisseur de réseau et son observatoire, auteur du bilan annuel.
- *Claude (Anthropic)* : premier agent IA en volume de requêtes au T4 ; Anthropic augmente aussi ses volumes de collecte.
- *ChatGPT (OpenAI)* : dépassé par Claude en septembre.
- *Google, Googlebot* : premier émetteur de bots vérifiés, en recul.
- *Meta* : cité pour la hausse de ses volumes de collecte.
- *Starlink (SpaceX)* : fournisseur d'accès satellitaire, hors périmètre.
- *Amazon Web Services* : région des Émirats perturbée 31 jours, hors périmètre.
- *RPKI, ROA, ASPA* : mécanismes de sécurisation du routage, hors périmètre.

## 5. Mots-clés
agents IA, GEO, trafic web, données d'usage, collecte de données

## Lecture CPO
- **Implications** :
  - Pour un produit web, une majorité de requêtes ne vient plus d'humains : les métriques d'audience, de conversion et de capacité doivent distinguer trafic humain, robots de collecte et agents à la demande.
  - Les agents qui consultent des pages pour un utilisateur sont un canal à part entière (cf. Leboncoin) : décider ce qu'on leur expose, et par quelle interface (pages, API, MCP).
  - La collecte pour l'entraînement pèse autant que l'indexation : la politique d'accès aux contenus (bloquer, autoriser, monétiser) devient une décision produit et juridique, pas seulement technique.
- **Fiabilité** : données d'un acteur qui vend la protection contre les bots et la gestion de l'accès des robots, donc intérêt à souligner leur poids ; périmètre limité au réseau Cloudflare, méthodologie non détaillée dans l'article. Silicon.fr résume le bilan sans regard critique.
- **Maturité** : Tendance émergente : la part croissante des robots est mesurée sur un très large réseau, mais la répartition entre collecte, indexation et agents bouge d'un mois à l'autre.
- **Réutilisation** : post LinkedIn « 60 % du web lu par des machines » ; présentation client sur le GEO et l'agent comme canal ; argument dans un article OCTO sur la mesure d'audience à l'ère des agents.
