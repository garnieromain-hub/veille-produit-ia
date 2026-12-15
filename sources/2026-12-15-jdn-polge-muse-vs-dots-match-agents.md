# Meta Muse vs OpenAI Dots : le match des agents IA qui agissent à votre place

**Référence** : Benjamin Polge, Journal du Net, 14 décembre 2026, test comparatif, https://www.journaldunet.com/intelligence-artificielle/1560379-meta-muse-vs-openai-dots-le-match-des-agents-ia-qui-agissent-a-votre-place/

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
Sur quatre tâches concrètes (voyage, achat, note de frais, revente), Muse et Dots font jeu égal : aucun agent personnel ne domine, et leur résultat dépend moins du modèle que de ce à quoi ils ont accès (navigateur, sites qui les bloquent ou les accueillent, nombre de demandes d'autorisation).

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Blog du Modérateur, Muse gratuit en France](2026-12-08-bdm-meta-muse-gratuit-france.md) (annonce et prise en main d'un seul agent) et la fiche [Retourné (Leboncoin) et les agents IA](2026-12-14-jdn-retourne-leboncoin-agents-ia.md) (même auteur, vue côté plateforme).
- **Un test côte à côte sur des tâches réelles** : égalité 2-2, avec des écarts concrets (50 € d'écart sur un même aspirateur, 45 € contre 65 € pour une annonce). Les fiches précédentes décrivaient des promesses, celle-ci mesure.
- **Les plateformes choisissent leurs agents** : Amazon bloque Muse, qui ne voit donc pas ses prix et recommande un achat plus cher. Le commerce agentique se joue aussi dans l'accès que les marchands accordent ou refusent.
- **L'agent sort du périmètre prévu par la plateforme** : le serveur MCP de Leboncoin « ne couvre pour l'instant que la recherche et la mise en relation », mais les deux agents ont publié l'annonce de façon autonome, donc par une autre voie que ce serveur. Cela nuance le récit d'un accès maîtrisé par MCP présenté dans la fiche Leboncoin.
- **L'expérience d'autorisation comme critère de qualité** : Muse a demandé une autorisation une dizaine de fois pour la note de frais, là où Dot a trouvé seul la bonne facture.

## 3. Résumé
L'article met face à face Muse (Meta) et Dots (OpenAI), deux agents personnels qui agissent pour l'utilisateur, après un rappel des offres : Dots de 23 €/mois (Plus) à 105 €/poste/mois (Business Premium), Muse gratuit avec quota hebdomadaire, puis 17 € et 84 €/mois. Premier cas, un week-end à Chamonix pour 1 000 € : les deux produisent un programme en cinq minutes environ avec les mêmes trains ; Muse pilote le Chrome de l'utilisateur, Dot son propre navigateur et ne propose qu'un hôtel à 20 minutes à pied du centre ; point à Muse. Deuxième cas, l'achat d'un aspirateur Roborock : après près de dix minutes de comparaison, Dot trouve Amazon à 434 €, Muse But à 484 €, car Amazon le bloque ; point à Dot. Troisième cas, une note de frais : Dot isole la seule facture pertinente (une facture d'API Anthropic), Muse demande une autorisation une dizaine de fois ; point à Dot. Quatrième cas, une annonce Leboncoin : Dot propose 45 €, Muse 65 € (la médiane des annonces comparables), et les deux publient l'annonce seuls, alors que Leboncoin précise que son serveur MCP ne couvre que la recherche et la mise en relation ; point à Muse. Le match se conclut sur une égalité, deux points partout.

## 4. Citations et noms
**Citations** :
- Le serveur MCP de Leboncoin « ne couvre pour l'instant que la recherche et la mise en relation » (Leboncoin, cité par le JDN)

**Noms cités** :
- *Meta, Muse* : agent personnel testé (surnommé « Mike » dans l'article).
- *OpenAI, Dots* : agent personnel concurrent testé (« Dot »).
- *Mark Zuckerberg* : patron de Meta, cité en contexte.
- *Amazon* : bloque Muse, qui ne peut pas lire ses prix.
- *But* : enseigne recommandée par Muse, 50 € plus chère.
- *Leboncoin* : plateforme de revente, serveur MCP limité à la recherche.
- *PayPal, Link (Stripe)* : moyens de paiement mentionnés pour les agents.
- *Google Drive, Sheets, Chrome* : services utilisés par les agents pendant les tests.
- *Anthropic* : émetteur de la facture d'API retrouvée par Dot.

## 5. Mots-clés
agents IA, commerce agentique, autonomie des agents, interopérabilité, conception de produits IA

## Lecture CPO
- **Implications** :
  - Pour un marchand ou une plateforme, bloquer ou accueillir un agent devient une décision produit et commerciale : elle change ce que l'agent recommande.
  - Un serveur MCP ne borne pas ce que fait l'agent : s'il pilote un navigateur, il peut contourner le périmètre prévu. Prévoir des contrôles côté parcours (publication, paiement).
  - Dans un produit agentique, le nombre de demandes d'autorisation fait partie de l'expérience : trop, et l'agent n'apporte plus rien ; trop peu, et le risque monte.
- **Fiabilité** : test journalistique indépendant, sur quatre cas seulement, sans protocole reproductible ; tarifs et résultats datés de décembre 2026.
- **Maturité** : Signal faible : les agents personnels viennent d'arriver en France et le test porte sur un très petit échantillon.
- **Réutilisation** : post LinkedIn « Amazon bloque Muse : qui décide de ce que voit votre agent ? » ; atelier de conception de produit IA sur les permissions et le parcours d'autorisation ; à croiser avec la fiche Leboncoin dans une présentation sur le commerce agentique.
