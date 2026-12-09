# Beyond the model: Finding the true cost of AI tasks

**Référence** : Eduardo Mota (principal cloud architect et spécialiste IA/ML chez DoiT, éditeur et prestataire FinOps et cloud), CIO.com, 8 décembre 2026, article d'opinion, https://www.cio.com/article/4258112/beyond-the-model-finding-the-true-cost-of-ai-tasks.html

**Axe** : Investissement tech (IA appliquée au produit)

## 1. L'idée clé
Changer pour un modèle moins cher fait rarement baisser une facture IA qui monte : dans un système agentique, l'essentiel du coût vient de ce qui entoure le modèle (mémoires, caches, bases, outils, reprises, erreurs). L'unité de pilotage doit être le coût par tâche réussie, échecs compris, exprimé dans une unité métier.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Olga Mykhaylyuk, paradoxe du coût de l'IA](2026-12-02-cio-mykhaylyuk-paradoxe-cout-ia.md) (coût par workflow complété, échecs inclus, côté décision d'investissement), la fiche [Adesso face à la spirale des coûts](2026-11-30-cio-adesso-spirale-couts-ia.md) et la fiche [Jetons moins chers, facture plus lourde](2026-11-24-itsocial-jetons-moins-chers-facture-ia.md).
- **Une méthode opérationnelle en six étapes** : un workflow à fort volume, un identifiant par tâche du premier appel de modèle à la dernière requête, résultat, tentatives et durée consignés, coût total divisé par les tâches réussies, revue humaine d'un échantillon avec temps de correction, une seule variable modifiée à la fois. Mykhaylyuk posait l'unité ; Mota donne l'instrumentation.
- **Des ordres de grandeur sur le poids du modèle** : tokens à 10 à 25 % de la dépense IA totale (récapitulatif Forrester d'un sommet Linux Foundation) ; travail agentique environ 1 000 fois plus gourmand en tokens que le chat de code, avec des écarts jusqu'à 30 fois entre exécutions d'une même tâche.
- **Les leviers hors modèle chiffrés** : cache de prompts réduisant les coûts d'API de 41 à 80 % s'il est réutilisé ; chez un distributeur, trois workflows trop gourmands en données passés de 30 % à 10 % du coût, avec 80 % de latence en moins.
- **L'écart entre estimation et production** : 10 centimes par conversation résolue estimés, 15 centimes réels.

## 3. Résumé
L'auteur part d'un réflexe courant : quand la facture IA monte, on change de modèle. Il montre que cela suffit rarement, car le modèle n'est qu'une part du coût d'une tâche agentique. Il appuie le constat sur plusieurs études : tokens à 10 à 25 % des dépenses IA (Forrester), consommation agentique environ 1 000 fois supérieure au chat de code et très variable d'une exécution à l'autre, gains du cache de prompts entre 41 et 80 % quand la requête suivante correspond à ce qui est stocké. Il illustre avec des clients : un distributeur où trois workflows absorbaient 30 % du coût avant d'être limités, un chatbot de support estimé à 10 centimes par conversation résolue qui en coûte 15 en production, un client passé d'un cycle de retour de six semaines avec une cinquantaine de testeurs à trois jours grâce à l'évaluation automatisée et au suivi du coût par tâche. Il propose ensuite sa méthode en six étapes, de l'instrumentation d'un workflow à l'expression du coût dans une unité métier (coût par ticket résolu). Conclusion : le choix du modèle est un levier parmi d'autres, et souvent pas le plus important.

## 4. Citations et noms
**Citations** :
- « Un modèle moins cher aide, mais il règle rarement à lui seul une facture IA qui monte. » (« A cheaper model helps, but it rarely fixes a rising AI bill on its own. »), Eduardo Mota
- « Une grande partie du coût d'une tâche vient de tout ce qui entoure le modèle. » (« Much of what a task costs comes from the stuff around the model. »), Eduardo Mota
- « Divisez le coût total du workflow par les tâches réussies, pour que les tentatives échouées restent dans le chiffre. » (« Divide the workflow's total cost by the tasks that succeeded, so the failed attempts stay in the number. »), Eduardo Mota

**Noms cités** :
- *Eduardo Mota* : architecte cloud chez DoiT, auteur.
- *DoiT* : employeur de l'auteur, spécialiste de l'optimisation des coûts cloud et IA ; l'article renvoie à une page de recherche DoiT sur le coût par tâche.
- *Forrester, Linux Foundation* : source de la part des tokens dans la dépense IA.
- *Coût par tâche* (cost per task) : unité de pilotage proposée, échecs inclus.
- *Cache de prompts* : levier d'optimisation chiffré.

## 5. Mots-clés
coûts des tokens, finops, coût par tâche, agents IA, evals, mesure du ROI

## Lecture CPO
- **Implications** :
  - Pour une équipe produit IA : instrumenter dès le départ un identifiant de tâche de bout en bout et suivre le coût par tâche réussie à côté des evals ; c'est la donnée qui rend comparables deux versions d'un agent.
  - Exprimer le coût dans l'unité métier de la fonctionnalité (ticket résolu, dossier traité) pour les arbitrages avec la DSI et la finance, et pour fixer un prix au résultat.
  - Avant de changer de modèle, regarder les workflows qui consomment trop de contexte, les reprises et le cache : ce sont souvent les premiers gisements.
- **Fiabilité** : auteur salarié de DoiT, dont le métier est l'optimisation des coûts cloud et IA : intérêt direct à promouvoir la mesure fine (pas de produit cité dans le texte, mais un lien vers DoiT). Études externes citées sans détail méthodologique ; exemples clients anonymes et invérifiables.
- **Maturité** : Tendance émergente : le coût par tâche s'impose dans le discours FinOps de l'IA (plusieurs fiches récentes), mais reste peu instrumenté en pratique.
- **Réutilisation** : présentation client DSI ou CFO sur le budget IA (avec Mykhaylyuk : l'unité de compte et sa mise en œuvre) ; atelier produit « coût par tâche et evals » ; post LinkedIn « Changer de modèle ne fera pas baisser votre facture IA ».
