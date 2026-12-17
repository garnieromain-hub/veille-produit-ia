# Vibe coding : ce n'est pas la fin des éditeurs, c'est la fin des éditeurs fermés

**Référence** : Grégoire Leclercq (directeur général de MyUnisoft), InformatiqueNews, 16 décembre 2026, tribune libre, https://www.informatiquenews.fr/vibe-coding-cabinets-comptables-editeurs-ouverts-302360

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
Le vibe coding ne tue pas les éditeurs de logiciels comptables, il tue l'éditeur qui contrôle seul fonctionnalités, données et usages. La valeur se déplace vers un socle métier fiable et conforme, ouvert par API et MCP, sur lequel les cabinets branchent leurs propres assistants et applications.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Cannon-Brookes, la SaaSpocalypse vue comme statique](2026-12-14-jdn-cannon-brookes-saaspocalypse-statique.md) (un outil vibe-codé ne remplace pas un logiciel conforme, mais les agents via MCP pourraient dominer le trafic), la fiche [Hercules et le vibe coding en entreprise](2026-12-10-techcrunch-hercules-vibe-coding-entreprises.md) et la fiche [Haentjens sur l'hyperpersonnalisation du logiciel](2026-11-27-itsocial-haentjens-hyperpersonnalisation-logiciel.md).
Plaidoyer d'éditeur, proche de Cannon-Brookes sur le fond ; apports :
- **Un cas vertical réglementé** : la comptabilité (liasse conforme, intangibilité des écritures, FEC au sens de l'article A47 A-1 du LPF) montre concrètement ce que le prototype vibe-codé ne couvre pas : conformité, maintenance, sauvegardes, sécurité, responsabilité.
- **Trois modèles d'usage qui coexistent** : IA intégrée au logiciel, pilotage du logiciel depuis l'assistant choisi par le client (Claude, Copilot, ChatGPT via MCP), applications construites par le client sur les API. Cannon-Brookes concédait le deuxième ; ici l'éditeur en fait sa stratégie.
- **Le contournement comme risque de la fermeture** : sans accès propre aux données, les cabinets exportent le FEC ou des fichiers Excel vers des assistants grand public et testent sur données réelles. L'ouverture devient un argument de sécurité, pas seulement de marché.
- **Un « pacte » éditeur-client explicite** : l'éditeur garantit les fondations (données, règles, moteur fiscal, télédéclaration, sécurité), le cabinet expérimente sur données fictives, professionnalise avant déploiement et assume ses traitements.
- **Les tokens comme futur poste budgétaire** des cabinets, à côté de logiciels qui pèsent peu face à la masse salariale (affirmation non chiffrée).

## 3. Résumé
L'auteur part de la démocratisation du développement : un expert-comptable décrit un besoin à une IA et obtient en quelques heures un tableau de bord, un portail client ou un extracteur, sans attendre la feuille de route de l'éditeur. Il oppose aussitôt que le prototype n'est pas un logiciel professionnel : contraintes réglementaires (liasse, intangibilité, FEC), maintenance, sauvegardes, cybersécurité, responsabilité en cas d'erreur ou de fuite ; le vibe coding démocratise la conception, pas l'exploitation. Il en tire l'enjeu stratégique : ces applications périphériques ont besoin des données du logiciel métier, d'où des API documentées, l'interopérabilité (MCP), la gestion des droits et la traçabilité ; à défaut, les contournements prolifèrent (exports FEC, Excel envoyés à des assistants grand public). Il décrit trois modèles d'usage appelés à coexister, puis les profils qui porteront ces initiatives : collaborateurs curieux, spécialistes de la donnée, équipes IT des grands cabinets, plutôt que les associés. Il s'inquiète de la formation des juniors si la saisie et les rapprochements sont automatisés, et annonce que les tokens deviendront un poste de dépense à arbitrer. Il conclut sur un nouveau pacte entre éditeurs et cabinets et sur sa formule : le vibe coding « signe la fin des éditeurs fermés ». La tribune ne donne aucun chiffre.

## 4. Citations et noms
**Citations** :
- « Il signe la fin des éditeurs fermés. » (Grégoire Leclercq)

**Noms cités** :
- *Grégoire Leclercq* : directeur général de MyUnisoft, éditeur de logiciel comptable, auteur de la tribune.
- *MCP (Model Context Protocol)* : protocole cité comme moyen de piloter le logiciel depuis un assistant externe.
- *Claude, Copilot, ChatGPT* : assistants externes que les cabinets peuvent choisir.
- *Article A47 A-1 du LPF* : norme du fichier des écritures comptables (FEC), exemple de contrainte réglementaire.

## 5. Mots-clés
vibe coding, build vs buy, interopérabilité, éditeurs logiciels, coûts des tokens, talents juniors

## Lecture CPO
- **Implications** :
  - Pour un CPO d'éditeur : traiter l'API et le serveur MCP comme une surface produit à part entière (documentation, droits, traçabilité), pas comme une option technique ; la fermeture pousse les clients vers des contournements risqués.
  - Pour un DSI ou une direction métier : exiger de ses éditeurs un accès aux données et un bac à sable (données fictives) avant de laisser les équipes vibe-coder des applications périphériques.
  - Pour le portefeuille applicatif : prévoir un circuit de « professionnalisation » des applications construites par les métiers avant mise en production.
  - Ajouter la consommation de tokens aux lignes du business case des usages IA.
- **Fiabilité** : tribune d'un dirigeant d'éditeur qui a intérêt à défendre la place des éditeurs et à vendre l'ouverture comme différenciant ; aucun chiffre, aucune donnée client. Le raisonnement est cohérent et précis sur le réglementaire.
- **Maturité** : Tendance émergente : l'ouverture par MCP progresse chez les éditeurs, mais le « pacte » décrit reste une proposition.
- **Réutilisation** : post LinkedIn « ce n'est pas la fin des éditeurs, c'est la fin des éditeurs fermés » ; table ronde SaaSpocalypse, avec Cannon-Brookes ; présentation client sur la stratégie API et MCP d'un éditeur vertical.
