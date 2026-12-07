# Build or buy à l'ère de l'IA : « Le SaaS ne va pas disparaître », selon James Mikrut (Figma)

**Référence** : Matthieu Eugène, Blog du Modérateur, 7 décembre 2026, entretien (en marge du Tech.Rocks Summit), https://www.blogdumoderateur.com/build-buy-ere-ia-saas-pas-disparaitre-james-mikrut-figma/. Article marqué « réservé aux membres », mais texte complet lisible.

**Axe** : Portefeuille numérique (Product management)

## 1. L'idée clé
Entre tout développer et tout acheter, il existe une troisième voie : partir d'une base open source extensible et typée, et ne coder que la logique propre à l'entreprise. Le SaaS ne disparaîtra pas, car un logiciel coûte bien plus que son code (maintenance, sécurité, infrastructure, reprise après sinistre) ; certains éditeurs pourraient en revanche vendre des « contrats logiciels » que le client étend lui-même, avec un agent comme ingénieur détaché.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Colisto sur le build versus buy](2026-11-23-cio-colisto-build-versus-buy-ia.md) (l'IA réduit le coût de création, pas celui de possession), la fiche [Medjaoui](2026-11-25-itforbusiness-medjaoui-acheter-ou-developper.md) (le DSI reclasse son portefeuille et retrouve une option de sortie) et la fiche [Haentjens](2026-11-27-itsocial-haentjens-hyperpersonnalisation-logiciel.md) (l'éditeur devient un socle que l'IA personnalise).
- **Une troisième option concrète, l'open source extensible** : Colisto évoquait « étendre l'existant » ; Mikrut précise le critère technique, des frameworks typés avec des conventions fortes, qui se prêtent mieux au code généré par des agents que des outils peu structurés comme WordPress.
- **Le « contrat logiciel » plutôt que l'API** : le contrat entre éditeur et client pourrait devenir du code que le client étend avec un agent. Haentjens voyait l'IA configurer le produit ; ici, c'est le client qui code par-dessus, dans un cadre fourni par l'éditeur.
- **Le rééquilibrage des effectifs vers le design et le produit** : puisque le code est écrit par des agents, l'intention compte plus que l'implémentation ; argument côté composition d'équipe, absent des fiches Colisto et Medjaoui centrées sur le DSI.
- Pour le reste (coût de possession, sécurité, maintenance, outils internes de hackathon mis en production), redite de la fiche Colisto.

## 3. Résumé
Mikrut, designer devenu développeur, raconte la naissance de Payload : en agence, il changeait de pile à chaque contrat, et Klarna lui a imposé WordPress faute de pouvoir lui vendre Contentful ou Sanity. Il a donc construit son propre CMS en TypeScript, passé par Y Combinator en 2022 et racheté par Figma en juin 2025 ; il y est aujourd'hui PM. Son talk au Tech.Rocks Summit défend « ni tout développer, ni tout acheter » : partir d'un socle open source extensible et ne coder que ce qui manque, les LLM changeant l'équation. L'erreur la plus fréquente qu'il observe : l'outil interne né d'un hackathon en vibe coding, mis en production sans réflexion, qui réinvente OAuth 2.0 sur une version obsolète de Next.js ; il réclame une gouvernance et une sécurité prises au sérieux. Ce qui distingue une bonne équipe tech : l'ingénierie n'a jamais été aussi rapide, il faut rééquilibrer vers le design et le produit, car l'intention compte plus que le code. Les éditeurs SaaS n'ont pas à s'inquiéter : reconstruire Salesforce en un week-end est risqué, mais certains deviendront des « contrats logiciels » extensibles. Enfin, les designers n'ont pas besoin d'apprendre à coder : les ingénieurs relisent le code, eux doivent approfondir leur métier en s'aidant des LLM.

## 4. Citations et noms
**Citations** :
- « Si vous lancez un nouvel outil interne chaque jour, c'est le Far West », James Mikrut
- « Un logiciel, c'est bien plus que du code », James Mikrut
- « Ils n'ont pas besoin d'apprendre à coder, laissez ça aux ingénieurs. » (à propos des designers), James Mikrut

**Noms cités** :
- *James Mikrut* : cofondateur de Payload, aujourd'hui PM chez Figma, interviewé.
- *Payload* : CMS open source en TypeScript, racheté par Figma en juin 2025.
- *Figma* : employeur actuel de Mikrut, acquéreur de Payload.
- *Klarna* : client d'agence qui a imposé WordPress, à l'origine de Payload.
- *WordPress, Contentful, Sanity, Laravel* : alternatives citées ; WordPress comme contre-exemple de framework peu adapté au code généré.
- *Salesforce* : exemple de SaaS qu'il serait risqué de reconstruire en un week-end.
- *Next.js, OAuth 2.0* : exemples de briques mal réinventées ou obsolètes dans les outils vibe codés.
- *Tech.Rocks Summit* : conférence où Mikrut a présenté son talk.

## 5. Mots-clés
build vs buy, vibe coding, open source, coût total de possession, éditeurs logiciels, gouvernance IA

## Lecture CPO
- **Implications** :
  - Ajouter l'option « socle open source extensible » aux arbitrages de portefeuille, à côté de l'achat SaaS et du développement interne, avec un critère explicite : le socle est-il typé et structuré pour du code généré ?
  - Encadrer les outils internes nés de hackathons : un passage obligé (sécurité, propriétaire, maintenance) avant toute mise en production.
  - Aux renouvellements, demander aux éditeurs s'ils offrent un cadre d'extension par le client (code, agents), et pas seulement une API.
  - Revoir la composition des équipes : plus de design et de produit si l'implémentation est déléguée aux agents.
- **Fiabilité** : fondateur d'un CMS open source devenu salarié de Figma, donc intéressé à la thèse « extensible open source » et au maintien des éditeurs. Aucun chiffre ; avis de praticien.
- **Maturité** : Tendance émergente : le débat build or buy rouvert par l'IA est très présent ce mois-ci, mais le modèle du « contrat logiciel » reste une projection.
- **Réutilisation** : article OCTO sur la rationalisation du parc applicatif (trois options au lieu de deux, avec Colisto et Medjaoui) ; post LinkedIn « un logiciel, c'est bien plus que du code » ; table ronde éditeurs contre DSI sur l'avenir du SaaS.
