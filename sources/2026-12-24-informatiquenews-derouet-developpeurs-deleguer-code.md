# 2026, l'année où les développeurs ont commencé à déléguer le code

**Référence** : Thierry Derouet, InformatiqueNews, 23 décembre 2026, article de synthèse (série « Les signaux de 2026 », signal 8 sur 63 ; « Recherche assistée par IA, vérification et validation humaines par la rédaction », selon le média), https://www.informatiquenews.fr/developpeurs-deleguer-code-agents-ia-2026-307796

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
En 2026, les outils de développement (Claude Code, Codex, Cursor, Mistral, Google Antigravity) sont passés de l'assistance à la prise en charge de tâches entières, puis à la coordination d'agents. Mais écrire plus de code ne fait pas livrer plus de logiciels dans les mêmes proportions : en 2027, les DSI doivent mesurer le délai et le coût de livraison d'une fonctionnalité réellement exploitable, pas les lignes générées, car déléguer l'écriture n'est pas déléguer la responsabilité.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [Cloudbees sur la livraison et les coûts](2026-11-27-lemagit-cloudbees-livraison-couts-ia.md) et [Nadella sur le code bon marché](2026-11-19-pragmatic-engineer-nadella-code-bon-marche.md), qui ont déjà posé que la vérification devient le goulot, et [TechCrunch sur les agents et le travail inutile](2026-12-16-techcrunch-agents-busywork.md), qui citait déjà le ratio de 43 000 agents pour 5 300 salariés chez Anthropic.
- **Un écart chiffré entre code et livraison** : selon l'étude de Mert Demirer, Leon Musolff et Liyuan Yang, les trois générations d'outils de code IA pourraient presque tripler les modifications dans les dépôts, pour seulement +30 % environ de versions publiées ; c'est la première quantification de ce goulot dans la veille.
- **La survie du code d'agent** : chez Anthropic, 75 % des modifications faites par des agents subsistent pour l'essentiel un mois plus tard, contre 85 % pour celles des humains ; un indicateur de durabilité qui complète le ratio d'agents déjà fiché.
- **Une chronologie de l'année** : de Codex App (février) aux agents déclenchés par événement chez Cursor (mars), à la coordination d'agents dans Claude Code (septembre) et à l'ouverture d'Antigravity aux modèles locaux (octobre) ; utile comme repère, sans apport conceptuel.
- **La vérification comme terrain de concurrence** : Leanstral (Mistral), agent d'écriture de preuves formelles, et la revue de sécurité intégrée à Copilot montrent les éditeurs investir le contrôle, pas seulement la génération.

## 3. Résumé
L'article déroule l'année en deux temps. D'abord, du développeur assisté à l'équipe d'agents : le 3 février, InformatiqueNews présente Codex App, conçu pour piloter plusieurs travaux de programmation ; huit jours plus tard, OpenAI décrit un produit développé sans écrire le code à la main, ses ingénieurs ayant investi dans la documentation, les tests et les contraintes d'architecture pour que Codex puisse travailler. En mars, Cursor introduit des agents déclenchés par un événement ou un calendrier, et Mistral présente Leanstral, spécialisé dans les preuves formelles. En septembre, Claude Code se dote de moyens de coordonner plusieurs agents ; en octobre, Google ouvre le SDK Antigravity aux modèles locaux, ce qui permet de répartir le travail entre agents cloud et agents exécutés sur les machines de l'entreprise. Ensuite, le retournement : écrire du code n'est pas livrer un logiciel. L'étude de trois économistes (Demirer, Musolff, Yang) estime que les modifications dans les dépôts pourraient presque tripler, quand les versions publiées n'augmentent que de 30 % environ : entre les deux, il faut relire, intégrer, tester et déployer. Anthropic indique le 15 décembre qu'environ 43 000 agents tournaient simultanément en octobre sur sa principale plateforme interne pour près de 5 300 salariés, et que 75 % des modifications d'agents subsistent un mois après, contre 85 % pour les humains ; l'auteur précise que cela ne mesure pas la qualité, mais invite à relativiser les volumes. En juillet, GitHub a intégré la revue de sécurité à Copilot, sans dispenser de contrôles indépendants. Conclusion : en 2027, mesurer le délai et le coût de livraison d'une fonctionnalité exploitable plutôt que le volume de code.

## 4. Citations et noms
**Citations** :
- « Mais écrire davantage de code ne signifie pas livrer davantage de logiciels dans les mêmes proportions. » (Thierry Derouet)
- « Déléguer l'écriture du code n'a jamais signifié déléguer la responsabilité du logiciel. » (Thierry Derouet)

**Noms cités** :
- *Claude Code (Anthropic)* : outil de code agentique, doté en septembre de la coordination de plusieurs agents ; Anthropic fournit aussi les chiffres internes (43 000 agents, taux de survie des modifications).
- *Codex, Codex App (OpenAI)* : application de pilotage de travaux de programmation ; expérience interne d'un produit développé sans code écrit à la main.
- *Cursor* : éditeur de code, agents déclenchés par événement ou calendrier.
- *Leanstral (Mistral AI)* : agent d'écriture de preuves formelles, signe que la vérification devient concurrentielle.
- *Google Antigravity* : SDK ouvert aux modèles locaux, pour répartir le travail entre cloud et machines de l'entreprise.
- *GitHub Copilot* : intègre la revue de sécurité en juillet.
- *Mert Demirer, Leon Musolff, Liyuan Yang* : économistes, auteurs de l'étude sur l'écart entre modifications de code et versions publiées (titre et méthodologie non précisés dans l'article).
- *Loïc Duval* : journaliste d'InformatiqueNews, auteur de l'article sur Codex App cité en appui.

## 5. Mots-clés
agents IA, goulot d'étranglement, vérification, productivité IA, mesure de la valeur

## Lecture CPO
- **Implications** :
  - Mesurer la productivité des équipes par le délai et le coût de livraison d'une fonctionnalité en production, pas par le volume de code ou de modifications générées.
  - Investir là où se crée l'écart : relecture, intégration, tests et déploiement, ainsi que la documentation et les contraintes d'architecture qui rendent un agent efficace (exemple d'OpenAI).
  - Suivre un indicateur de durabilité du code d'agent (part des modifications encore en place après un mois), en complément des volumes.
  - Garder une responsabilité humaine explicite sur le logiciel livré, quel que soit le degré de délégation.
- **Fiabilité** : journaliste spécialisé, récapitulatif de fin d'année construit sur les articles du média et des annonces d'éditeurs, recherche assistée par IA avec vérification humaine ; l'étude des trois économistes est citée sans titre ni méthodologie ; les chiffres d'Anthropic sont internes, sans taille d'échantillon.
- **Maturité** : Tendance émergente : la délégation de tâches entières aux agents de code se généralise en 2026, mais la mesure de son effet réel sur la livraison n'en est qu'au début.
- **Réutilisation** : post LinkedIn « trois fois plus de code, 30 % de versions en plus » ; présentation client DSI sur les indicateurs de productivité à l'ère des agents ; table ronde sur la responsabilité du logiciel livré par des agents.
