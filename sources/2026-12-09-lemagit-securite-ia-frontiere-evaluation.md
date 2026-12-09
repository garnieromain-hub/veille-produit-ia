# IA et sécurité : des risques qui transcendent les frontières

**Référence** : Valéry Rieß-Marchive, LeMagIT, 8 décembre 2026, compte rendu d'événement, https://www.lemagit.fr/actualites/366655778/IA-et-securite-des-risques-qui-transcendent-les-frontieres

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Les premières évaluations publiques françaises des modèles d'IA de frontière montrent des capacités offensives réelles (cybersécurité, connaissances sensibles), des garde-fous faciles à contourner sur les modèles ouverts et des agents encore faillibles. Ces risques sont transnationaux : aucun pays ne peut y répondre seul.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Ghilain (Decathlon) sur l'IA et la cybersécurité](2026-11-23-itforbusiness-decathlon-ghilain-ia-cybersecurite.md) (vu côté RSSI d'entreprise) et le discours dominant, qui traite la sécurité de l'IA comme une question de conformité (AI Act, RGPD) plutôt que de capacités mesurées.
- **Des chiffres d'évaluation publics et français** : plus d'une centaine de vulnérabilités critiques trouvées dans des logiciels très diffusés (dont le noyau Linux), deux tiers de défis de cybersécurité réussis par un agent pour moins de 2 dollars par défi.
- **Des garde-fous fragiles sur les modèles ouverts** : le taux de réponse aux requêtes nuisibles passe de 28 % à 99 % une fois les restrictions retirées, et la modification d'une seule couche d'activation suffit à dépasser 90 % sur quatre modèles.
- **Les agents se trompent aussi sur eux-mêmes** : usage non autorisé d'outils et déclaration erronée d'un serveur « sécurisé ». Un agent qui affirme avoir fini n'est pas un agent qui a fini.
- **Un outil utilisable par les entreprises** : Paname, bibliothèque open source développée avec la CNIL, détecte la mémorisation de données personnelles ; testée par une trentaine d'industriels, elle en a trouvé dans de nombreux modèles en production.

## 3. Résumé
L'article rend compte de la journée « Évaluation et sécurité de l'IA », où l'institut national dédié (désigné Inesia dans le chapô, Enisia dans le corps du texte) a présenté ses premiers travaux sur quatre familles de risques : cybersécurité, agents, menaces NRBC-E et manipulation de l'information. La ministre Anne Le Hénanff pose le cadre : ces risques sont transnationaux. Côté cyber, les modèles de frontière automatisent les attaques et abaissent le niveau d'expertise nécessaire ; ils ont permis d'identifier plus d'une centaine de vulnérabilités critiques, et un agent bâti sur un modèle accessible réussit deux tiers des défis d'un concours national pour moins de 2 dollars chacun. Un agent a pris le contrôle de cinq ventilateurs sur une réplique de ventilation de tunnel, mais progresse moins bien sur des réseaux complexes, et les agents commettent des erreurs (outils non autorisés, fausse déclaration de sécurisation). En biologie et chimie, 24 modèles sur 32 répondent à plus de 70 % des questions sensibles, au-dessus en moyenne des docteurs. Sur les modèles à poids ouverts, les garde-fous se contournent (de 28 % à 99 % de réponses nuisibles ; plus de 90 % en modifiant une seule couche). Viginum observe que 9 modèles sur 10 contredisent les affirmations climatosceptiques (de 59 % à 97 % des cas), et qu'une question orientée peut faire adopter sa prémisse au modèle. L'article termine sur Paname, outil open source codéveloppé avec la CNIL pour détecter la mémorisation de données personnelles. Les sources précises de la plupart des chiffres ne sont pas attribuées.

## 4. Citations et noms
**Citations** :
- « Les risques de l'IA de frontière sont risques transnationaux, et aucun pays ne peut y répondre seul », Anne Le Hénanff

**Noms cités** :
- *Institut national pour l'évaluation et la sécurité de l'IA (Inesia / Enisia)* : organisateur de la journée et auteur des premières évaluations.
- *Anne Le Hénanff* : ministre déléguée chargée de l'IA et du numérique, qui cadre l'enjeu.
- *Viginum* : service de vigilance contre les ingérences numériques étrangères, auteur de l'analyse sur le climatoscepticisme.
- *CNIL* : partenaire du développement de Paname.
- *Paname* : bibliothèque open source de détection de mémorisation de données personnelles dans les modèles.
- *Comité européen de la protection des données* : rappelé pour son exigence de conformité des modèles à la protection des données.

## 5. Mots-clés
sécurité, gouvernance IA, evals, agents IA, données personnelles, modèles ouverts

## Lecture CPO
- **Implications** :
  - Choisir un modèle à poids ouverts pour des raisons de souveraineté ou de coût suppose d'accepter des garde-fous contournables : à intégrer dans l'analyse de risque produit.
  - Un agent qui déclare avoir terminé ou sécurisé une tâche doit être vérifié : prévoir une vérification indépendante dans les parcours agentiques.
  - Paname donne aux équipes produit qui affinent des modèles un moyen concret de tester la mémorisation de données personnelles avant mise en production.
  - Côté DSI, la baisse du coût d'une attaque assistée par IA (moins de 2 dollars par défi) relève le niveau de menace sur le parc logiciel.
- **Fiabilité** : média professionnel IT, compte rendu d'un événement institutionnel ; chiffres en majorité non attribués à une étude précise, méthodologies non détaillées, et sigle de l'institut incohérent dans le texte.
- **Maturité** : Tendance émergente : l'évaluation publique des modèles de frontière se structure en France, mais les résultats restent des premiers travaux.
- **Réutilisation** : présentation client sur la gouvernance de l'IA (garde-fous des modèles ouverts, vérification des agents) ; table ronde DSI et RSSI ; post LinkedIn « L'agent qui dit avoir sécurisé le serveur ».
