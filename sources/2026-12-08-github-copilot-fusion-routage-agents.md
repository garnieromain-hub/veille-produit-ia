# Copilot Fusion: #1 among coding agents at one-third the cost

**Référence** : GitHub Staff (contributeurs cités : Aashna Garg, Shengyu Fu, Carlos Castro, Siddharth Singha Roy, Andy Salerno), GitHub Blog, 7 décembre 2026, article d'annonce produit avec résultats de benchmarks, https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/

**Axe** : IA appliquée au produit (Investissement tech)

**Avertissement** : cette fiche a été rédigée par un modèle d'IA développé par Anthropic, dont les produits (Claude Code, Opus 5.5, Fable 5.2) sont les points de comparaison de l'article. Les chiffres sont repris de GitHub, sans interprétation ajoutée ; Romain doit les relire avant toute réutilisation publique.

## 1. L'idée clé
Dans une tâche de code agentique, la plupart des centaines d'appels au modèle sont routiniers et quelques-uns décident du succès. Copilot Fusion choisit pour chaque tour le modèle, le schéma de travail et l'effort de raisonnement, et obtient ainsi les résultats des meilleurs agents pour environ un tiers de leur coût.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [OCTO Boucard sur le modèle et l'effort de raisonnement](2026-11-20-octo-boucard-effort-raisonnement-agents.md) (allouer modèle et effort agent par agent, à la main), la fiche [Databricks sur la fidélité aux modèles](2026-11-20-bdm-databricks-fidelite-modeles-ia.md) (routage de modèles) et la fiche [Uber sur le budget IA des agents de code](2026-11-20-uber-budget-ia-reglages-agents-code.md) (réglages pour maîtriser la facture).
- **Le routage devient un produit éditeur, tour par tour** : là où Boucard proposait une grille à appliquer soi-même, Fusion automatise le choix entre trois schémas (un seul modèle ; brouillon d'un modèle léger noté de 1 à 5 par un juge, repris par un modèle plus fort sous 3 ; critique par jusqu'à trois modèles d'une autre famille).
- **Le coût caché du changement de modèle** : changer de modèle refacture tout l'historique, car le cache ne suit pas (lecture en cache facturée environ un dixième du prix). La télémétrie montrait environ 1 tour sur 10 en cache complet quand les rôles changeaient de modèle, contre près de 9 sur 10 avec un seul modèle. D'où un modèle « racine » qui garde la conversation, ce qui a ramené les changements de 52 % à 37 % des tours.
- **Des leçons négatives publiées** : sur les tâches conversationnelles multi-tours, aucun schéma ne bat le meilleur modèle seul ; un routeur appris prometteur hors ligne a fait baisser l'engagement en ligne, car sa récompense ignorait les effets de quota. Rare dans une annonce d'éditeur.
- **Un classement indépendant chiffré** : premier sur 17 agents à l'Artificial Analysis Coding Agent Index v2.1 (score 60, 4,13 $ par tâche), contre 58 et 12,61 $ pour Claude Code avec Opus 5.5 ; 71,2 % sur Terminal-Bench 4.1 pour 2 000 $ d'évaluation, contre 4 700 $ (Opus 5.5) et 16 500 $ (Fable 5.2).

## 3. Résumé
L'article part du problème : une tâche de code d'une heure peut impliquer des centaines d'appels au modèle ; tout confier au modèle le plus fort coûte trop cher, tout confier à un modèle économique fait échouer les étapes difficiles. Copilot Fusion, issu de la préversion de recherche Project HydraFusion, est désormais disponible sur toutes les offres Copilot, avec trois niveaux d'effort (Standard pour les modifications courantes, High pour les fonctionnalités et le débogage, Max pour les refontes, migrations et tâches terminal difficiles, avec plus de 150 plans possibles). Chaque tour reçoit un plan selon trois schémas : un seul modèle (la majorité des tours), une cascade avec juge, ou une critique croisée. L'article détaille ensuite le coût du changement de modèle lié au cache, et la réponse : un modèle racine qui possède la conversation, des juges et critiques qui ne font que commenter, un changement seulement quand la tâche le justifie. Réévaluer le routage à partir des derniers messages de l'utilisateur, et pas du seul dernier, a réduit l'abandon de 10,5 % pour un coût en hausse de 7 % (expérience en ligne dans Copilot CLI). Côté production, les politiques sont des fichiers de données versionnés, les plans sont vérifiés selon la disponibilité des modèles avec repli sur un modèle sain, les administrateurs choisissent les modèles autorisés et chaque repli est journalisé. Viennent les leçons (schémas utiles surtout sur les tâches longues et vérifiables, planificateurs appris meilleurs que les règles écrites à la main, routeur appris qui échoue en ligne), puis les résultats indépendants d'Artificial Analysis et de Terminal-Bench. L'article conclut sur la disponibilité : sélection dans le choix de modèle, facturation au tarif de chaque modèle utilisé, 30 % de remise jusqu'au 31 décembre 2026, et un témoignage d'AT&T sur l'efficacité en tokens.

## 4. Citations et noms
**Citations** :
- « GitHub Copilot Fusion Standard a amélioré l'efficacité en tokens chez AT&T » (« GitHub Copilot Fusion Standard has improved token efficiency across AT&T »), Hari Pokhrel, Principal Software Engineer chez AT&T (début de la citation).

**Noms cités** :
- *GitHub, Microsoft, Copilot, Copilot CLI* : éditeur et produits concernés.
- *Copilot Fusion (Standard, High, Max), Project HydraFusion* : le produit annoncé et sa préversion de recherche.
- *Single, Cascade, Critique* : les trois schémas de travail possibles pour un tour.
- *Artificial Analysis Coding Agent Index v2.1* : classement indépendant d'agents complets (modèle et harnais), pondérant Terminal-Bench 4.1, FrontierCode-AA 2.0 et SWE-Atlas-QnA-AA.
- *Terminal-Bench 4.1 (tbench.ai)* : classement officiel sur les tâches en terminal.
- *Claude Code (Opus 5.5, Fable 5.2), Antigravity CLI (Gemini 4 Neon), Devin Fusion (Opus 5.5 et GPT-6 Luna)* : agents concurrents comparés.
- *AT&T, Hari Pokhrel* : client témoin.

## 5. Mots-clés
routage de modèles, coûts des tokens, harnais agentique, agents IA, evals, FinOps

## Lecture CPO
- **Implications** :
  - Pour une DSI qui négocie ses outils de code : le coût par tâche, et non le prix du modèle, devient le bon indicateur de comparaison ; demander aux éditeurs ce chiffre, cache compris.
  - Pour une équipe qui construit ses propres agents : garder un modèle principal pour la conversation et réserver les modèles forts à la critique ou à la reprise, afin de préserver le cache ; ne pas croire qu'un routeur validé hors ligne tiendra en production.
  - Le routage multi-modèles automatique réduit la dépendance à un fournisseur unique, mais déplace la dépendance vers l'éditeur de l'orchestrateur : à intégrer dans l'arbitrage build vs buy.
- **Fiabilité** : annonce d'éditeur, avec intérêt commercial direct ; les benchmarks sont toutefois externes (Artificial Analysis, Terminal-Bench) et la méthode est décrite. Les chiffres d'expériences en ligne (52 % à 37 %, -10,5 % d'abandon) sont internes et non vérifiables. Conflit d'intérêts du rédacteur de la fiche signalé en tête.
- **Maturité** : Tendance émergente : le routage par tour devient un produit généralisé chez un grand éditeur, après des réglages manuels documentés chez Uber ou OCTO.
- **Réutilisation** : article OCTO sur l'économie des agents de code (avec les fiches Boucard et Uber) ; post LinkedIn « Le bon modèle n'existe pas, le bon routage si » ; présentation client DSI sur la comparaison des outils par coût par tâche.
