# Développement agentique : coder avec l'IA, mais sans en mettre partout

**Référence** : Louis Derouet, InformatiqueNews, 21 décembre 2026, article (analyse tirée de témoignages à l'Oracle APEX Day, Paris, 8 décembre), https://www.informatiquenews.fr/oracle-apex-day-ia-developpement-agentique-risques-313419

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Les entreprises confient volontiers une partie du développement à l'IA, mais restent prudentes dès qu'il s'agit de mettre l'IA dans leurs applications métiers : le coût des modèles, l'inconstance des résultats et surtout la responsabilité des réponses produites freinent. Si développer devient bon marché, le frein pourrait se révéler d'abord organisationnel.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [Logiciel métier sur mesure : l'IA a fait chuter le coût, pas l'exigence](2026-12-22-jdn-sampaolo-logiciel-metier-sur-mesure.md) (le code ne coûte plus, la réflexion si), [Rent the AI. Own the Decisions](2026-12-21-cio-bakhtiary-louer-ia-posseder-decisions.md) (arbitrage construire ou acheter couche par couche) et [Build or buy à l'ère de l'IA (Mikrut, Figma)](2026-12-07-bdm-mikrut-figma-build-or-buy.md). Le discours dominant : l'IA va faire basculer l'arbitrage vers le « construire ».
- **Une dissociation nette entre l'IA pour construire et l'IA dans le produit** : les mêmes équipes qui codent avec l'IA renoncent à l'embarquer dans l'application livrée (FDJ United, Talan Québec). Les fiches précédentes traitaient le coût de construction, pas ce refus d'IA à l'exécution.
- **L'IA comme outil de compréhension de l'existant** : chez Bayard-Milan, deux sessions de deux heures avec Claude ont documenté une partie des règles de gestion d'une application de 2005. Cas concret de rétro-documentation, plus que de génération de code.
- **La responsabilité comme critère d'arbitrage, mais relative** : à propos d'Onet Airport Services, l'article propose de comparer le risque d'une réponse IA erronée à celui d'une recherche manuelle faite dans l'urgence, et non à un risque nul.
- **Des retours d'expérience français sur une plateforme low-code d'éditeur** (APEX), avec la réserve explicite qu'Oracle a intérêt à ce que l'on construise davantage chez lui.

## 3. Résumé
Le journaliste part d'un constat recueilli à l'Oracle APEX Day : on délègue volontiers du développement à l'IA, beaucoup moins l'IA elle-même dans les applications. Premier cas, Bayard-Milan : deux sessions de deux heures avec Claude ont permis de documenter une partie des règles de gestion d'une application de production de magazines datant de 2005 ; Julien Meunier y voit un métier qui a changé. Deuxième cas, FDJ United : avec plus de 6 000 fournisseurs et environ 2 000 acheteurs impliqués, le groupe a développé deux écrans avec l'intégrateur Sqorus sur APEX, sans licence supplémentaire par utilisateur ; Damien Brac, responsable de la transformation financière, résume la doctrine « acheter si on trouve, construire si on doit ». Le groupe renonce pour l'instant à l'IA dans cette application, pour des raisons de coût et de responsabilité. Troisième cas, Onet Airport Services : l'application Flight+ veut apporter l'information aux agents d'escale pendant des rotations très courtes ; interroger les manuels en langage naturel pose la question de la responsabilité, à comparer au risque d'une recherche manuelle sous pression. Quatrième cas, Talan Québec : face au coût et à l'inconstance des modèles, les équipes gardent l'automatisation classique et réservent l'IA aux cas indispensables, avec des opérations qui passent de plusieurs jours à quelques minutes. L'analyse finale : le faible coût du développement peut déplacer l'arbitrage achat/construction, Oracle y a intérêt, et les prestataires facturés à la journée pourraient être bousculés. L'article se clôt sur une question : si développer devient bon marché, les entreprises ne découvriront-elles pas que leur frein était d'abord organisationnel ?

## 4. Citations et noms
**Citations** :
- « Acheter si on trouve, construire si on doit », Damien Brac (FDJ United)

**Noms cités** :
- *Oracle APEX* : plateforme low-code d'Oracle, sujet de l'événement et socle des applications présentées.
- *Bayard-Milan* : éditeur de presse, utilise Claude pour documenter une application de 2005.
- *Julien Meunier* : informaticien chez Bayard-Milan (poste non précisé), témoigne de l'évolution de son métier.
- *FDJ United* : groupe de jeux, deux écrans achats construits sur APEX, sans IA embarquée.
- *Damien Brac* : responsable de la transformation financière de FDJ United, formule la doctrine achat/construction.
- *Sqorus* : intégrateur partenaire de FDJ United.
- *Onet Airport Services* : application Flight+ pour les agents d'escale.
- *Talan Québec* : cabinet qui conserve l'automatisation traditionnelle et limite l'IA aux cas indispensables.
- *Claude* : assistant d'Anthropic utilisé chez Bayard-Milan.

## 5. Mots-clés
build vs buy, développement assisté par IA, dette technique, responsabilité, retour d'expérience

## Lecture CPO
- **Implications** :
  - Distinguer dans les feuilles de route deux décisions différentes : utiliser l'IA pour construire (gain de productivité) et embarquer l'IA dans le produit (coût récurrent, variabilité, responsabilité).
  - Tester l'IA comme outil de rétro-documentation des applications anciennes avant une refonte ou une rationalisation du parc.
  - Juger le risque d'une fonctionnalité IA par rapport à la pratique actuelle (recherche manuelle sous pression), pas par rapport à un idéal sans erreur.
  - Anticiper la question posée aux prestataires au forfait jour : comment se partagent les gains de productivité du développement assisté.
- **Fiabilité** : article de journaliste, construit sur des témoignages d'un événement d'éditeur (Oracle), ce que l'auteur signale lui-même. Peu de chiffres (6 000 fournisseurs, 2 000 acheteurs, deux sessions de deux heures), aucun ROI mesuré.
- **Maturité** : Tendance émergente : plusieurs grands comptes français pratiquent le développement assisté, mais l'IA embarquée dans les applications métiers reste au stade de la réserve.
- **Réutilisation** : post LinkedIn sur « l'IA pour construire, pas forcément dans le produit » ; présentation client sur la rationalisation du parc (rétro-documentation par IA) ; table ronde sur le nouvel arbitrage construire ou acheter.
