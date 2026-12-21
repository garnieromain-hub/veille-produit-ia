# Anthropic restreint l'usage de Claude pour la recherche et l'entraînement des LLM

**Référence** : Mohamed Ali Souissi, Le Monde Informatique, 20 décembre 2026, article d'actualité, https://www.lemondeinformatique.fr/donnees-ia/anthropic-restreint-l-usage-de-claude-pour-la-recherche-et-l-entrainement-des-llm

**Axe** : IA appliquée au produit

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude, développé par Anthropic, l'entreprise dont l'article décrit la décision. Les faits sont repris tels que rapportés par Le Monde Informatique, sans commentaire sur la politique elle-même. Romain doit relire la fiche avant toute réutilisation publique.

## 1. L'idée clé
Anthropic bride volontairement ses modèles commerciaux sur la recherche en grands modèles de langage. Les capacités de ses modèles dans ce domaine ne doivent pas dépasser nettement celles de Claude Opus 5.5. L'objectif est de ralentir la diffusion des optimisations algorithmiques (« compute multipliers ») qui accélèrent le développement d'IA plus puissantes. Pour cela, Anthropic agit à la fois sur l'entraînement et sur le filtrage des requêtes.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Brad Smith et le contrôle humain de l'IA](2026-12-10-itforbusiness-brad-smith-controle-humain-ia.md) (appel de Dario Amodei à ralentir, report de l'entraînement du prochain modèle), la fiche [Solutions Numériques sur les modèles de frontière](2026-11-26-solutions-numeriques-modeles-frontiere-doute.md) (la sortie des modèles de pointe n'est plus acquise) et la fiche [JDN sur la gamme Claude](2026-11-27-jdn-polge-quel-modele-claude-usage.md).
- **Un domaine de connaissance retiré du produit** : à partir du prochain Claude Opus, les requêtes sur le préentraînement, les tokeniseurs, les architectures de modèles, les algorithmes d'optimisation et le passage à l'échelle sont bloquées, quelle que soit la taille du modèle visé. Les fiches précédentes portaient sur le rythme de sortie des modèles. Ici, c'est un domaine de compétence qui est retiré à des modèles déjà commercialisés.
- **Une bride déjà dans l'entraînement** : depuis Claude Fable 5.2 (novembre), Anthropic limite l'acquisition de certaines connaissances techniques par ses modèles commerciaux. La restriction n'est donc pas qu'un filtre ajouté après coup.
- **Le routage vers un modèle antérieur** : dans les applications d'Anthropic, les requêtes bloquées sont redirigées vers un Claude plus ancien. Sur l'API, les développeurs peuvent activer ce mécanisme. Le modèle qui répond dépend donc du sujet de la question.
- **Un aveu sur une dégradation non annoncée** : Sam McCandlish reconnaît qu'un dispositif de sécurité mis en place en juin avait dégradé certaines réponses sans que les utilisateurs en soient informés, et le qualifie d'erreur.
- **Un accès asymétrique** : les équipes internes d'Anthropic conservent l'accès aux capacités restreintes chez les clients.

## 3. Résumé
L'article part d'une publication du 18 décembre de Sam McCandlish, cofondateur d'Anthropic et responsable de sa politique de développement responsable. L'objectif affiché : empêcher que les capacités de recherche des modèles sur les LLM dépassent nettement celles de Claude Opus 5.5, pour freiner la diffusion d'optimisations qui accélèrent les IA plus puissantes. Deux mécanismes sont décrits. Le premier agit sur l'entraînement : depuis Fable 5.2, les modèles commerciaux apprennent moins certaines connaissances techniques. Le second filtre les requêtes : à partir du prochain Opus, les questions sur le préentraînement, les tokeniseurs, les architectures, l'optimisation et le passage à l'échelle seront bloquées. La cible est celle des « compute multipliers », et trois risques sont invoqués : la prolifération de modèles sans garde-fous, une amélioration récursive de l'IA difficile à contrôler, et le rattrapage des laboratoires américains par leurs concurrents chinois. L'article précise ensuite les effets. Les requêtes bloquées sont redirigées vers un modèle antérieur. Le machine learning hors LLM (recommandation, détection de fraude) n'est pas visé, mais Anthropic reconnaît que des recherches légitimes pourront être touchées. Les évaluations internes ne montrent pas de dégradation notable en programmation et en machine learning classique. Viennent enfin trois points : l'erreur reconnue sur le dispositif de juin, le maintien de l'accès pour les équipes internes, et des restrictions possibles sur l'apprentissage par renforcement dans les générations futures, sans calendrier. L'ensemble prolonge les mesures annoncées début décembre pour ralentir le développement des modèles les plus avancés.

## 4. Citations et noms
**Citations** : rien de notable (l'article ne cite pas de phrase directe exploitable).

**Noms cités** :
- *Sam McCandlish* : cofondateur d'Anthropic, responsable de la politique de développement responsable, auteur de l'annonce.
- *Anthropic (Claude Opus 5.5, Claude Fable 5.2, prochain Claude Opus)* : modèle de référence pour le plafond de capacités, modèle déjà bridé à l'entraînement, et modèle qui inaugurera le filtrage.
- *Compute multipliers* : optimisations algorithmiques qui donnent les mêmes performances avec moins de calcul, cible de la restriction.

## 5. Mots-clés
sécurité, gouvernance IA, dépendance fournisseur, conception de produits IA, routage de modèles

## Lecture CPO
- **Implications** :
  - Une équipe qui construit des produits IA (fine-tuning, entraînement, optimisation d'inférence) doit vérifier que ses outils d'assistance au code ne seront pas bridés sur son cœur de métier, et prévoir un modèle alternatif.
  - Le routage silencieux vers un modèle antérieur change la qualité de service selon le sujet : il faut le détecter dans les evals et, sur l'API, décider en connaissance de cause de l'activer.
  - L'aveu sur la dégradation non annoncée de juin rappelle qu'un modèle peut changer sans préavis : surveiller la qualité en continu plutôt que la mesurer une fois au choix du fournisseur.
  - Le choix d'un fournisseur de modèles inclut désormais sa politique d'usage, au même titre que le prix et la performance.
- **Fiabilité** : article de presse qui rapporte la publication officielle d'Anthropic. Les justifications et les évaluations sur l'absence de dégradation viennent de l'éditeur lui-même, sans mesure indépendante. Pas de réaction de clients ni de chercheurs extérieurs.
- **Maturité** : Signal faible : une première restriction de domaine par un laboratoire de pointe, dont l'adoption par d'autres et les effets sur les clients restent à observer.
- **Réutilisation** : table ronde sur la dépendance aux fournisseurs de modèles (les capacités d'un modèle peuvent être retirées) ; présentation client DSI sur les critères de choix d'un modèle, politique d'usage comprise. Sujet sensible : citer la source sans commentaire sur la stratégie d'Anthropic.
