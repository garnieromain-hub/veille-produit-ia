# SOC : si l'IA prend le boulot des L1, qui forme les futurs analystes seniors ?

**Référence** : Valéry Rieß-Marchive et Alissa Irei, LeMagIT (TechTarget), 16 décembre 2026, article (enquête avec témoignages de praticiens et deux études : Strike48 et ISC2), https://www.lemagit.fr/actualites/366656012/SOC-si-lIA-prend-le-boulot-des-L1-qui-forme-les-futurs-analystes-senior

**Axe** : Transformation des entreprises

## 1. L'idée clé
L'IA agentique absorbe le travail de niveau 1 dans les centres opérationnels de sécurité (SOC). Elle aide face à la pénurie de personnel, mais elle prive les futurs seniors de leur terrain d'apprentissage. Les gains d'efficacité ne profiteront au SOC que si les RSSI en réinvestissent une partie dans la formation, plutôt que de seulement réduire les effectifs.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [IA : Workday lance un collectif pour repenser les postes juniors](2026-12-08-silicon-workday-collectif-postes-juniors.md) et [Développeurs : la grande dépression](2026-12-16-jdn-polge-developpeurs-grande-depression.md), qui posent la même question pour les juniors en général et pour les développeurs.
- **Un métier précis et des chiffres** : selon Strike48, 87 % des responsables interrogés ont modifié leurs fonctions de niveau 1 à cause de l'IA agentique, un cinquième a réduit les effectifs L1 et 19 % ont ralenti ou gelé ce recrutement. La question des juniors devient mesurable dans un métier donné.
- **Deux voies de réaffectation chiffrées** : 42 % forment à nouveau les L1 pour superviser les agents, 37 % les font passer au niveau 2 ou à l'investigation. On va au-delà du constat général sur les juniors.
- **Un ressenti partagé** : selon l'ISC2, 60 % des débutants estiment que l'IA réduit l'apprentissage sur le terrain, mais 57 % voient de nouvelles opportunités de niveau débutant.
- **Des pratiques de formation concrètes** : supervision de l'IA, stages avec un humain dans la boucle, purple teaming, scénarios rejouables, revues post-incident, rotation vers d'autres domaines. Les fiches précédentes restaient au niveau du diagnostic.

## 3. Résumé
L'article pose le dilemme des RSSI : gagner en efficacité grâce à l'IA agentique sans sacrifier la formation. Il s'appuie d'abord sur un rapport Strike48 de novembre : 87 % des responsables IT et sécurité interrogés ont modifié leurs fonctions de niveau 1, un cinquième a réduit ces effectifs, 19 % ont ralenti ou gelé le recrutement, 42 % forment à nouveau les L1 pour superviser les agents, 37 % les déplacent vers le niveau 2. L'étude ISC2 sur la main-d'œuvre cyber, publiée le 9 décembre, montre un ressenti partagé chez les débutants (60 % voient l'apprentissage s'éroder, 57 % de nouvelles opportunités). Vient le risque de fossé de compétences : c'est en triant des alertes que les juniors apprennent à reconnaître le normal. Sans cette expérience, les seniors de demain détecteront moins bien les anomalies, et les erreurs de l'IA. Jens Hagel (kjello) et Bhaskar Bharat Sawant (Cornerstone Building Brands) illustrent cette inquiétude ; Sawant conseille d'évaluer le raisonnement des juniors, pas seulement leurs conclusions. L'article présente ensuite la thèse inverse : automatiser le niveau 1 peut accélérer la montée en compétences si les juniors valident et auditent les résultats de l'IA (Yash Patel, Microsoft ; Salpi Stojan, Vivicta ; Sudhakavya Bodapati Venkata, Starkey). Il liste enfin des pistes : former les L1 à superviser l'IA, stages avec humain dans la boucle, purple teaming, scénarios reproductibles, revues post-incident, rotation vers l'AppSec, le cloud, les identités ou la réponse à incident. Conclusion : réinvestir une partie des gains dans le développement professionnel.

## 4. Citations et noms
**Citations** :
- « Ces tickets de niveau 1 ennuyeux sont là où les gens apprennent ce à quoi ressemble la normalité », Jens Hagel (kjello)
- « L'IA n'éliminera pas le futur vivier de talents du SOC », Yash Patel (Microsoft)
- « Quelqu'un doit toujours valider et assumer la responsabilité. », Salpi Stojan (Vivicta)

**Noms cités** :
- *Strike48* : auteur du rapport de novembre sur l'effet de l'IA agentique sur le niveau 1 des SOC.
- *ISC2* : association professionnelle cyber, auteure de l'étude 2026 sur la main-d'œuvre (9 décembre).
- *Jens Hagel* : fondateur de l'ESN kjello (Hambourg) ; défend la valeur formatrice des tickets simples.
- *Bhaskar Bharat Sawant* : ingénieur principal chez Cornerstone Building Brands ; craint qu'on automatise l'expérience des juniors.
- *Yash Patel* : ingénieur sécurité senior chez Microsoft ; l'IA redéfinit le vivier sans le supprimer.
- *Salpi Stojan* : responsable sécurité et conformité chez Vivicta (Finlande) ; insiste sur la responsabilité humaine.
- *Sudhakavya Bodapati Venkata* : ingénieur DevOps chez Starkey Hearing Technologies ; les juniors doivent comprendre le pourquoi d'un événement.
- *Purple teaming* : exercice conjoint attaque-défense proposé comme terrain d'apprentissage.

## 5. Mots-clés
talents juniors, compétences, formation, humain dans la boucle, dette de connaissances, sécurité

## Lecture CPO
- **Implications** :
  - Le cas du SOC vaut pour toute fonction où l'IA absorbe le premier niveau (support, QA, analyse de données, discovery outillée) : prévoir comment on forme les futurs seniors avant de supprimer les tâches d'entrée.
  - « Superviser l'agent » est un vrai poste, avec des compétences à définir : évaluer le raisonnement, valider, assumer la décision. À intégrer aux référentiels de compétences.
  - Dans un business case IA, réserver une part explicite des gains à la formation, comme le recommande l'article, plutôt que de tout compter en réduction d'effectifs.
- **Fiabilité** : article de presse spécialisée (adaptation d'un article TechTarget) qui croise deux études et des témoignages de praticiens. Strike48 est un éditeur de solutions SOC dopées à l'IA, donc intéressé ; la méthodologie de son rapport n'est pas détaillée. L'ISC2 est une association professionnelle.
- **Maturité** : Tendance émergente : la réduction du niveau 1 est mesurée, mais les modèles de formation alternatifs restent au stade des propositions.
- **Réutilisation** : table ronde sur l'IA et les juniors (le SOC comme cas d'école) ; article OCTO sur la dette de connaissances ; post LinkedIn « les tickets ennuyeux sont là où l'on apprend la normalité ».
