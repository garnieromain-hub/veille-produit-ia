# School of Product 2026 : Le pari AI de Zefir, ce qui a vraiment changé

**Référence** : Charles Du Portal (d'après Chloé Lemarié, Senior PM chez Zefir), OCTO Talks (blog OCTO), 2 décembre 2026, compte rendu de conférence, https://blog.octo.com/sopo-2026--conference-de-chloe-lemarie

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
Chez Zefir, l'IA a été mise partout où elle pouvait l'être, et la leçon est que la confiance des utilisateurs progresse moins vite que les modèles : les usages visibles (IA vocale, chat signé « assistante IA ») ont déçu, tandis que l'IA discrète, intégrée au produit, a fait monter l'engagement. Le PM devient un « designer d'apprentissages ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Decathlon à la School of Product](2026-12-02-octo-school-of-product-decathlon-ia-agentique-pm.md) (adoption de l'IA par les PM), la fiche [Product Awards 2026](2026-12-01-le-ticket-product-awards-2026.md) (cas produits IA primés) et le discours dominant selon lequel un agent qui convertit aussi bien qu'un humain est un succès.
- **Un échec mesuré et assumé** : l'IA vocale « Claire » prenait 28 % de rendez-vous sur 800 appels, comme les commerciaux, mais les visites étaient annulées environ 4 points plus souvent. La métrique d'aval a fait abandonner l'agent. Rare retour où l'indicateur de conversion masquait un engagement plus faible.
- **Le coût de la tromperie** : la retouche photo par IA (environ 4 € contre 90 € pour un photographe) a suscité des plaintes sur environ 2 % des annonces pour rendu trompeur, d'où tri préalable, retouche seulement si nécessaire et droit d'annulation du vendeur.
- **L'IA en sous-couche fonctionne mieux** : une recommandation hebdomadaire personnalisée a fait passer les vendeurs connectés de 47 % à 52 % et les vendeurs revenant chaque semaine de 13 % à 18 %.
- **Le goulot passe au binôme PM et design** : mises en production triplées en un an, un PM pour cinq développeurs, et les « small rocks » confiés à la tech.

## 3. Résumé
Zefir vend des biens immobiliers via un collectif d'agents, autour de l'annonce. Chaque élément de l'annonce a été examiné pour voir si l'IA pouvait l'améliorer. Premier cas, la retouche photo : utile pour les agents de province qui photographient eux-mêmes, mais l'IA embellissait trop (pelouses reverdies, piscines turquoise), d'où des plaintes et des garde-fous. Deuxième cas, l'IA vocale Claire pour prendre les appels hors horaires : bon taux de rendez-vous, mais plus d'annulations, car les gens se sentent moins engagés face à une IA ; elle a été remplacée par un service externe. Le chat et les e-mails signés par l'IA ont aussi créé de l'insatisfaction, et un support vocal humain a été ajouté. Troisième cas, une IA discrète qui propose chaque semaine une action concrète au vendeur, avec un gain d'engagement. L'équipe doit alors fixer des règles plutôt que dessiner chaque écran, et choisir pour chaque action déléguée entre agir en informant ou demander l'accord (critères : contrainte légale, impact, réversibilité), sans réponse définitive. En interne, les mises en production ont triplé, les tests se font d'abord à la main sur un échantillon avec plusieurs modèles, et un cycle de deux semaines tient en quelques jours ; le temps avec les utilisateurs reste incompressible. La documentation passe par un canal Slack public par initiative, qui sert aussi de mémoire à l'IA, au prix d'une fatigue de lecture. Quatre principes concluent : la confiance avant la technologie, une IA discrète, expérimenter vite et n'industrialiser que ce qui marche, le PM comme designer d'apprentissages.

## 4. Citations et noms
**Citations** :
- « Les modèles d'IA progressent plus vite que la confiance des utilisateurs. » (Chloé Lemarié)
- « La frontière est parfois mince entre embellir et tromper » (Chloé Lemarié)

**Noms cités** :
- *Chloé Lemarié* : Senior PM chez Zefir, oratrice.
- *Zefir* : vente immobilière par « vente collective » et collectif d'agents.
- *Claire* : IA vocale de prise de rendez-vous, abandonnée.
- *Zia* : IA interne d'aide aux mandats, ventes et service client.
- *Lovable, Slack* : prototypage et documentation vivante.

## 5. Mots-clés
conception de produits IA, confiance, mesure de l'impact, retour d'expérience, rôle du PM, expérimentation

## Lecture CPO
- **Implications** :
  - Mesurer un agent client sur une métrique d'aval (annulation, rétention), pas seulement sur la conversion immédiate.
  - Préférer l'IA intégrée au parcours à l'IA mise en vitrine quand la confiance est l'enjeu.
  - Formaliser une grille de délégation (légal, impact, réversibilité) pour chaque action confiée à l'IA.
- **Fiabilité** : compte rendu OCTO d'une conférence organisée par OCTO (employeur de Romain). Chiffres déclaratifs de l'oratrice, sans méthode ni période précises (les 800 appels et les 4 points d'écart ne sont pas testés statistiquement). Praticienne qui raconte aussi ses échecs, ce qui renforce la crédibilité.
- **Maturité** : Tendance émergente : peu de retours publics documentent l'abandon d'un agent sur une métrique d'aval.
- **Réutilisation** : cas d'école pour une présentation client sur la conception de produits IA (« la conversion ne suffit pas ») ; post LinkedIn sur l'IA discrète.
