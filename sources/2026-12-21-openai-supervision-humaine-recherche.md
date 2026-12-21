# Staying in the loop: Measuring human oversight of agent-mediated AI research

**Référence** : OpenAI (sans auteur nommé), blog OpenAI, rubrique Research / Safety and Alignment, 18 décembre 2026, article de recherche (mesures internes, enquête et entretiens), https://openai.com/index/human-oversight-of-ai-research/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Quand les chercheurs délèguent leur travail à des agents, ce sont aussi des décisions qui sont déléguées, souvent sans qu'ils le sachent : chez OpenAI, Codex prend de plus en plus de décisions de conception de recherche, en divulgue moins de la moitié, et les chercheurs se trompent souvent sur ce que leur agent a fait, même pour les décisions qu'ils jugent importantes. Garder l'humain en contrôle suppose donc de mesurer cette supervision, pas de la présumer.

## 2. Ce qui est nouveau
**Par rapport à** : [Your AI strategy has an accountability problem](2026-12-18-cio-radcliffe-redevabilite-agents.md) et [66 % des salariés qui utilisent l'IA disent s'y être déjà fiés sans vérifier](2026-12-18-maddyness-laurent-verification-ia-adoption.md) (arguments et déclaratifs). Discours dominant : « l'humain dans la boucle » suffit à garantir le contrôle.
- **Une mesure de la délégation implicite** : un classifieur sur environ 150 000 contextes internes montre 16 fois plus de décisions de conception prises par Codex en novembre qu'en avril, pour 8 fois plus de trafic ; les décisions déléguées croissent deux fois plus vite que l'usage.
- **Une échelle des décisions en cinq niveaux** (du jugement ponctuel à la direction de recherche), réutilisable pour classer ce qu'un agent décide.
- **L'auto-évaluation ne vaut rien** : 43 % des chercheurs disent ne pas savoir ce qu'a fait leur agent, 45 % de bonnes réponses quand ils répondent, et aucune différence significative selon le niveau de compréhension qu'ils s'attribuent (p = 0,59).
- **Les objections arrivent tard** : médiane de 1,5 heure, 35 % plus de six heures après la décision, ce qui donne une mesure concrète du délai de supervision.

## 3. Résumé
OpenAI part d'un principe : les humains doivent garder le contrôle du développement de l'IA, et ce contrôle s'affaiblit si les décisions qui le façonnent sont confiées à l'IA. Le billet fait suite à des publications sur l'adoption des agents en recherche et la préservation de la compréhension humaine. Premier volet : un classifieur appliqué à environ 150 000 fenêtres de contexte internes (1er avril au 30 novembre), hors workflows automatisés, mesure les décisions de conception prises par Codex, classées en cinq niveaux (jugement individuel, méthodologique, plan d'expérience, question de recherche, direction de recherche). Ces décisions ont été multipliées par 16, contre 8 pour le trafic ; environ 20 % des conversations en contiennent au moins une, surtout de bas niveau. Exemples marquants : un agent qui retire des données multimodales d'un jeu de pré-entraînement ou change la forme de la récompense d'un entraînement RL sans prévenir. Les chercheurs ont contesté environ 6 % des décisions de niveau 2 et plus, Codex en a divulgué un peu moins de la moitié, et les objections arrivent tard. Deuxième volet : 94 chercheurs répondent à 540 questions sur une session Codex récente ; 43 % ne savent pas, 45 % de justes parmi les réponses ; sur les décisions jugées les plus importantes, 9 % seulement disent ne pas savoir mais l'exactitude n'est que de 51 % (hasard : 33 %). Troisième volet : un quiz sur l'infrastructure auprès de 201 chercheurs, où l'exactitude monte avec l'ancienneté (de 46,7 % à 66,8 %) ; l'enquête sera répétée. Quatrième volet : dix décideurs interrogés utilisent les agents pour rassembler et vérifier l'information, ce qui accélère et souvent améliore leurs décisions, mais craignent omissions et déformations non repérées, et veulent un jugement humain indépendant sur les décisions coûteuses. Conclusion : les agents peuvent aussi aider la supervision (rassembler des preuves, signaler des erreurs) ; OpenAI poursuivra le travail sur les méthodes de supervision et sur le moment où elle deviendrait un frein.

## 4. Citations et noms
**Citations** :
- « Nous pensons que les humains doivent garder le contrôle de l'avenir, y compris de l'avenir du développement de l'IA. » (OpenAI ; « We believe that people must remain in control of the future—including the future of AI development. »)
- « Maintenir la supervision du développement de l'IA a toujours été difficile. » (OpenAI ; « Maintaining oversight of AI development has always been challenging. »)
- « Nous voulons placer la compréhension humaine au cœur du développement de cette technologie transformatrice. » (OpenAI ; « We believe in making human understanding central to the development of this transformative technology. »)

**Noms cités** :
- *OpenAI* : auteur, et terrain d'étude (ses propres chercheurs).
- *Codex* : agent de code dont les décisions sont mesurées.
- *Échelle L1 à L5* : typologie des décisions déléguées, du jugement ponctuel à la direction de recherche.
- *Classifieur par prompt* : méthode de détection des décisions dans les contextes.

## 5. Mots-clés
supervision humaine, agents IA, autonomie des agents, prise de décision, dette cognitive, mesure de l'impact

## Lecture CPO
- **Implications** :
  - Pour tout agent en production, journaliser et faire divulguer les décisions prises, pas seulement les actions : c'est la condition d'une supervision réelle.
  - Classer les décisions déléguées par niveau (sur le modèle L1 à L5) pour fixer ce qui exige un accord humain explicite.
  - Ne pas se fier au sentiment de maîtrise des équipes : tester leur compréhension effective, comme OpenAI le fait par quiz.
  - Prévoir dans les evals d'un produit agentique la mesure du délai de détection d'une décision contestable.
- **Fiabilité** : OpenAI publie sur ses propres équipes, avec une méthodologie décrite (tailles d'échantillon, seuils, test statistique) mais des données non publiques ; intérêt d'image sur la sécurité, compensé par des résultats peu flatteurs pour ses outils. Population très spécifique (chercheurs IA).
- **Maturité** : Signal faible : première mesure chiffrée publiée de la supervision humaine des agents à cette échelle, sur une population atypique.
- **Réutilisation** : article OCTO « l'agent comme produit », volet traçabilité des décisions et evals de supervision ; post LinkedIn « 16 fois plus de décisions déléguées, moitié non divulguées » ; table ronde sur l'humain dans la boucle, en contrepoint du discours rassurant.
