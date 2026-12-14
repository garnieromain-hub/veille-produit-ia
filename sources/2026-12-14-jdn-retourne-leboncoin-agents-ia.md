# Benjamin Retourné (Leboncoin) : « Nous voulons que Leboncoin devienne la plateforme préférée des agents IA »

**Référence** : Benjamin Polge, Journal du Net, 11 décembre 2026, entretien avec Benjamin Retourné, chief product officer de Leboncoin, https://www.journaldunet.com/intelligence-artificielle/1560199-nous-voulons-que-leboncoin-devienne-la-plateforme-preferee-des-agents-ia/

**Axe** : Product management (IA appliquée au produit)

## 1. L'idée clé
Pour Leboncoin, l'agent IA est un nouveau canal de distribution à conquérir : un seul serveur MCP, ouvert sur liste blanche, expose la recherche d'annonces à Dots (OpenAI) et à Muse (Meta), et le GEO devient la condition pour qu'un agent choisisse la plateforme. Le CPO reconnaît que le modèle publicitaire n'a pas encore de réponse et qu'il est trop tôt pour mesurer le trafic.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Salesforce et la monétisation du MCP](2026-12-05-lemagit-salesforce-mcp-monetisation-agents.md) (le MCP comme péage facturé par un éditeur B2B), la fiche [Les Mousquetaires, Carrefour et Walmart](2026-11-27-itsocial-mousquetaires-claude-bedrock.md) (passerelles d'agents dans le retail) et la fiche [Valiuz, trafic IA au Black Friday](2026-12-01-jdn-valiuz-trafic-ia-black-friday.md) (trafic venu des IA mesuré).
- **Le point de vue d'une plateforme grand public française, par son CPO** : l'ouverture aux agents est décrite comme une décision produit (un seul serveur MCP pour tous les agents, périmètre limité à la recherche et à la mise en relation), pas comme une offre technique ou un péage, à l'inverse de Salesforce.
- **La liste blanche comme modèle d'accès** : pas d'API ouverte à tous ; chaque agent est examiné, reçoit des quotas et une surveillance, et les données personnelles (téléphone, e-mail) ne sont jamais exposées. Une réponse concrète au risque de scraping.
- **Le trou dans le modèle publicitaire dit explicitement** : un agent ne voit pas la publicité ; le CPO se demande si la « visibilité premium » pourra exister dans un MCP. Les fiches précédentes parlaient de facturation des appels, pas de la perte des revenus d'audience.
- **Un démenti sur les chiffres** : il refuse d'annoncer un gain de trafic (« pas 20 % »), ce qui tempère les chiffres de trafic IA publiés ailleurs.
- **Le GEO comme prérequis à l'agent** : un agent privilégie les services qu'il connaît et auxquels il se connecte facilement ; GEO et SEO sont donc renforcés en 2027, portés par l'ingénierie.

## 3. Résumé
L'entretien part de l'arrivée de Leboncoin dans Dots, l'assistant personnel d'OpenAI, et dans Muse, l'assistant agentique de Meta. Benjamin Retourné explique que ce sont les deux plateformes qui ont sollicité Leboncoin, déjà présent dans les applications de ChatGPT depuis février 2026, date du lancement de son serveur MCP. Ce serveur unique expose la recherche d'annonces et sert indifféremment Dots et Muse ; la partie agentique (dialogue, orchestration) reste chez OpenAI et Meta. Les usages couverts sont la recherche et la mise en relation ; le paiement agentique n'est pas prévu à court terme. L'accès se fait sur liste blanche : demandes examinées une à une, quotas, surveillance de l'usage, aucune donnée personnelle exposée, pour des raisons de sécurité (bots, scraping) et de qualité de service. D'autres discussions sont en cours avec des acteurs français et européens, et Leboncoin a des relations avec Anthropic et, dans une moindre mesure, Perplexity. Le CPO reconnaît un problème de fond pour le modèle économique : un agent ne voit pas la publicité, et il se demande si elle réapparaîtra sous une autre forme dans les MCP. Il juge trop tôt pour chiffrer l'impact sur le trafic et dément une hausse de 20 %. Pour 2027, Leboncoin augmente ses investissements en GEO et SEO, portés par les équipes d'ingénierie, et prévoit un chantier important sur sa plateforme agentique, avec un objectif : « être là où sont les gens ».

## 4. Citations et noms
**Citations** :
- « Nous voulons être là où sont les gens et devenir la plateforme préférée des agents. » (Benjamin Retourné)
- « Mais je ne vais pas vous dire qu'on fait 20 % de trafic en plus, ce n'est pas vrai. » (Benjamin Retourné)
- « Demain, auront-ils la même visibilité premium dans un MCP ? » (Benjamin Retourné, sur les annonceurs)

**Noms cités** :
- *Benjamin Retourné* : CPO de Leboncoin, interviewé.
- *Benjamin Polge* : journaliste du JDN.
- *Leboncoin* : plateforme de petites annonces qui ouvre la recherche aux agents.
- *OpenAI, Dots* : assistant personnel d'OpenAI, qui a sollicité Leboncoin ; Leboncoin est aussi dans les applications ChatGPT depuis février 2026.
- *Meta, Muse* : assistant agentique de Meta, qui intègre Leboncoin.
- *Anthropic, Perplexity* : autres acteurs avec qui Leboncoin a des relations.
- *MCP (Model Context Protocol)* : protocole du serveur unique qui expose la recherche d'annonces.
- *GEO (generative engine optimization)* : référencement dans les moteurs d'IA, présenté comme complémentaire du MCP.

## 5. Mots-clés
commerce agentique, recherche ia, interopérabilité, modèle économique, agents IA, acquisition

## Lecture CPO
- **Implications** :
  - Décider ce qu'on expose aux agents est une décision de produit : périmètre (recherche, mise en relation, pas de paiement), données exclues, liste blanche et quotas.
  - Un seul serveur MCP pour tous les agents évite de multiplier les intégrations par plateforme ; c'est un choix d'architecture à reprendre.
  - Les produits financés par la publicité ou l'audience doivent revoir leur modèle économique avant que la part de trafic agentique ne grossisse.
  - Ajouter le GEO à la feuille de route : un agent ne sert que les services qu'il connaît.
- **Fiabilité** : parole d'un dirigeant sur sa propre stratégie, sans aucun chiffre d'usage ; son refus de gonfler le trafic est un signe d'honnêteté, mais rien n'est vérifiable.
- **Maturité** : Tendance émergente : l'ouverture aux agents se diffuse chez les grandes plateformes, mais sans mesure d'impact ni modèle économique stabilisé.
- **Réutilisation** : post LinkedIn « un agent ne voit pas la pub » ; présentation client sur la stratégie d'ouverture aux agents (périmètre, liste blanche, GEO), avec Salesforce et Walmart en contrepoint ; matière pour le thème « l'agent comme produit » (le service exposé à l'agent comme produit à part entière).
