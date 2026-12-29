# OpenAI, Anthropic, Google, Mistral : la bataille des modèles est-elle déjà dépassée ?

**Référence** : Thierry Derouet, InformatiqueNews, 28 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 22 sur 63), https://www.informatiquenews.fr/openai-anthropic-bataille-modeles-plateformes-307880

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
En 2026, la concurrence entre laboratoires d'IA s'est déplacée : elle ne porte plus seulement sur le meilleur modèle, mais sur le contrôle de la plateforme où les modèles agissent (contexte, outils, règles, exécution). Pour 2027, un DSI doit donc évaluer séparément le modèle et la plateforme, et vérifier qu'il peut changer l'un sans reconstruire l'autre.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [Dépendance aux fournisseurs d'IA : le modèle n'est pas la bonne couche](2026-12-25-cio-brero-dependance-fournisseurs-ia.md) (la dépendance est dans les workflows, pas dans le modèle), [Harnais d'IA : la nouvelle brique logicielle pour sécuriser et gouverner les agents IA](2026-12-15-informatiquenews-harnais-gouverner-agents.md) (même média, le harnais comme couche de contrôle) et [Menlo Ventures, State of Enterprise AI 2026](2026-11-13-menlo-state-of-enterprise-ai-2026.md) (69 % de la dépense vers trois labs).
- **Une chronologie de l'année qui montre le découplage modèle et plateforme** : Managed Agents d'Anthropic en avril (le modèle et son pilotage séparés de l'environnement d'exécution), Vertex AI ouvert à d'autres fournisseurs le 22 avril, modèles OpenAI sur Amazon Bedrock le 28 avril, Claude dans Gemini le 9 décembre. Brero posait le principe, Derouet en donne les jalons datés.
- **Le multimodèle ne libère pas forcément** : quand Google accueille Claude et OpenAI dans Gemini, il garde la gestion du contexte, des outils et des règles de sécurité. Choisir son modèle librement ne dit rien de la capacité à quitter la plateforme.
- **La concentration s'accentue sur l'API** : selon Menlo Ventures, Anthropic et OpenAI captent ensemble 86 % des dépenses d'API de modèles des entreprises, contre 67 % en 2025 (périmètre différent du chiffre de 69 % pour trois labs déjà fiché).
- **Le régulateur entre dans le sujet** : l'Autorité de la concurrence a alerté en juillet sur la transformation des agents en plateformes et le risque de verrouillage.

## 3. Résumé
L'article part de l'annonce de Google, le 9 décembre, permettant à son agent Gemini d'utiliser des modèles concurrents : symptôme d'une double bataille, modèles et plateformes. Il remonte ensuite l'année. Le 5 février, OpenAI et Anthropic sortent le même jour GPT-5.3-Codex et Claude Opus 4.6, avec des ambitions qui dépassent déjà le code (analyse de Loïc Duval sur le même site). En avril, Anthropic décrit ses Managed Agents, qui séparent le modèle et son système de pilotage de l'environnement d'exécution. Le 22 avril, Google fait de Vertex AI une plateforme de gestion d'agents ouverte à d'autres fournisseurs ; six jours plus tard, les modèles OpenAI arrivent en préversion sur Amazon Bedrock : le modèle ne dicte plus le cloud. En juillet, l'Autorité de la concurrence alerte sur le risque de verrouillage. En septembre, Mistral AI lève 3 milliards d'euros et pousse ses produits Vibe, Studio et Forge avec sa propre capacité de calcul ; fin septembre, OpenAI étend l'exécution de Codex à son API agentique. En novembre, Menlo Ventures mesure la concentration (86 % des dépenses d'API pour Anthropic et OpenAI, contre 67 % en 2025). Le 9 décembre, Google intègre Claude à Gemini et annonce OpenAI pour la semaine suivante, tout en gardant la main sur contexte, outils et sécurité. Conclusion : en 2027, évaluer modèle et plateforme séparément, et tester la réversibilité de chacun.

## 4. Citations et noms
**Citations** :
- « La liberté de choisir son moteur ne garantit pas celle de changer de véhicule. », Thierry Derouet

**Noms cités** :
- *Thierry Derouet* : auteur, journaliste à InformatiqueNews.
- *Loïc Duval* : journaliste du même site, cité pour son analyse des sorties du 5 février.
- *OpenAI* : GPT-5.3-Codex, modèles sur Bedrock, Codex étendu à l'API agentique.
- *Anthropic* : Claude Opus 4.6, Managed Agents, Claude intégré à Gemini.
- *Google* : Vertex AI ouvert aux autres fournisseurs, Gemini multimodèle qui garde la couche de contrôle.
- *Mistral AI* : levée de 3 milliards d'euros, produits Vibe, Studio et Forge, calcul en propre.
- *Amazon Bedrock* : plateforme AWS qui accueille les modèles OpenAI en préversion.
- *Autorité de la concurrence* : régulateur français, alerte de juillet sur le verrouillage par les plateformes d'agents.
- *Menlo Ventures* : fonds investisseur d'Anthropic, source du chiffre de 86 %.

## 5. Mots-clés
dépendance fournisseur, réversibilité, harnais, plateforme d'agents, concentration du marché

## Lecture CPO
- **Implications** :
  - Dans les appels d'offres et les revues d'architecture, noter séparément le modèle et la plateforme (contexte, outils, règles, exécution) et documenter le coût de sortie de chacun.
  - Traiter la couche de contrôle (contexte, outils, politiques de sécurité) comme l'actif à posséder ou au moins à rendre portable : c'est elle que les plateformes cherchent à capter.
  - Dans le pilotage de portefeuille, suivre la concentration des dépenses d'API sur un ou deux fournisseurs comme un risque, au même titre qu'un fournisseur unique d'ERP.
- **Fiabilité** : journaliste indépendant, synthèse d'actualités datées et sourcées par liens. Le chiffre de 86 % vient de Menlo Ventures, investisseur d'Anthropic, ce que l'article signale ; méthodologie de l'étude non détaillée dans l'article. Conflit d'intérêts à signaler : Anthropic, éditeur de Claude qui rédige cette fiche, est l'un des acteurs principaux de l'article.
- **Maturité** : Tendance émergente : le découplage modèle et plateforme est engagé par tous les grands acteurs, mais les pratiques d'évaluation séparée côté DSI restent à construire.
- **Réutilisation** : présentation client (frise 2026 du découplage modèle et plateforme) ; post LinkedIn sur « choisir son moteur ne garantit pas de changer de véhicule » ; article OCTO sur la réversibilité dans un portefeuille d'agents, en complément de la fiche Brero.
