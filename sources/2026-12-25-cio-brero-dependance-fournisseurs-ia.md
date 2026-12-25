# AI vendor dependence: Why the model is the wrong layer to rely on (Dépendance aux fournisseurs d'IA : le modèle n'est pas la bonne couche sur laquelle s'appuyer)

**Référence** : Francis Brero (vice-président stratégie IA de HG Insights, cofondateur de MadKudu), CIO.com, 22 décembre 2026, tribune (rubrique Opinion, blog CIO First Person), https://www.cio.com/article/4263935/ai-vendor-dependence-why-the-model-is-the-wrong-layer-to-rely-on.html

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
Les DSI évaluent les fournisseurs d'IA sur la mauvaise couche : les modèles convergent et se remplacent tous les trimestres, ce sont les workflows construits autour qui créent la vraie dépendance et la vraie valeur. La bonne question est : que ne pourrons-nous plus retirer dans 18 mois ? La dépendance n'est pas un risque en soi, la dépendance non examinée l'est.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [Rent the AI. Own the Decisions](2026-12-21-cio-bakhtiary-louer-ia-posseder-decisions.md) (louer le modèle et le harnais, posséder contexte et décisions), [IT leaders have a new AI cost problem: What a token buys](2026-12-21-cio-schuman-ce-qu-achete-un-token.md) (le coût dépend de la consommation de tokens fixée par l'éditeur) et [Agents IA : explosion des coûts (Bain)](2026-12-23-lmi-costa-bain-couts-agents-ia.md) (le coût est surtout dans l'intégration).
- **Un audit interne chiffré du gaspillage** : le choix du modèle explique moins d'un quart du gaspillage ; le reste vient des workflows (un fichier lu 610 fois en une exécution, 11 398 requêtes web dont 11 208 identiques, 1 500 appels d'outils pour un billet de blog, six personnes ayant bâti chacune un tri des mails et de Slack sur trois modèles différents). Plus concret que les enquêtes de Bain ou les analyses contractuelles de Schuman.
- **« Le coût de l'IA croît avec le nombre de lecteurs, pas de documents »** : c'est un problème de plateforme, pas de politique d'usage ; un modèle moins cher ne l'aurait pas réglé.
- **Une grille à deux questions par outil** : profondeur d'ancrage dans l'organisation et coût de sortie. La dépendance profonde est légitime si elle est choisie (automatisation des propositions commerciales, taux de gain en hausse d'environ 30 %), les surcouches légères n'ont pas besoin de plan de sortie.
- **Les workflows codifiés comme actif de valorisation** : chez MadKudu, le marketing est passé de cinq personnes à environ une demi-personne grâce aux agents, et ces agents ont fait partie de ce que HG Insights voulait acquérir. Bakhtiary parlait de posséder les décisions, Brero montre qu'elles pèsent dans un rachat.

## 3. Résumé
L'auteur part d'un constat : les DSI comparent les modèles alors que ceux-ci convergent et changent tous les trimestres ; mieux vaut se demander ce qu'on ne pourra plus retirer dans 18 mois. Il raconte ensuite l'audit des dépenses d'IA de son entreprise : il s'attendait à trouver des modèles trop chers, les journaux de conversation ont montré autre chose. Le modèle explique moins d'un quart du gaspillage ; le reste vient de workflows mal conçus (610 lectures du même fichier, 11 398 requêtes web dont 11 208 identiques, une compétence réutilisable cassée pendant des semaines sans alerte, avec 1 500 appels d'outils pour un billet, six triages de messagerie construits en parallèle sur trois modèles). D'où sa formule : le coût croît avec le nombre de lecteurs, pas de documents. Il propose ensuite de choisir sa dépendance avec deux questions (ancrage, coût de sortie), illustrées par deux cas : l'automatisation des propositions commerciales, dépendance profonde assumée, qui a fait monter le taux de gain d'environ 30 % (lien jugé causal parce que les indicateurs avancés ont bougé d'abord), et les rétrospectives commerciales, passées d'une réunion de 90 minutes à des conversations vocales de 15 minutes avec l'IA, facilement remplaçables. Il détaille trois parades : séparer l'orchestration du choix du modèle (petit modèle pour la recherche, modèle intermédiaire pour l'essentiel, modèle de pointe pour le raisonnement difficile, un second fournisseur en relecture) ; laisser la gouvernance trancher pour les données sensibles (dictée vocale sur l'appareil, pour la confidentialité) ; posséder les workflows qui sont de la propriété intellectuelle (cas MadKudu). Il conclut : aller vite, mais en ayant choisi sa dépendance et compris son coût de sortie.

## 4. Citations et noms
**Citations** :
- « La dépendance n'est pas le risque. La dépendance non examinée, si. », Francis Brero (« Dependence is not the risk. Unexamined dependence is. »)
- « Le coût de l'IA croît avec le nombre de lecteurs, pas avec le nombre de documents. », Francis Brero (« AI cost scales with the number of readers, not the number of records. »)
- « La meilleure question est : que ne pourrons-nous plus retirer dans 18 mois ? », Francis Brero (« The better question is what we won't be able to rip out in 18 months. »)

**Noms cités** :
- *Francis Brero* : auteur, vice-président stratégie IA de HG Insights, cofondateur de MadKudu.
- *HG Insights* : employeur de l'auteur, terrain de l'audit des dépenses d'IA, acquéreur de MadKudu.
- *MadKudu* : start-up cofondée par l'auteur, exemple de marketing réduit à une demi-personne par des agents.
- *CIO First Person* : rubrique de témoignages de dirigeants de CIO.com.

## 5. Mots-clés
dépendance fournisseur, réversibilité, routage de modèles, FinOps, propriété intellectuelle

## Lecture CPO
- **Implications** :
  - Évaluer un fournisseur d'IA sur le coût de sortie à 18 mois et la profondeur d'ancrage, pas sur le classement des modèles.
  - Auditer les journaux d'exécution des agents avant de renégocier les prix : les gains les plus forts viennent souvent de la conception des workflows (lectures répétées, requêtes en double, compétences cassées).
  - Recenser les outils IA construits en double par les équipes : c'est un sujet de portefeuille (rationalisation, plateforme commune), pas de politique d'usage.
  - Traiter les workflows codifiés en agents comme un actif à documenter et à posséder, y compris dans une logique de valorisation.
- **Fiabilité** : praticien qui parle de son entreprise, sans offre commerciale mise en avant dans l'article. Chiffres issus d'un audit interne non publié ; la hausse de 30 % du taux de gain repose sur un raisonnement par indicateurs avancés, pas sur un test contrôlé.
- **Maturité** : Tendance émergente : le routage multimodèle et la réflexion sur la réversibilité se diffusent, mais les audits de gaspillage par workflow restent rares et peu documentés.
- **Réutilisation** : article OCTO sur la gouvernance d'un portefeuille d'agents (dépendance choisie, coût de sortie) ; post LinkedIn sur « le coût croît avec les lecteurs » ; présentation client FinOps IA.
