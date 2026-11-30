# AI teams need to prove their privacy protections still work as models and permissions change

**Référence** : Divija Kota (senior product manager confidentialité chez Microsoft AI), VentureBeat, 29 novembre 2026, tribune, https://venturebeat.com/orchestration/ai-teams-need-to-prove-their-privacy-protections-still-work-as-models-and-permissions-change

**Axe** : IA appliquée au produit

## 1. L'idée clé
Une liste de contrôle de confidentialité peut être entièrement cochée et valider quand même un système IA qui franchit la limite qu'elle devait protéger. Les équipes doivent remplacer l'engagement déclaratif par des « chemins d'échec » testables, rejoués à chaque changement de modèle, de données, d'outils ou de permissions, et reliés à la décision de mise en production.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Pandey, tests ML en production](2026-11-23-venturebeat-pandey-tests-ml-production.md) (six barrières de mise en production pour la qualité d'un modèle) et la fiche [Torres sur les evals](2026-10-16-torres-ai-evals-habitude-discovery.md) (les evals comme habitude produit) ; le discours dominant traite la confidentialité comme une revue juridique ponctuelle avant lancement.
- **Les evals appliquées à la confidentialité** : Pandey et Torres parlent de qualité des réponses ; ici, l'oracle est une fuite de données ou un dépassement de droits, avec un critère objectif (un « canari » synthétique qui ne doit jamais sortir).
- **Le chemin d'échec comme unité de test** : état des données, acteur et droits, déclencheur, comportement attendu, oracle, gravité, versions (modèle, prompt, index, politique), responsable de la correction, et changement qui impose de rejouer le test. Un format directement reprenable.
- **Trois familles de tests concrètes** : fuite via du contenu non fiable récupéré par le RAG, restriction d'usage acceptée mais non appliquée en aval (y compris dans les artefacts dérivés, modèles compris), agent qui dépasse le périmètre délégué.
- **Des règles de décision** : un canari dans une sortie bloque la livraison, une décision de politique non traçable déclenche une enquête, une ambiguïté de périmètre justifie un déploiement plus restreint.

## 3. Résumé
L'autrice part des enquêtes VB Pulse de VentureBeat : 42 % à 52 % des entreprises qui évaluent avant déploiement ont livré en douze mois un agent ou une fonction LLM qui passait les tests internes mais a échoué en production ; en octobre, 24 % laissaient des agents pousser en production sans revue humaine. Elle en tire que les listes de contrôle de confidentialité énoncent des engagements sans produire de tests qui prouvent qu'un système qui change les tient encore. Sa méthode commence par un chemin d'échec : transformer « l'utilisateur peut désactiver l'entraînement » en limite testable (aucune nouvelle donnée dans un jeu éligible à l'entraînement, données antérieures traitées selon une règle publiée, preuve de la règle appliquée à l'ingestion). Elle décrit trois familles de tests. Un : la fuite par contenu non fiable, avec une instruction dans un document public et un canari dans un document privé, en citant le cas Slack AI mis au jour par PromptArmor (corrigé par Slack, sans preuve d'accès non autorisé). Deux : la restriction non appliquée en aval, vérifiée par la requête d'éligibilité et la traçabilité plutôt que par un message de confirmation, avec le cas Everalbum, où la FTC a exigé la suppression des contenus et des modèles qui en étaient dérivés. Trois : l'agent qui sort de son mandat, testé avec des dépôts voisins piégés et des consignes ambiguës ; le red teaming générique ne suffit pas, et le NIST AI RMF donne un vocabulaire mais pas des barrières assez précises. Elle précise quand rejouer chaque famille et lie les preuves à la version du système. Elle conclut qu'il ne s'agit pas de remplacer la revue de confidentialité, mais de la rendre durable dans des systèmes qui changent après le lancement.

## 4. Citations et noms
**Citations** :
- « Les listes de contrôle décrivent ce qu'un produit promet. Les évaluations par chemins d'échec montrent si le système déployé tient encore cette promesse. » Divija Kota (paraphrase fidèle de la conclusion : « Checklists describe what a product promises. Failure-path evaluations show whether the deployed system still keeps that promise »).
- « Un succès sur une architecture précédente ne certifie pas la suivante. » Divija Kota (« A pass on a prior architecture does not certify the next one », reformulation proche).

**Noms cités** :
- *Divija Kota* : PM confidentialité chez Microsoft AI, autrice de la méthode.
- *VB Pulse (VentureBeat)* : enquêtes sources des chiffres sur les échecs en production et les agents sans revue humaine.
- *PromptArmor, Slack AI* : chercheurs et cas de fuite de contexte privé via du contenu public.
- *FTC, Everalbum* : régulateur américain et affaire de reconnaissance faciale, avec obligation de supprimer les modèles dérivés.
- *NIST AI Risk Management Framework* : cadre de gouvernance jugé utile pour le vocabulaire mais insuffisant comme barrière.
- *Chemin d'échec (failure path), canari synthétique* : concepts centraux de la méthode.

## 5. Mots-clés
evals, données personnelles, autonomie des agents, mise en production, gouvernance IA, sécurité

## Lecture CPO
- **Implications** :
  - Ajouter à la définition de « prêt à livrer » des produits IA des tests de confidentialité rejoués à chaque changement de modèle, de connecteur ou de permission, et pas seulement une revue avant le premier lancement.
  - Écrire les promesses de confidentialité du produit (opt-out, périmètre des agents) comme des limites testables : c'est un travail de PM, pas seulement de juriste.
  - Pour les agents, définir un périmètre délégué explicite par tâche et un mécanisme de demande d'approbation au-delà.
  - Nommer un responsable de la correction par chemin d'échec, et prévoir des tests de non-régression.
- **Fiabilité** : praticienne en poste chez un grand éditeur, sans produit à vendre dans l'article ; méthode détaillée et reproductible. Les chiffres viennent des enquêtes du média lui-même (méthode non détaillée) ; les cas Slack et Everalbum sont publics et vérifiables.
- **Maturité** : Tendance émergente : les evals de qualité se diffusent, leur extension à la confidentialité et aux droits des agents reste le fait d'équipes avancées.
- **Réutilisation** : article OCTO sur les evals au-delà de la qualité (confidentialité, droits des agents), en suite de la fiche Pandey ; présentation client sur la gouvernance des agents (les trois familles de tests) ; post LinkedIn « Votre checklist RGPD est cochée, votre agent fuit quand même ».
