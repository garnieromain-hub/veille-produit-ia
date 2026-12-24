# Bpifrance crée un laboratoire de recherche en IA appliquée aux métiers bancaires

**Référence** : Mohamed Ali Souissi, Le Monde Informatique, 23 décembre 2026, article, https://www.lemondeinformatique.fr/it-direction/bpifrance-cree-un-laboratoire-de-recherche-en-ia-appliquee-aux-metiers-bancaires

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Bpifrance internalise la recherche en IA avec un laboratoire dédié à ses métiers (risque de crédit, instruction des dossiers, capital-investissement), sous un principe affiché : l'agent prépare, l'humain décide. Après une vingtaine de cas d'usage d'IA générative en production, la banque publique s'attaque à des modèles propres, explicables et évalués avant déploiement.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Crédit Agricole, société IA interne](2026-12-21-itforbusiness-zappellini-credit-agricole-societe-ia.md), autre modèle bancaire de mutualisation de l'IA, et la fiche [Banque des Territoires, assistants Mistral](2026-11-27-itsocial-banque-territoires-assistants-mistral.md). Discours dominant : les banques consomment des modèles du marché et déploient des assistants, sans faire de recherche.
- **Un labo de recherche, pas une plateforme** : là où le Crédit Agricole crée un fournisseur interne, Bpifrance crée une équipe de recherche (thèses Cifre, stagiaires, partenariat MIAI à Grenoble) et entraîne des modèles de fondation sur des données financières.
- **Franchir la ligne des usages critiques** : en mars 2026, la DSI excluait l'IA générative des applications critiques comme l'octroi de prêts ; le labo travaille désormais sur la détection de fragilité financière et l'aide à l'instruction, avec explicabilité et mesure d'incertitude exigées.
- **Des garde-fous de conception explicites** : décision humaine par un collaborateur habilité, évaluation de chaque modèle avant déploiement, citation systématique des sources dans les outils d'analyse, cadre RGPD et AI Act.
- **L'IA appliquée au capital-investissement** : prototype d'analyse des réseaux de co-investissement, et travaux sur la sélection, le suivi des participations et l'identification de gérants émergents.

## 3. Résumé
Bpifrance a officialisé le 22 décembre un laboratoire de recherche en IA, préparé tout au long de 2026, avec trois chantiers initiaux : détection de fragilité financière, aide à l'instruction des dossiers, analyse des réseaux de co-investissement. Il dépend d'Arnaud Caudoux (directeur général adjoint) et de Lionel Chaine (DSI), et est dirigé par Julien Perez, passé par Xerox et Naver Labs Europe. Un premier assistant agentique a été testé auprès de clients et de collaborateurs : l'agent collecte, vérifie et prépare, un collaborateur habilité décide. Chaque modèle sera évalué avant déploiement. L'article rappelle le contexte : en mars 2026, une vingtaine de cas d'usage d'IA générative étaient en production sur 200 proposés, et la DSI excluait cette technologie des applications critiques. Côté risque, des modèles de fondation ont été entraînés sur des données financières ; leurs prédictions devront être explicables et assorties d'une mesure d'incertitude, mais aucune précision n'est publiée. Côté capital-investissement, un prototype existe. Calendrier : rencontre avec le MIAI le 21 septembre 2026, premiers stagiaires début 2027, thèses Cifre à partir de septembre 2027, extension en 2027-2028, puis reconnaissance européenne visée. Le journaliste souligne que ni budget ni effectifs ne sont communiqués ; les 10 milliards d'euros annoncés à l'horizon 2030 concernent toute la stratégie IA de Bpifrance.

## 4. Citations et noms
**Citations** :
- « L'agent collecte, vérifie et prépare ; un collaborateur habilité prend la décision » (Bpifrance, cité par l'article)
- « La banque publique ne précise ni le budget ni les effectifs de son laboratoire. » (Mohamed Ali Souissi)

**Noms cités** :
- *Bpifrance* : banque publique d'investissement, créatrice du laboratoire.
- *Julien Perez* : directeur du laboratoire, ancien de Xerox et de Naver Labs Europe.
- *Arnaud Caudoux* : directeur général adjoint, rattachement du laboratoire.
- *Lionel Chaine* : DSI de Bpifrance, rattachement du laboratoire, source des chiffres de mars 2026 (200 cas proposés, une vingtaine en production).
- *MIAI (Université Grenoble Alpes)* : cluster IA grenoblois, partenaire de recherche.
- *RGPD, AI Act* : cadre réglementaire des modèles.

## 5. Mots-clés
humain dans la boucle, agents IA, explicabilité, evals, gouvernance IA, retour d'expérience

## Lecture CPO
- **Implications** :
  - Pour les usages critiques (crédit, risque), les exigences produit sont posées dès la conception : explicabilité, mesure d'incertitude, citation des sources, évaluation avant mise en production.
  - L'entonnoir 200 cas proposés pour une vingtaine en production donne un ordre de grandeur utile pour calibrer un portefeuille de cas d'usage IA.
  - Le partage agent qui prépare et humain habilité qui décide est un patron de conception réutilisable pour les produits agentiques en environnement régulé.
- **Fiabilité** : article de presse IT fondé sur la communication de Bpifrance ; le journaliste signale lui-même l'absence de budget, d'effectifs et de résultats de précision.
- **Maturité** : Signal faible : un laboratoire de recherche interne dédié aux métiers reste rare dans la banque française, et aucun résultat n'est encore publié.
- **Réutilisation** : présentation client banque et finance (deux modèles d'organisation : labo de recherche Bpifrance contre fournisseur interne Crédit Agricole) ; post LinkedIn sur « l'agent prépare, l'humain décide » ; article OCTO sur les évaluations avant déploiement en contexte régulé.
