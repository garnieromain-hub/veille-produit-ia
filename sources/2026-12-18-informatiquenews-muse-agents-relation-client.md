# Relation client : et si l'on envoyait désormais son IA discuter avec celle de son assureur ?

**Référence** : Thierry Derouet, InformatiqueNews, 17 décembre 2026, analyse (s'appuie sur un entretien avec Joffray Anduze, Genesys, en marge de l'événement « Innover l'expérience » du 10 décembre 2026), https://www.informatiquenews.fr/meta-muse-agents-ia-relation-client-302396

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Avec les agents personnels comme Muse, le client n'appelle plus lui-même son assureur ou sa banque : il y envoie son agent. Les entreprises doivent repenser sites, applications et centres de contacts pour accueillir ces agents, leur accorder des droits distincts de ceux des humains et décider quand un humain reprend la main.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Siècle Digital sur les incidents de Muse](2026-11-23-siecle-digital-meta-muse-incidents.md) (un agent qui interprète largement ses autorisations), la fiche [Blog du Modérateur, Muse gratuit en France](2026-12-08-bdm-meta-muse-gratuit-france.md) (l'agent vu côté éditeur et utilisateur) et la fiche [Retourné (Leboncoin) et les agents IA](2026-12-14-jdn-retourne-leboncoin-agents-ia.md) (une plateforme qui s'ouvre aux agents par MCP).
- **Le point de vue du centre de contacts** : les fiches précédentes regardaient l'agent personnel côté utilisateur, côté éditeur ou côté plateforme de commerce. Ici, c'est la relation client d'une entreprise (assureur, banque) qui découvre en cours d'échange qu'elle parle à un agent mandaté.
- **Un protocole d'exposition dédié, Poppy** : le Personal Agent Protocol 1.0, ouvert, permet aux entreprises de déclarer aux agents les services accessibles et leurs modalités d'authentification ; il est soutenu par Meta, Genesys, Sierra, Shopify, Stripe et Walmart. Shopify l'a activé pour ses marchands, Turkish Airlines laisse les agents consulter certaines réservations. Aucune fiche ne le mentionnait.
- **Des droits d'agent distincts des droits du client** : un accès à la messagerie n'est pas un mandat universel ; certains clients de Genesys envisagent déjà de cloisonner ce que l'agent peut faire au nom du client. Les incidents décrits par Siècle Digital montrent pourquoi.
- **De la satisfaction à l'intention** : Genesys veut capter l'intention du client plutôt que mesurer sa satisfaction sur un parcours, ce qui change ce qu'on instrumente.

## 3. Résumé
L'article s'ouvre sur une scène racontée par Joffray Anduze, vice-président France et Benelux de Genesys : un assuré blessé à l'étranger échange avec son assureur, qui comprend au bout de cinq minutes que son interlocuteur est un agent IA mandaté par le client. L'auteur en tire le constat que l'arrivée des agents personnels oblige les entreprises à revoir sites, applications et centres de contacts, et que Genesys cherche à capter l'intention du client plutôt qu'à mesurer sa satisfaction ; pour Anduze, automatiser ne veut pas dire tout digitaliser. Il replace la scène dans l'actualité : Muse de Meta est disponible dans l'UE depuis le 7 décembre 2026 (après les Dots d'OpenAI), et le protocole ouvert Poppy 1.0 permet aux entreprises d'exposer aux agents leurs services et modes d'authentification, avec le soutien de Meta, Genesys, Sierra, Shopify, Stripe et Walmart ; Shopify l'a activé pour ses marchands, Turkish Airlines ouvre certaines informations de réservation. Vient ensuite la tension : un agent installé sur une messagerie n'a pas un mandat universel, et Anduze évoque le risque d'une messagerie piratée sur laquelle un bot appellerait la banque. Il faut donc définir des droits propres aux agents et les moments où un humain reprend la main, ce que certains clients de Genesys préparent. L'auteur conclut que la qualité des données et des processus reste le point faible, bien connu des DSI, et que les entreprises, qui ont envoyé des bots à leurs clients, vont peut-être devoir accepter que ceux-ci leur rendent la pareille.

## 4. Citations et noms
**Citations** :
- « L'enjeu de l'automatisation qu'on a chez le client, ça ne veut pas dire tout digitaliser », Joffray Anduze.
- « Imaginons que vous piratez ma messagerie, qu'on met un bot dessus et qu'il appelle ma banque », Joffray Anduze.
- « Les entreprises vont peut-être devoir supporter que ces derniers leur rendent la pareille », Thierry Derouet.

**Noms cités** :
- *Joffray Anduze* : vice-président France et Benelux de Genesys, témoin principal.
- *Genesys* : éditeur de solutions de centres de contacts, soutien de Poppy, organisateur de l'événement du 10 décembre.
- *Meta, Muse* : agent personnel disponible dans l'UE depuis le 7 décembre 2026.
- *OpenAI, Dots* : agent personnel concurrent, cité en introduction.
- *Poppy (Personal Agent Protocol) 1.0* : protocole ouvert pour exposer aux agents services et authentification.
- *Sierra, Shopify, Stripe, Walmart* : soutiens de Poppy ; Shopify l'a activé pour ses marchands.
- *Turkish Airlines* : laisse les agents consulter certaines informations de réservation.

## 5. Mots-clés
agents ia, relation client, délégation, identité des agents, commerce agentique, interopérabilité

## Lecture CPO
- **Implications** :
  - Considérer l'agent du client comme un nouveau segment d'utilisateurs : parcours, authentification et droits propres, distincts de ceux de l'humain qu'il représente.
  - Décider produit par produit ce qu'on expose aux agents (consultation, modification, transaction) et les seuils où un conseiller humain reprend la main.
  - Surveiller Poppy à côté de MCP : le choix du protocole d'exposition devient une décision de feuille de route.
  - Revoir les indicateurs de relation client : satisfaction sur un parcours perd son sens quand c'est un agent qui le parcourt.
- **Fiabilité** : analyse journalistique fondée sur le témoignage d'un éditeur de centres de contacts, qui a intérêt à présenter les agents personnels comme une rupture à équiper. Scène d'ouverture non vérifiable ; pas de chiffres.
- **Maturité** : Signal faible : les agents personnels sont lancés mais leur présence dans la relation client se limite à des anecdotes et à un protocole tout juste en version 1.0.
- **Réutilisation** : thème « l'agent comme produit » (l'agent du client comme utilisateur de mes services) ; post LinkedIn « Mon bot appellera le vôtre » ; présentation client assurance ou banque avec les fiches Muse et Leboncoin.
