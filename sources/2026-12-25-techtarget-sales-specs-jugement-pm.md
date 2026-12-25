# From specs to judgment: How AI is rewriting the product manager role

**Référence** : Andrew Sales (chief methodologist de Scaled Agile, éditeur de SAFe), TechTarget, 21 décembre 2026, tribune (rubrique Opinion), https://www.techtarget.com/news/from-specs-to-judgment-how-ai-is-rewriting-the-product-manager-role/886525/

**Axe** : Product management (IA appliquée au produit)

## 1. L'idée clé
L'IA accélère tellement la construction que la contrainte n'est plus la capacité d'ingénierie, mais la validation de la valeur. Le PM doit passer de la rédaction de spécifications au jugement : établir ce qui a de la valeur, prototyper, définir ce qu'est un « bon » résultat avant le build. Le jugement sur ce qu'il faut construire devient la compétence la plus précieuse de l'équipe.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [SVPG sur l'avenir du rôle produit](2026-11-13-svpg-ai-future-product-role.md) (les evals comme territoire du PM), la fiche [SFEIR sur le PM à l'ère de l'IA](2026-10-15-sfeir-pm-ere-ia-exponentielle.md) (prototyper avant d'écrire un PRD), la fiche [NN/g sur les utilisateurs synthétiques](2026-10-16-nngroup-jumeaux-numeriques-utilisateurs-synthetiques.md) et le discours dominant selon lequel le goulot passe de la construction à la décision.
Largement une redite de ce discours ; apports :
- **La limite du « prototype qui devient la spec »** : un prototype montre ce que le système peut faire, pas comment il doit se comporter de façon constante. L'auteur en tire une règle : fixer des bases comportementales et des evals avant de lancer le build. SFEIR s'arrêtait au prototype ; ici, le prototype ne suffit pas comme spécification.
- **Des mesures de gouvernance concrètes pour une direction produit** : outils de prototypage approuvés pour éviter l'IA fantôme (shadow AI), evals exigées comme condition de démarrage d'un build, espaces de contexte partagés (domaine, personas, recherche jobs-to-be-done, contraintes stratégiques), budget réservé à la recherche auprès de vrais clients.
- **Un écho du cadre SAFe** : venant du méthodologiste en chef de Scaled Agile, alors que la fiche SVPG voyait SAFe parmi les cadres de livraison que l'IA automatise. Le fait que l'éditeur de SAFe recentre le PM sur le jugement est en soi un signal.
- **Deux chiffres d'appui** : la démonstration d'EY (un produit prévu pour plus de 10 semaines et 6 à 7 développeurs livré en deux jours) et l'enquête PwC auprès de plus de 4 000 CEO (56 % ne constatent ni hausse de revenus ni baisse de coûts grâce à l'IA, 12 % les deux).

## 3. Résumé
L'auteur part d'un constat : le temps de développement a longtemps été le principal frein. Une démonstration d'EY montre qu'un produit prévu sur plus de dix semaines pour six à sept développeurs a été construit en deux jours. Le nouveau risque est de livrer vite des produits dont personne ne veut : selon la 29e Global CEO Survey de PwC, 56 % des CEO n'ont vu ni hausse de revenus ni baisse de coûts grâce à l'IA, car produire plus vite n'est pas créer plus de valeur. Il explique ensuite que, dans une organisation native IA, « le prototype devient la spec » et l'étape de traduction disparaît ; mais un prototype ne dit pas comment le système doit se comporter de façon constante, et l'IA peut échouer tout en paraissant compétente. D'où la nécessité de bases comportementales et d'evals avant le développement. Troisième point : la connaissance produit, jusqu'ici dans la tête du PM, doit être centralisée dans des référentiels de contexte pour que l'IA travaille comme un collaborateur informé. Quatrième point : garder des points d'approbation humains dans les workflows agentiques, car l'IA dit si une chose est faisable, pas si les gens la veulent ; les utilisateurs synthétiques ne remplacent pas la recherche réelle (méta-revue de MeasuringU, travaux de Nielsen Norman Group). Il termine par des mesures concrètes (outils approuvés, evals obligatoires, espaces de contexte, budget de recherche terrain) et conclut que le jugement du product leader sur ce qu'il faut construire devient la compétence la plus précieuse de l'équipe.

## 4. Citations et noms
**Citations** :
- « Le prototype devient la spec. » (« the prototype becomes the spec. »), Andrew Sales
- « L'IA peut échouer tout en paraissant compétente. » (« AI can fail while appearing competent »), Andrew Sales
- « Le jugement du product leader sur ce qu'il faut construire est sans doute la compétence la plus précieuse de l'équipe. » (« the product leader's judgment about what to build is arguably the most valuable skill on the team. »), Andrew Sales

**Noms cités** :
- *Andrew Sales* : auteur, chief methodologist de Scaled Agile.
- *Scaled Agile / SAFe* : employeur de l'auteur et éditeur du cadre agile à l'échelle.
- *EY* : démonstration d'un produit de dix semaines construit en deux jours.
- *PwC, 29e Global CEO Survey* : plus de 4 000 CEO, 56 % sans gain financier constaté de l'IA.
- *MeasuringU* : méta-revue sur les utilisateurs synthétiques (manque de variabilité, relations faussées, justifications superficielles).
- *Nielsen Norman Group* : les simulations IA trouvent la direction des tendances mais sous-estiment l'intensité des sentiments.
- *Computer Weekly* : tribune citée sur la place des humains dans les workflows d'agents.
- *Jobs-to-be-done, evals, bases comportementales, shadow AI* : concepts mobilisés pour outiller le rôle.

## 5. Mots-clés
rôle du PM, jugement produit, evals, prototypage ia, ingénierie du contexte, utilisateurs synthétiques

## Lecture CPO
- **Implications** :
  - Faire des evals une condition d'entrée du build : pas de développement sans définition écrite d'un « bon » comportement.
  - Construire et maintenir des référentiels de contexte produit partagés (personas, recherche, contraintes stratégiques), au lieu de laisser cette connaissance dans la tête des PM.
  - Sanctuariser un budget de recherche auprès de vrais clients, que les utilisateurs synthétiques ne remplacent pas.
  - Encadrer le prototypage avec une liste d'outils approuvés pour éviter l'IA fantôme.
- **Fiabilité** : tribune du méthodologiste en chef de Scaled Agile, qui vend formation et certification SAFe et a intérêt à montrer que le cadre reste pertinent. Chiffres sourcés (EY, PwC, MeasuringU, NN/g), mais la démonstration d'EY est un cas isolé et promotionnel. Aucune donnée propre à l'auteur.
- **Maturité** : Tendance émergente : le déplacement du PM vers le jugement et les evals est largement partagé, mais les mesures de gouvernance proposées restent peu documentées en pratique.
- **Réutilisation** : post LinkedIn « Le prototype devient la spec, mais il ne dit pas comment le produit doit se comporter » ; présentation client CPO sur les conditions d'entrée du build (evals, contexte, recherche) ; table ronde sur le jugement produit, avec les fiches SVPG et NN/g.
