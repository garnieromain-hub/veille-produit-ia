# Les tableaux de bord vont-ils finir par disparaître ?

**Référence** : Thierry Derouet, InformatiqueNews, 31 décembre 2026, analyse (série « Les signaux de 2026 », signal 31 sur 63), https://www.informatiquenews.fr/business-intelligence-tableaux-de-bord-agents-ia-307890

**Axe** : IA appliquée au produit (Portefeuille numérique)

## 1. L'idée clé
L'IA change la façon d'interroger les chiffres, mais ne dispense pas de les regarder ensemble : le tableau de bord ne disparaît pas, il devient le point de départ commun d'où chacun interroge un agent. Le vrai chantier de 2027 n'est pas de remplacer les rapports par des agents, mais de s'accorder sur des définitions d'indicateurs partagées, historisées et vérifiables.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [L'ERP sans écran](2026-12-25-informatiquenews-derouet-erp-sans-ecran-agents.md) (même auteur, même série : l'agent contourne l'interface, mais les règles restent dans l'ERP) et le discours dominant des éditeurs BI en 2026 (« l'agent proactif remplace le tableau de bord »).
- **Le revirement de Snowflake comme preuve** : annoncé en juin comme remplaçant du tableau de bord, l'agent CoWork intègre en novembre… des tableaux de bord. L'auteur en fait le symbole d'un retour à la vue partagée.
- **Le tableau de bord montre ce qu'on n'a pas pensé à demander** : un agent interrogé ne répond qu'à la question posée (exemple du directeur commercial qui rate la baisse de marge), alors que le récit éditeur mise sur la question en langage naturel.
- **Le modèle sémantique devient la pièce maîtresse** : la même logique que pour l'ERP s'applique à la BI, les définitions métier (période, consolidation, périmètre) doivent rester dans une couche de référence que les agents consomment, y compris via MCP.

## 3. Résumé
L'article part d'un paradoxe : Snowflake voulait en juin remplacer le tableau de bord par un agent proactif, CoWork, puis a annoncé en novembre des Dashboards à l'intérieur de ce même agent. Derouet retrace l'année : en février, Qlik ouvre son analytique à des assistants tiers (analytique agentique, serveur MCP) ; en avril, le catalogue de données devient une infrastructure de travail pour les agents ; en juin, CoWork promet de détecter les écarts avant la demande ; en septembre, Google transforme des données de tableur en application interactive ; en octobre, Microsoft génère à Paris une interface comparant trois scénarios de lancement commercial ; en novembre, les Dashboards de CoWork arrivent en préversion publique, et Tableau permet d'interroger ses données dans Teams. L'auteur rappelle l'intérêt d'un tableau de bord : révéler ce qu'on n'a pas pensé à demander, comme une baisse de marge simultanée à la hausse des ventes, que l'agent ne signale que s'il a reçu la mission de surveiller les deux. Deuxième partie : qui garantit que l'on parle des mêmes chiffres ? Microsoft détaille le 15 décembre quatre façons d'exploiter un même modèle sémantique Power BI, depuis ses assistants ou via MCP ; « quel est notre chiffre d'affaires ? » suppose de fixer période, règles de consolidation et périmètre autorisé ; Databricks insiste sur le partage des définitions métier, SAS sur la distinction entre langage et décision. Conclusion : en 2027, DSI et DAF pourront supprimer des rapports redondants, mais devront conserver des indicateurs de référence, historiser leurs définitions et vérifier les réponses des agents.

## 4. Citations et noms
**Citations** :
- « L'IA change la manière d'interroger les chiffres, mais ne dispense pas de les regarder ensemble. », Thierry Derouet

**Noms cités** :
- *Snowflake (CoWork, Dashboards)* : fil rouge, de l'agent qui remplace le tableau de bord au tableau de bord dans l'agent.
- *Loïc Duval* : journaliste d'InformatiqueNews, auteur de l'article de juin sur les ambitions de CoWork.
- *Qlik* : ouvre en février son analytique aux assistants tiers, avec un serveur MCP.
- *Google* : transforme des données de tableur en application interactive.
- *Microsoft (Power BI)* : génération d'interfaces de scénarios ; quatre usages d'un même modèle sémantique, dont MCP.
- *Tableau* : partage de graphiques et interrogation des données dans Teams.
- *Guillaume Brandenburg (Databricks)* : plaide pour le partage des définitions métier.
- *SAS* : rappelle qu'il faut distinguer le langage de la décision.

## 5. Mots-clés
agents IA, données, gouvernance des données, mesure de la valeur, rationalisation applicative

## Lecture CPO
- **Implications** :
  - Avant de promettre un « agent analyste », vérifier que les indicateurs clés ont une définition unique, versionnée et exposée aux agents (modèle sémantique).
  - Garder un tableau de bord partagé comme rituel de décision collectif ; l'agent sert à creuser les écarts, pas à remplacer la vue commune.
  - Donner aux agents de surveillance des missions explicites (quels indicateurs croiser), faute de quoi ils ne signalent que ce qu'on leur demande.
  - Pour le pilotage de portefeuille : l'occasion de rationaliser les rapports redondants, sans supprimer les indicateurs de référence.
- **Fiabilité** : analyse courte d'un journaliste, fondée sur des annonces d'éditeurs et des articles du même média ; aucune donnée chiffrée ni retour d'expérience client.
- **Maturité** : Tendance émergente : tous les éditeurs BI ont livré des fonctions agentiques en 2026, mais la réorganisation des usages autour du modèle sémantique commence seulement.
- **Réutilisation** : post LinkedIn « L'agent ne tue pas le tableau de bord, il tue les définitions floues » ; présentation client DSI/DAF sur la gouvernance des indicateurs à l'ère des agents, avec la fiche sur l'ERP sans écran.
