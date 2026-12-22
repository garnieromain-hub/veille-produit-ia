# Agents autonomes, percée chinoise, chute des prix… La folle année de l'IA en quatre graphiques interactifs

**Référence** : Benjamin Polge, Journal du Net, 21 décembre 2026, article de données (lecture du rapport « State of AI 2026 » d'OpenRouter et de ses statistiques d'API, graphiques interactifs non lus), https://www.journaldunet.com/intelligence-artificielle/1560621-ce-que-3-millions-de-milliards-de-tokens-revelent-de-l-ia-en-2026/

**Axe** : IA appliquée au produit (Investissement tech)

## 1. L'idée clé
Sur les 3 millions de milliards de tokens passés par OpenRouter en 2026, quatre bascules : les agents ont supplanté les humains (81 % des tokens), les modèles ouverts dominent l'usage (78 %), les modèles chinois pèsent plus de 60 % du trafic, et le prix moyen du million de tokens a chuté de 84 %, sans que la facture baisse, au contraire.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Silicon, OpenRouter mini-baromètre des usages IA](2026-12-10-silicon-openrouter-barometre-usages-ia.md) (même rapport, lu en détail, avec la décomposition de la baisse des prix) et la fiche [IT Social, jetons moins chers, facture plus salée](2026-11-24-itsocial-jetons-moins-chers-facture-ia.md).
Redite largement de la fiche Silicon (agents, modèles ouverts, prix -84 %, volume ×52, dépenses ×8,4) ; apports propres :
- **La part des modèles chinois, suivie dans le temps** : de 22,8 % en janvier à 61,8 % début décembre, après un pic à 72,1 % en novembre (près de 80 % vers le 20 novembre), DeepSeek expliquant à lui seul 35,1 des 39 points gagnés. La fiche Silicon parlait de la part de DeepSeek parmi les modèles ouverts, pas de la part chinoise sur tout le trafic.
- **Un léger reflux en décembre** : la part chinoise redescend vers 60 % et les modèles américains remontent vers un tiers, un signe que la bascule n'est pas à sens unique.
- **L'écart de prix ouvert contre propriétaire** : 0,06 $ contre 0,50 $ le million de tokens, d'où des modèles propriétaires qui font encore 70,6 % des dépenses avec une minorité des tokens.
- **Le poids d'une requête d'agent** : 90 000 tokens en entrée en moyenne, contre 3 300 pour un humain.

## 3. Résumé
L'article s'ouvre sur un paradoxe : les agents consomment 81 % des tokens d'OpenRouter, le token coûte six fois moins cher qu'un an plus tôt, et pourtant la facture augmente. Il s'appuie sur le rapport « State of AI 2026 » de Peter Walker (OpenRouter) et sur les statistiques publiques de l'API, en prévenant que la clientèle de la plateforme est surtout composée de PME. Premier graphique : la part des tokens consommés par les agents passe de 24,1 % (semaine du 5 janvier) à 81 % (semaine du 23 novembre), le croisement avec les humains intervenant la semaine du 2 février ; une requête d'agent envoie en moyenne 90 000 tokens, contre 3 300 pour un humain. Deuxième : les modèles ouverts passent de 39,4 % à 78,1 % des tokens, mais les modèles propriétaires gardent 70,6 % des dépenses, avec un prix moyen huit fois plus élevé (0,50 $ contre 0,06 $). Troisième : le centre de gravité passe en Chine, de 22,8 % à 61,8 % des tokens, DeepSeek passant de 8,4 % à 43,5 % ; après un pic en novembre, la part chinoise reflue vers 60 % en décembre. Quatrième : le prix moyen du million de tokens tombe de 0,88 $ à 0,14 $ (-84 % ; -79 % pour les ouverts, -58 % pour les propriétaires, surtout depuis août), mais le volume payant est multiplié par 52 et les dépenses par 8,4, parce que les agents enchaînent les appels d'outils. L'article anticipe pour 2027 la poursuite de la montée des agents, une présence chinoise durable en haut du classement et des modèles américains plus chers. Le widget interactif a été réalisé avec GPT-6.3 Astra, précise l'auteur.

## 4. Citations et noms
**Citations** : rien de notable (article de données, sans citation saillante).

**Noms cités** :
- *OpenRouter* : agrégateur d'accès aux modèles, source de toutes les données.
- *Peter Walker* : head of insights d'OpenRouter, auteur du rapport « State of AI 2026 ».
- *DeepSeek* : laboratoire chinois, principal moteur de la percée chinoise (43,5 % des tokens).
- *GPT-6.3 Astra (OpenAI)* : modèle utilisé pour réaliser les graphiques interactifs.

## 5. Mots-clés
coûts des tokens, modèles ouverts, agents IA, données d'usage, FinOps

## Lecture CPO
- **Implications** :
  - Un produit agentique coûte par tâche, pas par token : à 90 000 tokens par requête, le prix unitaire en baisse ne protège pas la marge.
  - Le routage vers des modèles ouverts, souvent chinois, est la principale source d'économie ; il pose une question de souveraineté et de conformité à trancher explicitement dans la stratégie produit.
  - Budgéter les modèles propriétaires sur les seules tâches qui le justifient : ils pèsent 70 % des dépenses pour une minorité de tokens.
- **Fiabilité** : données d'un agrégateur qui a intérêt à montrer la diversité des modèles et l'intérêt du routage ; échantillon biaisé vers les PME et les développeurs, limite que l'article signale. Quelques écarts avec la lecture de Silicon (81 % contre 79 % des tokens agentiques, croisement daté du 2 février contre le 6 février), probablement dus à des périodes ou des définitions différentes. Graphiques non accessibles dans la version lue.
- **Maturité** : Tendance émergente : bascules nettes sur ce canal, non confirmées par des données d'entreprises en accès direct.
- **Réutilisation** : post LinkedIn sur la part chinoise du trafic (de 23 % à 62 % en un an) ; à citer en complément de la fiche Silicon, qui reste la référence sur ce rapport.
