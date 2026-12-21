# Rent the AI. Own the Decisions (Louez l'IA, possédez les décisions)

**Référence** : Corey Bakhtiary (vice-président stratégie et innovation d'Argano), CIO.com, 18 décembre 2026, tribune (rubrique Opinion), https://www.cio.com/article/4262647/rent-the-ai-own-the-decisions.html

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
L'arbitrage construire ou acheter doit être redessiné pour l'IA : les modèles et l'essentiel du harnais (runtime, orchestration, connexions aux outils) deviennent des commodités à louer. Ce qui différencie l'entreprise, et qu'elle doit posséder, c'est son contexte, la logique de décision qui transforme ce contexte en choix, et l'apprentissage tiré des résultats.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [AI is changing the build-versus-buy equation](2026-11-23-cio-colisto-build-versus-buy-ia.md) (revoir l'arbitrage pour le SaaS non critique, sur le coût de possession), [OpenAI, Microsoft, Nvidia push standards to let enterprises switch AI agents more easily](2026-12-09-cio-standards-portabilite-contexte-agents.md) (portabilité du contexte) et [Avec l'IA, les entreprises vont-elles recommencer à développer leurs logiciels ?](2026-11-25-itforbusiness-medjaoui-acheter-ou-developper.md).
- **Changer l'unité de l'arbitrage** : on ne décide plus application par application, mais couche par couche (modèle et harnais commun à louer ; couche de processus, contexte, logique de décision et apprentissage à posséder).
- **La propriété contractuelle des données ne garantit pas la portabilité** : dans le scénario d'ouverture, l'entreprise qui change de plateforme d'agents récupère données brutes et configuration, mais laisse chez le fournisseur l'historique des décisions, les jeux d'évaluation et la logique d'exception. C'est plus concret que les standards de portabilité vus le 9 décembre.
- **Les dérogations comme actif** : de deux industriels qui utilisent le même logiciel de planification, celui qui consigne la recommandation initiale, la raison de la dérogation du planificateur et le résultat transforme ces dérogations en règles ; l'autre ne capitalise rien. Des règles périmées peuvent aussi cumuler les erreurs, d'où la gouvernance.
- **Trois questions et des signaux d'alerte pour évaluer un fournisseur** : à qui appartient le contexte construit à l'usage ? Peut-on faire confiance au système en production à un coût prévisible ? L'équipe sera-t-elle plus capable après la mise en œuvre ? Les alertes : tarif à la consommation que le fournisseur ne sait pas modéliser, évaluations limitées aux démonstrations, changement de règle courant qui exige une nouvelle prestation.

## 3. Résumé
L'auteur ouvre sur un scénario composite : un an après le déploiement d'agents, une entreprise change de plateforme ; son contrat dit qu'elle possède ses données, mais l'historique des décisions, les jeux d'évaluation et la logique d'exception restent dans l'outillage du fournisseur.
1. **Ce qui est le minimum attendu** : les modèles et les parties communes du harnais (runtime, orchestration, connexions aux outils) se louent. La couche de processus (validations, exceptions, journal des décisions) mérite d'être construite quand l'offre louée ne satisfait pas les exigences d'audit ou de contrôle.
2. **Ce qui vaut d'être possédé** : le contexte de l'entreprise, la logique de décision et l'apprentissage accumulé ; y compris la traduction des valeurs en règles concrètes (« agir avec intégrité » devient ne pas fabriquer d'information, ne pas cacher un problème connu, escalader ce qui dépasse l'autorité du système).
3. **Comment le contexte se cumule** : l'exemple de la planification des stocks dans l'industrie (prévisions, délais, niveaux de service, engagements clients, fiabilité fournisseurs) et des deux industriels qui consignent ou non les dérogations des planificateurs.
4. **Rester portable en louant et en construisant** : distinguer propriété contractuelle et portabilité réelle, poser les trois questions au fournisseur, repérer les signaux d'alerte.
5. **Construire avec intention** : le logiciel bon marché pousse à trop construire, or un système en production coûte surtout en sécurité, tests et maintenance ; un industriel peut garder son ERP éprouvé et construire autour le contexte et la logique de décision (engagements clients, risque de stock).
6. **Conclusion** : la question n'est plus « construire ou acheter » mais « quelles parties sont interchangeables, et lesquelles contiennent ce que l'entreprise sait ».

## 4. Citations et noms
**Citations** :
- « Louez ce qui est interchangeable. Possédez le contexte, les décisions et l'apprentissage qui différencient votre entreprise », Corey Bakhtiary (« Rent what's interchangeable. Own the context, decisions and learning that differentiate your business. »)

**Noms cités** :
- *Corey Bakhtiary* : auteur, vice-président stratégie et innovation d'Argano.
- *Argano* : société de services de l'auteur (il évoque les « services firms like mine ») ; l'article renvoie à trois publications d'Argano (ingénierie du harnais, CPQ et interfaces par prompt, IA gouvernée) sans présenter d'offre.
- *Harnais (harness)* : environnement d'exécution autour du modèle (mémoire, outils, orchestration, journalisation, gouvernance), en voie de banalisation.
- *ERP* : exemple de plateforme éprouvée à conserver.

## 5. Mots-clés
build vs buy, couche de contexte, dépendance fournisseur, réversibilité, harnais, coût total de possession

## Lecture CPO
- **Implications** :
  - Dans les arbitrages de portefeuille IA, raisonner par couches : louer modèle et harnais, financer en propre la couche de décision (règles, exceptions, journal) des produits où l'entreprise se différencie.
  - Faire du journal des décisions (recommandation, dérogation, raison, résultat) une exigence produit des agents métier : c'est l'actif qui se cumule et qui doit rester portable.
  - Ajouter aux grilles d'achat les trois questions et les signaux d'alerte (tarif non modélisable, évaluations de démonstration, règle modifiable seulement par prestation), et vérifier contractuellement l'export des jeux d'évaluation et de l'historique des décisions.
- **Fiabilité** : tribune d'un dirigeant de société de services, qui a intérêt à ce que les clients construisent une couche propre (souvent avec un intégrateur) ; aucun chiffre, scénario d'ouverture composite. Le raisonnement reste cohérent avec les fiches sur la couche de contexte.
- **Maturité** : Tendance émergente : le déplacement de la valeur vers le contexte fait consensus ; la grille couche par couche et la portabilité des décisions restent peu outillées.
- **Réutilisation** : article OCTO sur le build or buy à l'ère des agents (« louer le modèle, posséder la décision ») ; présentation client sur les clauses de réversibilité des plateformes d'agents ; thème « l'agent comme produit » (le journal des décisions comme actif produit).
