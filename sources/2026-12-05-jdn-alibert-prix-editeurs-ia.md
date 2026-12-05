# IA : les éditeurs de logiciels face à la question du prix

**Référence** : Laurence Alibert, Journal du Net, 3 décembre 2026, tribune, https://www.journaldunet.com/intelligence-artificielle/1559179-ia-les-editeurs-de-logiciels-face-a-la-question-du-prix/

**Axe** : IA appliquée au produit (Investissement tech)

## 1. L'idée clé
L'IA rend obsolète la facturation par utilisateur, qui ne reflète plus ni les coûts (chaque requête consomme du calcul) ni la valeur (un agent efficace réduit le nombre de licences). Le modèle de prix doit être décidé dès la conception du produit, car il impose ce qu'on doit mesurer.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Les DSI et la tarification au résultat](2026-11-24-cio-tarification-au-resultat-dsi-sceptiques.md) (vue acheteur), la fiche [La fraude aux tokens](2026-11-20-willison-claire-vo-fraude-tokens.md) (risque de coût d'usage pour l'éditeur) et la fiche Salesforce du jour.
- **Le prix comme exigence de conception** : facturer à la consommation impose de mesurer finement les tokens, facturer au résultat impose de prouver qu'une tâche a abouti. Ces indicateurs doivent être prévus dès le départ, sinon il faut reprendre des développements. Angle rarement traité côté produit.
- **Le paradoxe du siège** : plus le produit est efficace, moins le client a besoin de licences, et moins l'éditeur est payé.
- Pour le reste (usage, hybride, résultat), panorama connu ; la recommandation de combiner les formules n'est pas nouvelle.

## 3. Résumé
L'autrice part du constat qu'un logiciel classique coûte à peu près la même chose quel que soit son usage, alors qu'avec l'IA chaque requête consomme du calcul : un client très actif peut coûter nettement plus cher qu'un client occasionnel au même abonnement. Côté valeur, quand un agent traite seul les demandes, le nombre d'utilisateurs connectés ne dit plus rien du travail accompli. Elle en déduit que le prix influence la conception du produit. Elle présente trois modèles : l'usage (proche des coûts, mais revenus difficiles à prévoir et suivi de consommation à fournir au client), l'hybride (abonnement avec un volume inclus, par exemple 500 documents par mois, puis facturation à l'unité, plus facile à faire accepter aux directions financières) et le résultat (le client ne paie que les demandes résolues ; l'éditeur doit définir le succès et supporte le coût des échecs, ce qui pèse sur sa marge). Elle cite le baromètre France Num 2026 (40 % des TPE et PME utilisent au moins une solution d'IA, contre 13 % en 2024) et Dario Amodei, qui anticipe des modèles économiques tenant compte d'écarts de valeur énormes entre usages. Conclusion : aucun modèle ne s'impose, il faut combiner et faire évoluer les formules, et la façon de facturer dit ce que l'éditeur pense vendre.

## 4. Citations et noms
**Citations** :
- « les éditeurs auraient tort de chercher le modèle idéal » (Laurence Alibert)

**Noms cités** :
- *Dario Amodei* : dirigeant d'Anthropic, cité (podcast de Dwarkesh Patel, février 2026) sur la valeur très variable des usages.
- *France Num* : baromètre 2026 de l'usage de l'IA dans les TPE et PME.

## 5. Mots-clés
tarification IA, modèle économique, conception de produits IA, mesure de la valeur, coûts des tokens

## Lecture CPO
- **Implications** :
  - Décider le modèle de prix d'une fonctionnalité IA en discovery, pas au lancement, et instrumenter les métriques correspondantes (consommation, résultat).
  - Définir « résultat » de façon contractuelle avant de proposer un prix au résultat.
  - Prévoir un tableau de consommation pour le client si la facturation est à l'usage.
- **Fiabilité** : tribune d'une autrice dont la fonction n'est pas précisée sur la page ; pas d'étude propre ; seul chiffre sourcé : France Num. Argumentation claire mais sans retour d'expérience.
- **Maturité** : Tendance émergente : les éditeurs testent les trois modèles, aucun ne domine.
- **Réutilisation** : atelier de discovery « le prix comme exigence produit » ; à associer à la fiche Salesforce pour montrer les deux côtés de la facture.
