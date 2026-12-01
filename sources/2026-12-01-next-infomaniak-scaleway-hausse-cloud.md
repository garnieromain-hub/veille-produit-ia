# Infomaniak et Scaleway révisent à la hausse les tarifs de leur cloud public

**Référence** : Alexandre Laurent, Next, 30 novembre 2026, article, https://next.ink/270951/infomaniak-annonce-une-hausse-de-tarifs-sur-les-instances-de-son-cloud-public/

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
La flambée du prix des composants, mémoire vive en tête, arrive maintenant sur la facture cloud des clients : Infomaniak triple au 1er janvier 2027 le prix de ses instances de plus de 4 Go de RAM, et Scaleway relève une seconde fois ses tarifs en six mois. Les hébergeurs européens, qui se vendaient aussi sur la stabilité des prix, répercutent désormais une partie de la hausse.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Gartner sur les dépenses IT 2027](2026-11-13-gartner-depenses-it-2027.md), qui annonçait une « memflation » répercutée sur serveurs et stockage jusqu'en 2027, la fiche [LMI sur les priorités budgétaires](2026-11-25-lmi-techshow-priorites-budgets-it-cyber.md) (pression du coût des composants) et la fiche [Reuters sur le cloud souverain](2026-11-24-lmi-reuters-cloud-souverain-europe.md).
- **La memflation se traduit en grilles tarifaires précises** : là où Gartner décrivait une tendance macro, l'article donne les coefficients appliqués au 1er janvier 2027 (x1,3 jusqu'à 4 Go de RAM, x3 au-delà, x1,5 pour les GPU chez Infomaniak ; jusqu'à +105 % sur une base de données managée chez Scaleway).
- **Des chiffres d'achat fournis par un hébergeur** : entre janvier 2025 et septembre 2026, 96 Go de DDR5 coûtent 6,2 fois plus cher, un SSD de 4 To 5,1 fois, un disque de 24 To 1,9 fois ; la mémoire représenterait 61 % du coût d'un serveur type.
- **La hausse touche aussi le parc existant** : chez Infomaniak, les nouveaux tarifs s'appliquent aux instances déjà en service, pas seulement aux nouvelles commandes, ce qui frappe directement les budgets 2027 déjà votés.
- **Les alternatives souveraines ne protègent pas du choc de prix** : après OVHcloud et Scaleway au printemps 2026, c'est un nouvel argument à intégrer dans les comparaisons entre hyperscalers et cloud européen.

## 3. Résumé
Infomaniak annonce qu'au 1er janvier 2027 les prix de son cloud public augmentent de 30 % pour les instances de 4 Go de RAM ou moins, triplent au-delà (jusqu'à +200 %) et progressent de 50 % pour les instances GPU, existantes comme nouvelles. L'hébergeur suisse invoque l'envolée du prix des composants, assure avoir absorbé la hausse jusqu'ici et n'en répercuter qu'une partie pour rester attractif, et rappelle que ses tarifs n'avaient pas bougé depuis le lancement de l'offre en 2021. Next replace l'annonce dans l'actualité de l'entreprise, passée sous le contrôle d'une fondation et introduite en bourse à Zurich le 1er octobre. L'article détaille ensuite les prix d'achat communiqués par Infomaniak entre janvier 2025 et septembre 2026 (DDR5 x6,2, SSD x5,1, disque dur x1,9), soit un serveur trois à quatre fois plus cher qu'au début de 2025 ; sur une machine de 128 cœurs avec 2,3 To de RAM et 61 To de SSD, la mémoire pèserait 61 % du coût d'acquisition. Vient ensuite Scaleway, qui annonce une hausse au 1er janvier 2027 après une première révision en juin 2026 (la première en plus de trois ans), en invoquant l'accentuation des tensions sur les composants. La hausse est ciblée sur les offres les plus contraintes en matériel : les bases de données managées sont les plus touchées, jusqu'à +105 % pour le nœud DB-DEV-M (de 0,0183 à 0,0376 euro de l'heure), tandis que d'autres offres ne bougent pas. Scaleway augmente aussi certains noms de domaine et conseille de les renouveler avant l'échéance. L'article rappelle enfin qu'OVHcloud et Scaleway avaient déjà relevé leurs prix au printemps 2026.

## 4. Citations et noms
**Citations** :
- « Cependant, la demande continue de croître et les prix ne redescendent pas », Infomaniak
- « Nous avons choisi de n'en répercuter qu'une partie sur nos tarifs », Infomaniak
- « Loin de se stabiliser, les tensions mondiales sur les composants matériels se sont encore accentuées », Scaleway

**Noms cités** :
- *Alexandre Laurent* : journaliste de Next, auteur de l'article.
- *Infomaniak* : hébergeur suisse, auteur de la hausse la plus forte et des chiffres sur le coût des composants.
- *Scaleway* : hébergeur français (groupe Iliad), seconde hausse en 2026, ciblée sur les bases de données managées.
- *OVHcloud* : hébergeur français, cité pour sa hausse du printemps 2026.
- *Bourse de Zurich (SIX)* : lieu de l'introduction en bourse d'Infomaniak le 1er octobre.

## 5. Mots-clés
budgets IT, infrastructure IA, souveraineté, coût total de possession, FinOps

## Lecture CPO
- **Implications** :
  - Revoir les business cases 2027 des produits hébergés en cloud : la hausse touche le parc existant, pas seulement les nouveaux déploiements, et elle est la plus forte sur les instances gourmandes en mémoire et les bases managées.
  - Ajouter le risque de prix matériel dans les comparaisons hyperscaler contre cloud européen : la souveraineté ne garantit pas la stabilité tarifaire.
  - Faire un passage FinOps sur le dimensionnement en mémoire (instances surdimensionnées, bases de développement laissées actives) avant le 1er janvier.
  - Pour les comités de portefeuille, c'est un coût subi qui réduit l'enveloppe disponible pour les nouveaux produits.
- **Fiabilité** : article de presse factuel fondé sur les annonces des hébergeurs ; les chiffres de prix d'achat viennent d'Infomaniak, qui a intérêt à justifier sa hausse, et ne sont pas recoupés par une source indépendante.
- **Maturité** : Pratique établie : trois hébergeurs européens majeurs ont relevé leurs prix en 2026, la répercussion de la memflation sur le cloud est désormais un fait et non une prévision.
- **Réutilisation** : post LinkedIn « La memflation arrive sur votre facture cloud au 1er janvier » avec les coefficients ; présentation client DSI sur les budgets 2027 et le FinOps ; illustration dans un article OCTO sur souveraineté et coût total de possession.
