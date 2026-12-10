# Face à Atlassian, les DSI s'allient pour construire leur alternative Open Source

**Référence** : Reynald Fléchaux, IT for Business, 9 décembre 2026, article d'actualité, https://www.itforbusiness.fr/alternative-jira-confluence-open-source-tosit-110942

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
Atlassian arrête ses versions sur site de Jira et Confluence en mars 2029 et augmente ses tarifs. Plutôt que de subir, de grandes organisations françaises réunies au sein du Tosit, avec le soutien du Cigref, cofinancent l'amélioration de deux logiciels libres existants, XWiki et OpenProject. Elles veulent une alternative crédible d'ici fin 2027 et reprendre le contrôle de leurs dépenses.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [CNAF, Linux, Oracle et VMware](2026-12-09-itforbusiness-cnaf-linux-oracle-vmware.md) (une organisation seule qui sort de ses dépendances chantier par chantier), la fiche [Caffarra, EuroStack et l'attentisme](2026-12-09-itforbusiness-caffarra-eurostack-attentisme.md) (l'appel à agir sur la souveraineté) et la fiche [Belsito, tarification IA d'Atlassian](2026-12-07-mtp-belsito-tarification-ia-atlassian.md) (les nouveaux compteurs d'Atlassian).
- **Une mutualisation entre clients, pas un projet isolé** : les organisations apportent besoins, budgets, pilotes et retours d'expérience et partagent coûts et risques. Le Tosit ne centralise pas les fonds. C'est une réponse collective là où la CNAF agissait seule.
- **Le modèle de « coéditeur Open Source »** : feuille de route, développement, gouvernance du code, maintenance et support sont répartis entre clients et éditeurs. Les clients se placent en co-maîtrise d'ouvrage d'un produit qu'ils n'achètent plus sur étagère.
- **Un calendrier contraint par l'éditeur sortant** : les fonctions essentielles doivent figurer dans XWiki et OpenProject fin 2027. Il reste alors environ quinze mois pour migrer avant le passage en lecture seule des offres Data Center d'Atlassian, le 28 mars 2029.
- **Le prix comme déclencheur** : +15 % sur les tarifs catalogue des offres Data Center (jusqu'à environ 25 % pour certains clients Jira). Le Cigref dit avoir tenté de négocier pendant trois ans sans succès et parle d'un « pricing devenu insoutenable ».

## 3. Résumé
L'article part de la fin annoncée des versions sur site de Jira et Confluence. Le 28 mars 2029, les souscriptions Data Center expirent et les applications passent en lecture seule, sauf dérogation. Il rappelle aussi la hausse de 15 % des tarifs catalogue en février. Il présente ensuite l'initiative officialisée le 8 décembre et présentée le 9 au salon Open Source Experience. Des grandes organisations françaises membres du Tosit, avec le soutien du Cigref, s'associent aux éditeurs XWiki (France) et OpenProject (Allemagne). L'initiative est ouverte aux organisations européennes via EuroCommons, porté par la Caisse des dépôts. L'enjeu tient à l'ancrage des outils Atlassian dans les usines logicielles : des années de documentation, d'historique de tickets et de processus. Plutôt que de repartir de zéro, le Tosit s'appuie sur deux solutions déjà retenues dans openDesk, la suite collaborative des administrations allemandes. Il juge leur périmètre fonctionnel et leur intégration insuffisants et décide de mutualiser les investissements pour combler l'écart. Les travaux prévus portent sur l'intégration entre les deux logiciels, les outils de migration depuis Atlassian, la sécurité et la montée en charge. Simon Clavier (Tosit) décrit une logique de co-maîtrise d'ouvrage : définir les briques manquantes, les faire chiffrer, les cofinancer. Laurent Tréluyer (CNAF, Cigref) défend l'action collective comme le levier le plus efficace. Les développements restent sous licence libre (GPL v3 pour OpenProject, LGPL v2.1 pour XWiki). L'article rappelle que le Tosit, créé en 2017, a déjà mutualisé d'autres projets, comme OKDP. Il ne donne aucun chiffre sur le coût de la migration ni sur le montant cofinancé.

## 4. Citations et noms
**Citations** :
- « un pricing devenu insoutenable », le Cigref, à propos d'Atlassian
- « un contrôle durable et prévisible de leurs dépenses numériques », Laurent Tréluyer, DSI de la CNAF et administrateur du Cigref, sur l'objectif de l'action collective

**Noms cités** :
- *Atlassian (Jira, Confluence, offres Data Center)* : éditeur dont la fin du sur-site et les hausses de prix déclenchent l'initiative.
- *Tosit (The Open Source I Trust)* : association de grandes organisations utilisatrices, porteuse de l'initiative.
- *Cigref* : association des DSI de grandes entreprises, soutien, trois ans de discussions infructueuses avec Atlassian.
- *XWiki, OpenProject* : éditeurs libres (gestion des connaissances, gestion de projets) retenus comme base.
- *EuroCommons (Caisse des dépôts)* : cadre d'ouverture aux organisations européennes, dirigé par Aymeril Hoang.
- *openDesk* : suite collaborative des administrations allemandes, qui intègre déjà XWiki et OpenProject.
- *Simon Clavier* : président du Tosit, modèle de co-maîtrise d'ouvrage et de « coéditeur Open Source ».
- *Gilles Viton* : vice-président du Tosit, responsable du programme Open Source d'Orange France.
- *OKDP (Open Kubernetes Data Platform)* : précédent de mutualisation du Tosit.

## 5. Mots-clés
dépendance fournisseur, souveraineté, réversibilité, rationalisation applicative, achats IT, logiciel libre

## Lecture CPO
- **Implications** :
  - Jira et Confluence sont l'outillage quotidien des équipes produit. Une migration d'ici 2029 touche les backlogs, la documentation et les rituels : les CPO doivent être associés au choix de la cible, pas seulement la DSI.
  - Le modèle de co-maîtrise d'ouvrage demande aux clients de définir des besoins produit et de financer une feuille de route partagée : c'est une compétence produit appliquée à l'outillage interne.
  - Pour le portefeuille applicatif, la fin d'un produit éditeur devient l'occasion d'une rationalisation : inventorier dès maintenant les usages, les intégrations et l'historique à migrer.
  - Dans le business case, comparer la hausse des tarifs Atlassian au coût d'une contribution au cofinancement et d'une migration. L'article ne donne pas ces montants.
- **Fiabilité** : article de presse IT fondé sur la communication du Tosit, du Cigref et des éditeurs, qui ont tous intérêt à la réussite de l'initiative (XWiki et OpenProject en sont les premiers bénéficiaires commerciaux). Les dates et les hausses de prix d'Atlassian sont vérifiables. Aucun chiffre sur les budgets engagés ni sur la liste des organisations membres.
- **Maturité** : Signal faible : la démarche vient d'être officialisée et n'a encore rien livré, mais elle s'inscrit dans une série de sorties de dépendance (CNAF, administrations allemandes).
- **Réutilisation** : post LinkedIn (« quand les clients d'Atlassian deviennent coéditeurs ») ; présentation client DSI sur la réversibilité et le portefeuille d'outils ; table ronde sur la souveraineté de l'outillage produit.
