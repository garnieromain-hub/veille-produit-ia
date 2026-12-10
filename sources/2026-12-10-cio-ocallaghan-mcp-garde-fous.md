# MCP carries no safeguards of its own (MCP n'apporte aucun garde-fou par lui-même)

**Référence** : Brenton O'Callaghan (CPO d'Avantra), CIO.com, 9 décembre 2026, tribune (opinion), https://www.cio.com/article/4257990/mcp-carries-no-safeguards-of-its-own.html

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
MCP relie les agents aux systèmes de l'entreprise mais ne limite en rien ce qu'ils y font : la spécification ne traite que l'authentification du client, et un agent connecté hérite des droits de la personne qui l'a branché. La sécurité relève donc de l'entreprise : partir du besoin métier, limiter les connexions, donner à chaque agent sa propre identité et commencer en lecture seule.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Skills over MCP](2026-11-26-venturebeat-skills-over-mcp.md) (approuver un serveur, c'est approuver ce qu'il dit à l'agent de faire), la fiche [F5 rachète Zenity](2026-12-08-itforbusiness-f5-zenity-securite-agents.md) (les droits d'accès ne suffisent plus, il faut le contexte de mission) et la fiche [Clusteria, shadow IA](2026-12-05-itforbusiness-clusteria-galy-shadow-ia.md).
- **Le problème des identifiants humains, posé simplement** : les droits ont été conçus pour des personnes qui hésitent et pèsent les conséquences ; un agent qui les hérite n'a pas ces freins (exemple : redémarrer un ERP de production et arrêter la supply chain).
- **Des chiffres sur l'écart de contrôle** : selon une enquête de Salt Security, 49,8 % des organisations ont constaté ou soupçonné une action non voulue d'un agent dans l'année, un tiers a découvert un serveur MCP non autorisé ou mal configuré, et seules 12,5 % savent retracer de bout en bout le parcours d'un agent.
- **Moins de connexions, pas plus** : face à des entreprises qui prévoient une vingtaine de serveurs MCP, l'auteur défend que deux suffisent pour un prestataire de services (santé des systèmes et ServiceNow) ; tout brancher brouille le contexte et multiplie les identifiants à protéger.
- **Les auditeurs déjà en avance** : ils demandent quels droits portent les agents et s'ils agissent seuls avec des identifiants humains ; la responsabilité reste au propriétaire de l'application.
- **Une « amnistie » du shadow AI** : recenser en 30 à 60 jours, en langage métier, toutes les connexions, puis les adopter, les centraliser ou les supprimer.

## 3. Résumé
L'auteur part d'une idée répandue chez les DSI : des protocoles comme MCP seraient sûrs par défaut. Il soutient l'inverse. Premier temps, « un agent n'est pas plus sûr que ses identifiants » : la spécification ne couvre que l'authentification du client, l'agent connecté porte les droits de celui qui l'a branché, alors que ces droits ont été conçus pour des humains ; selon Salt Security, 49,8 % des organisations ont constaté ou soupçonné une action non voulue ou non autorisée d'un agent dans l'année. Il ajoute l'injection de prompt (une consigne cachée dans un ticket de support peut faire arrêter un système ou exfiltrer la paie) et le shadow AI : la plupart des grandes plateformes proposent un serveur MCP, les équipes les branchent plus vite que l'IT ne les suit, et un tiers des organisations a découvert un serveur non autorisé ou mal configuré, un enjeu fort pour les secteurs réglementés et les certifiés ISO 27001. Deuxième temps, « partir du problème métier » : des éditeurs vendent des serveurs MCP et certaines entreprises veulent en brancher une vingtaine ; pour un prestataire, deux suffisent. Troisième temps, les auditeurs interrogent déjà les droits des agents et exigent une trace de ce que l'agent a vu, décidé, tenté et obtenu ; seules 12,5 % des organisations savent la produire. Quatrième temps, cinq recommandations : une identité propre par agent calquée sur un rôle humain, avec validation humaine des actions à fort impact ; commencer en lecture seule et élargir un workflow validé à la fois ; faire signer les accès par le métier ; organiser une amnistie du shadow AI ; exiger des éditeurs des droits par agent et des journaux qui capturent le raisonnement. Il évoque enfin la pression contractuelle : les appels d'offres exigent des baisses d'effort par l'IA, un prestataire automatise 10 à 12 % de son service quand son client vise 50 % en deux ans. Conclusion : MCP est une porte vers tout ce que les identifiants connectés atteignent.

## 4. Citations et noms
**Citations** :
- MCP est « une porte » vers tout ce que les identifiants connectés permettent d'atteindre (« a door »), Brenton O'Callaghan (formule résumée, seul le mot est cité tel quel).

**Noms cités** :
- *Brenton O'Callaghan, Avantra* : auteur, CPO d'un éditeur d'automatisation des opérations SAP.
- *Model Context Protocol (MCP)* : protocole de connexion des agents, objet de la tribune.
- *Salt Security* : source des enquêtes citées (49,8 %, un tiers, 12,5 %).
- *ServiceNow* : l'un des deux seuls systèmes qu'un prestataire a besoin de connecter, selon l'auteur.
- *ISO 27001* : certification pour laquelle le shadow AI pose un problème.
- *Injection de prompt, shadow AI* : risques développés dans l'article.

## 5. Mots-clés
agents IA, sécurité, gouvernance IA, autonomie des agents, humain dans la boucle, interopérabilité

## Lecture CPO
- **Implications** :
  - Pour tout produit agentique, la gestion des identités et des droits de l'agent fait partie du design produit, pas d'une couche de sécurité ajoutée après : une identité par agent, calquée sur un rôle.
  - Dans le portefeuille de cas d'usage agentiques, démarrer en lecture seule (observer, recommander) et élargir workflow par workflow donne une feuille de route d'autonomie lisible pour le comex et les auditeurs.
  - Faire signer par le propriétaire métier ce que chaque agent peut toucher, et ajouter la traçabilité du raisonnement aux exigences des appels d'offres.
- **Fiabilité** : tribune du CPO d'un éditeur (Avantra) qui vend de l'automatisation des opérations SAP, donc conflit d'intérêts sur le thème de l'automatisation maîtrisée, même sans promotion directe ; chiffres tirés d'une enquête d'un éditeur de sécurité (Salt Security), méthodologie non détaillée.
- **Maturité** : Tendance émergente : la sécurité des connexions MCP et des identités d'agents est discutée partout, les pratiques (identité par agent, amnistie) commencent à peine.
- **Réutilisation** : présentation client « cinq règles avant de brancher un serveur MCP » ; post LinkedIn sur le chiffre de 12,5 % d'organisations capables de retracer un agent ; article OCTO sur l'agent comme produit, section identité et droits.
