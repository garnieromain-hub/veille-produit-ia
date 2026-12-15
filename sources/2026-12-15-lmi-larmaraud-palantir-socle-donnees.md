# IA en entreprise : pourquoi le socle de données précède le modèle

**Référence** : Paul Larmaraud, Le Monde Informatique, 14 décembre 2026, article d'analyse (à partir de l'annonce du partenariat Palantir et Thinking Machines Lab du 10 décembre 2026), https://www.lemondeinformatique.fr/donnees-ia/ia-en-entreprise-pourquoi-le-socle-de-donnees-precede-le-modele

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Spécialiser un modèle sur ses propres données ne vaut que si l'entreprise a d'abord transformé ses décisions métiers en données exploitables : savoir non seulement ce qui s'est passé, mais pourquoi une décision a été prise. Le socle de données (sources de référence, entités métiers, droits, traces de décision) est utile quel que soit le modèle choisi demain.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Sacolick, la couche de contexte IA](2026-12-02-cio-sacolick-couche-contexte-ia.md), la fiche [Devoteam et AWS, les FDE](2026-12-11-lemagit-devoteam-aws-fde.md) (ontologie et harnais comme livrables) et la fiche [Kerravala, entreprise agentique](2026-11-27-cio-kerravala-entreprise-agentique.md) (couche sémantique et ontologie). Le discours dominant parle de donner du contexte aux agents ; celui-ci parle de les entraîner.
- **Les traces de décision comme matière d'entraînement** : le partenariat Palantir et Thinking Machines Lab permet de constituer des jeux d'entraînement dans Foundry à partir des décisions passées, d'ajuster des modèles avec Tinker puis de les servir dans AIP. On passe du contexte injecté au moment de la requête à un savoir-faire inscrit dans les poids du modèle.
- **La propriété des poids, mais pas l'indépendance** : le client conserve les poids issus de l'ajustement (selon le communiqué), mais l'article rappelle que la licence du modèle initial, l'export et l'infrastructure d'exécution conditionnent la réversibilité réelle.
- **Un garde-fou contre l'effet de mode** : la spécialisation n'est pas nécessaire partout ; une recherche documentaire avec un modèle généraliste ou des règles déterministes peuvent suffire. La préparation du socle, elle, est utile dans tous les cas.
- **Le tri entre bonnes et mauvaises décisions** : pour que les usages deviennent un patrimoine réutilisable, il faut distinguer les décisions réussies des erreurs, documenter leur contexte et mesurer leurs résultats, sans quoi on entraîne le modèle sur ses propres erreurs.

## 3. Résumé
L'article part de l'annonce, le 10 décembre 2026, d'un partenariat entre Palantir et Thinking Machines Lab pour permettre aux clients de spécialiser des modèles à partir de leurs données opérationnelles. Il en tire une question pour les DSI : comment transformer les décisions métiers en données exploitables. Une entreprise industrielle peut avoir des décennies de commandes, d'incidents et de rapports de maintenance qui disent ce qui s'est passé, rarement pourquoi ; ce savoir est dispersé entre logiciels ou détenu par les collaborateurs. L'ontologie de Palantir représente les objets métiers, leurs relations et les actions qui les modifient, pour relier décisions, données et processus. Le dispositif annoncé construit des jeux d'entraînement dans Foundry à partir des traces de décision, ajuste les modèles Inkling avec Tinker et les met en service dans AIP ; il ne s'agit pas d'entraîner un modèle depuis zéro mais d'ajuster un modèle existant, et le client garde les poids. Les usages de l'IA peuvent ainsi devenir un patrimoine réutilisable, à condition de trier les bonnes décisions, de documenter le contexte et de mesurer les résultats. L'article conclut sur ce que les DSI peuvent préparer : la spécialisation n'est pas toujours utile, mais identifier les sources de référence, modéliser les entités métiers, définir les droits et conserver les traces de décision l'est toujours. La propriété des poids ne garantit pas l'indépendance (licence, export, infrastructure). Pour les entreprises européennes, PME et ETI comprises, l'enjeu est de pouvoir choisir demain comment exploiter leur savoir-faire sans refaire leur SI à chaque évolution de l'IA. Aucun chiffre n'est donné.

## 4. Citations et noms
**Citations** :
- « Il ne s'agit pas d'entraîner un grand modèle de langage à partir de zéro » (Paul Larmaraud).

**Noms cités** :
- *Palantir* : éditeur de Foundry et AIP, dont l'ontologie relie objets métiers, relations et actions.
- *Thinking Machines Lab* : laboratoire d'IA, fournisseur de Tinker (outil d'ajustement de modèles) et des modèles Inkling.
- *Foundry* : plateforme de données de Palantir, où sont constitués les jeux d'entraînement.
- *AIP* : plateforme d'IA de Palantir, où les modèles ajustés sont mis en service.
- *Ontologie* : modélisation des entités métiers, de leurs relations et des actions qui les modifient.

## 5. Mots-clés
gouvernance des données, gestion des connaissances, ingénierie du contexte, réversibilité, souveraineté, spécialisation de modèles

## Lecture CPO
- **Implications** :
  - Pour un produit IA métier, instrumenter dès maintenant la capture des décisions et de leur justification (qui, pourquoi, avec quel résultat) : c'est la donnée la plus rare et la plus précieuse pour une éventuelle spécialisation.
  - Avant tout projet d'ajustement de modèle, tester les alternatives moins coûteuses (modèle généraliste avec recherche documentaire, règles déterministes) : critère d'arbitrage pour le portefeuille.
  - Dans les contrats, ne pas se contenter de la propriété des poids : vérifier la licence du modèle de base, les conditions d'export et l'infrastructure d'exécution.
- **Fiabilité** : article de journaliste, prudent et non promotionnel, mais fondé sur un communiqué d'éditeurs ; aucune donnée de résultat ni retour client.
- **Maturité** : Signal faible : la spécialisation de modèles sur les traces de décision vient d'être annoncée et n'a pas de retour d'usage ; la préparation du socle de données relève en revanche de la pratique établie.
- **Réutilisation** : article OCTO sur la donnée de décision comme actif produit ; présentation client DSI (les quatre chantiers du socle, valables quel que soit le modèle) ; table ronde souveraineté sur la différence entre propriété des poids et réversibilité.
