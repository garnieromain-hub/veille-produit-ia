# Cloudflare veut rapprocher ses infrastructures des entreprises pour faire tourner les agents IA

**Référence** : Louise Costa, Le Monde Informatique, 15 décembre 2026, article (annonce d'offre et de contrat), https://www.lemondeinformatique.fr/donnees-ia/cloudflare-veut-rapprocher-ses-infrastructures-des-entreprises-pour-faire-tourner-les-agents-ia

**Axe** : Investissement tech (IA appliquée au produit)

## 1. L'idée clé
Les agents IA vont manquer de processeurs classiques, pas seulement de GPU : exécution de code, appels d'outils et d'API, gestion des sessions et des étapes de workflow consomment du CPU. Cloudflare en tire une offre, Cloudflare Everywhere, qui installe sa plateforme dans le cloud privé ou le datacenter des grandes entreprises, et défend des environnements d'exécution plus légers que les conteneurs.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [IDC, marché des serveurs au T3 2026](2026-12-15-silicon-idc-marche-serveurs-t3-2026.md) (les serveurs sans accélérateur bondissent de 102 %, tirés par l'inférence et l'agentique) et le discours dominant, qui ramène la contrainte de l'IA aux GPU.
- **Le CPU comme goulot des agents, dit par un fournisseur** : IDC constatait la hausse des serveurs sans accélérateur ; Cloudflare en fait un argument de pénurie (pas assez de CPU pour des centaines de millions, voire des milliards d'agents).
- **Un contrat qui chiffre la demande** : sept ans, plus de 8,6 Md$ avec un acteur américain de l'IA non nommé, dont 7,9 Md$ de capacité de calcul CPU et plus de 750 M$ de services cloud ; 45 % de la capacité livrée fin T2 2027.
- **Le coût par agent comme critère d'architecture** : une VM ou un conteneur par agent est jugé intenable à l'échelle ; Cloudflare pousse ses isolats (Workers) et son état persistant (Durable Objects). L'architecture d'exécution devient un levier du coût unitaire des agents.
- **Un « cloud chez soi » réservé aux grands comptes** : l'offre vise une sélection de grandes entreprises et d'entités souveraines, avec un ticket d'entrée élevé (environ 110 000 $ par serveur selon The Register).

## 3. Résumé
L'article part de l'avertissement de Cloudflare : l'industrie ne dispose pas d'assez de CPU pour faire tourner les agents autonomes, qui, contrairement à l'IA générative centrée sur les GPU, sollicitent les processeurs pour exécuter du code, appeler des outils et des API, gérer les sessions et enchaîner les étapes. Cloudflare présente en réponse Cloudflare Everywhere, qui permet d'exécuter une partie de sa plateforme dans le cloud privé ou le datacenter de l'entreprise, réservé à des grands comptes et entités souveraines sélectionnés. Un intertitre détaille l'argument d'architecture : une machine virtuelle ou un conteneur par agent n'est pas soutenable à grande échelle, d'où les Workers (code serverless dans des isolats légers) et les Durable Objects (persistance et état). L'article tempère ensuite : l'infrastructure sur site reste coûteuse. Les serveurs de 13e génération de Cloudflare embarquent un AMD EPYC Turin 9965 à 192 cœurs, 768 Go de DDR5, 24 To de NVMe et consomment environ 850 W ; The Register estime une configuration Dell comparable à environ 110 000 $, et Cloudflare n'a pas détaillé les prérequis de déploiement. Dernier point : le contrat annoncé le 14 décembre, sept ans pour plus de 8,6 Md$ avec un acteur américain de l'IA, dont 7,9 Md$ de calcul CPU, avec 45 % de la capacité livrée fin T2 2027 et la totalité fin 2027.

## 4. Citations et noms
**Citations** : rien de notable (aucune citation directe ; la position de Cloudflare est paraphrasée par la journaliste).

**Noms cités** :
- *Cloudflare* : fournisseur de réseau et de cloud, auteur de l'avertissement et de l'offre.
- *Cloudflare Everywhere* : offre d'exécution de la plateforme Cloudflare sur site ou en cloud privé.
- *Workers, Durable Objects* : environnement serverless en isolats et brique de persistance d'état de Cloudflare.
- *AMD EPYC Turin 9965* : processeur des serveurs de 13e génération de Cloudflare.
- *The Register* : source de l'estimation du coût d'un serveur (environ 110 000 $).
- *Dell* : configuration de référence pour cette estimation.
- *Acteur américain de l'IA non nommé* : client du contrat de 8,6 Md$.

## 5. Mots-clés
infrastructure IA, coût du calcul, inférence, agents IA, souveraineté

## Lecture CPO
- **Implications** :
  - Dans le business case d'un produit agentique, chiffrer le coût d'exécution hors modèle (CPU, sessions, appels d'outils) : le jeton n'est pas le seul compteur, et la contrainte de capacité pourrait se reporter sur le CPU.
  - Le choix d'architecture d'exécution (conteneur par agent ou environnement léger) pèse sur le coût unitaire et la capacité à passer à l'échelle : à arbitrer avec l'équipe plateforme avant de multiplier les agents.
  - Pour une DSI sensible à la souveraineté, une nouvelle option hybride apparaît, mais réservée aux grands comptes et coûteuse en matériel : à comparer aux clouds souverains.
- **Fiabilité** : l'argument de pénurie vient d'un fournisseur qui vend la capacité correspondante ; la seule estimation chiffrée indépendante est celle de The Register ; le client du contrat n'est pas nommé. Article factuel, sans voix extérieure.
- **Maturité** : Signal faible : la pénurie de CPU pour les agents est une thèse d'éditeur, recoupée seulement par les chiffres d'IDC ; l'offre est réservée à quelques clients sélectionnés.
- **Réutilisation** : présentation client DSI sur les coûts cachés des agents (CPU et exécution, en complément des tokens) ; post LinkedIn « après les GPU, les agents vont manquer de CPU ? » à croiser avec la fiche IDC.
