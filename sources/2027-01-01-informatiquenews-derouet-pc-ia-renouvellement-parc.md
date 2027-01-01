# Avons-nous vraiment besoin de renouveler tous nos ordinateurs pour l'IA ?

**Référence** : Thierry Derouet, InformatiqueNews, 31 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 33), https://www.informatiquenews.fr/pc-ia-local-renouveler-parc-dsi-307886

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
La présence d'un accélérateur IA (NPU) ne justifie pas à elle seule de remplacer un poste de travail. Avec des composants plus chers, une DSI doit séparer les usages qui exigent vraiment un calcul local de ceux qui tourneront très bien sur le parc actuel ou dans le cloud, et ne renouveler par anticipation que là où le gain est mesurable.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Windows, macOS, Android : la nouvelle bataille du poste de travail](2026-12-24-informatiquenews-derouet-bataille-poste-de-travail.md), du même auteur, qui posait déjà la question « quels usages justifient du calcul local », et la fiche [Amazon Quick et la bureautique agentique](2026-12-02-itforbusiness-amazon-quick-bureautique-agentique.md), qui présente l'exécution hybride sur PC IA comme un levier pour réduire tokens et latence. Redite partielle de la fiche du 24 décembre ; seuls apports :
- **Une liste de contrôle en cinq points avant tout achat** : support de l'OS et sécurité, applications qui utilisent vraiment le NPU, comparaison locale contre distante sur les mêmes tâches, mesure de l'autonomie, de la latence, de la qualité et du coût complet, renouvellement anticipé réservé aux usages justifiés. La fiche précédente posait la question sans méthode.
- **Le seuil technique rendu explicite** : selon Microsoft, un Copilot+ PC a un NPU d'au moins 40 TOPS et 16 Go de mémoire, mais un assistant qui interroge un modèle distant n'a pas besoin de NPU, et le nombre de TOPS ne suffit pas pour décider.
- **Un calendrier de marché repoussé** : Gartner (février 2026) décale à 2028 le passage de 50 % de PC IA dans le parc, à cause du prix des composants, et prévoit (11 décembre) un recul des terminaux en 2027 avant une reprise en 2028. Le renouvellement de 2026 était tiré par la fin du support de Windows 10, pas par l'IA locale.

## 3. Résumé
L'auteur rappelle qu'en janvier, le média décrivait un marché du PC tiré par la fin du support standard de Windows 10, donc par la sécurité et non par l'IA. Il cite ensuite Gartner : la hausse du prix des composants repousse à 2028 le seuil de 50 % de PC IA, et le marché des terminaux reculera en 2027. Il explique à quoi sert le NPU : exécuter des tâches d'IA en consommant moins qu'un processeur généraliste (sous-titrage, traitement du son, analyse locale de documents, certaines fonctions de vision). Le guide de Microsoft distingue accélération locale, autres matériels et cloud : un assistant qui appelle un modèle distant n'a pas besoin de NPU, et un petit modèle local ne remplace pas un grand modèle hébergé. L'exécution locale se justifie hors connexion, pour maîtriser la latence ou traiter des données sensibles, à condition de vérifier que l'application fonctionne vraiment sans service externe. Il cite une tribune d'Asus (juillet) sur la difficulté de concilier renouvellement, hausse des coûts et exigences environnementales. Il conclut par une liste de contrôle en cinq points et un conseil : tester les applications sur les postes existants, puis équiper d'abord les métiers où le gain se mesure.

## 4. Citations et noms
**Citations** :
- « La présence d'un accélérateur IA ne justifie pas à elle seule le renouvellement d'un poste de travail. », Thierry Derouet
- « Il serait pour le moins paradoxal de jeter des ordinateurs encore utilisables », Thierry Derouet

**Noms cités** :
- *Microsoft (Copilot+ PC, guide de choix des solutions IA sous Windows)* : fixe le seuil de 40 TOPS et 16 Go, et distingue exécution locale, autres matériels et cloud.
- *Gartner* : prévisions sur la pénétration des PC IA (50 % repoussé à 2028) et sur le marché des terminaux (recul en 2027).
- *Asus* : tribune de juillet sur le renouvellement, les coûts et l'environnement.
- *NPU (unité de traitement neuronal)* : accélérateur d'IA local, objet du débat.

## 5. Mots-clés
poste de travail, budgets IT, achats IT, coût total de possession, infrastructure IA, sobriété numérique

## Lecture CPO
- **Implications** :
  - Pour une DSI, traiter le renouvellement du parc comme un arbitrage de portefeuille : une décision par population métier, fondée sur des tests d'usages réels, et non un renouvellement global au nom de l'IA.
  - Pour une équipe produit qui conçoit un outil interne ou un agent, documenter ce qui exige réellement un calcul local (hors connexion, latence, données sensibles) : c'est ce qui justifiera ou non l'achat de postes.
  - La liste de contrôle en cinq points peut être reprise telle quelle dans un dossier de décision d'achat.
- **Fiabilité** : journaliste spécialisé, sans intérêt commercial apparent ; article court ; seule la source Microsoft est liée, les prévisions Gartner et la tribune Asus sont citées sans détail. Pas de retour d'entreprise ni de calcul de coût complet.
- **Maturité** : Tendance émergente : les PC IA sont en vente, mais leur adoption est repoussée à 2028 et peu d'applications d'entreprise exploitent le NPU.
- **Réutilisation** : présentation client DSI sur les arbitrages budgétaires 2027 (avec la fiche du 24 décembre) ; post LinkedIn « ne pas renouveler son parc pour un sigle ».
