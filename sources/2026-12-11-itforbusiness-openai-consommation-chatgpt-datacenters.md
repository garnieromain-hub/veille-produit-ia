# OpenAI dévoile les consommations de ChatGPT en pleine fronde contre les datacenters

**Référence** : Laurent Delattre, IT for Business, 10 décembre 2026, article d'analyse (à partir du rapport d'OpenAI « Inference Water and Energy Use »), https://www.itforbusiness.fr/empreinte-ecologique-chatgpt-openai-datacenters-111053

**Axe** : Investissement tech

## 1. L'idée clé
OpenAI publie pour la première fois des chiffres d'énergie et d'eau par requête ChatGPT, au moment où l'opposition aux datacenters monte. Mais une moyenne unitaire, mesurée sur un périmètre étroit et sans volumes agrégés, ne répond pas à la vraie question, qui est l'empreinte totale et locale. Le rapport rassure plus qu'il ne rend des comptes.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Wellhoff (ADEME)](2026-11-25-itforbusiness-ademe-wellhoff-ia-sobriete.md) (l'IA générative change l'échelle de l'empreinte du numérique, et ses bénéfices restent à prouver) et au discours dominant qui oppose les chiffres « rassurants » des fournisseurs aux estimations alarmistes des ONG.
- **Des ordres de grandeur publiés par un fournisseur de modèles** : requête médiane à 0,33 Wh et 0,002 ml d'eau sur site, moyenne à 2,9 Wh, près de neuf fois la médiane parce que les gros utilisateurs la tirent vers le haut. Les fiches précédentes n'avaient aucun chiffre de première main.
- **L'écart médiane/moyenne compte pour les usages en entreprise** : les usages intensifs (raisonnement long, agents) pèsent bien plus que la requête type mise en avant.
- **Des gains d'efficacité rapides** : -27 % d'énergie et -49 % d'eau de refroidissement par requête entre mars et juillet 2026, d'après le rapport.
- **Une lecture critique du périmètre** : échantillon de 0,1 % des requêtes de juillet, seulement trois fournisseurs cloud (Oracle exclu), ni l'API, ni la fabrication des GPU, ni la construction des sites, et aucun volume total publié. L'auteur estime qu'au-delà d'un milliard de requêtes par jour, la consommation dépasse 1 TWh par an, soit environ 200 000 foyers français.

## 3. Résumé
L'auteur part du contexte : l'opposition aux datacenters progresse aux États-Unis, en Europe et en France, et OpenAI publie à ce moment son rapport « Inference Water and Energy Use ». Il en présente la méthode (0,1 % des requêtes de juillet 2026, trois fournisseurs cloud sur quatre, Oracle étant exclu), puis les chiffres. Une requête médiane consomme 0,33 Wh et 0,002 ml d'eau sur site, mais la moyenne monte à 2,9 Wh. L'eau indirecte sur les sites américains atteint environ 11 ml par requête, dont près de la moitié vient de l'évaporation des barrages hydroélectriques ; l'auteur l'estime à environ 7 ml pour la France. De mars à juillet, l'énergie par requête a baissé de 27 % et l'eau de refroidissement de 49 %. L'entraînement amorti représente 2,43 Wh par requête, que les auteurs du rapport déconseillent d'additionner à l'inférence. Vient ensuite la critique. Une moyenne unitaire cache les volumes réels et ne répond pas aux inquiétudes locales. Le périmètre exclut l'API, la fabrication des GPU, la construction et Oracle. OpenAI ne publie ni le nombre total de requêtes ni la consommation agrégée. L'auteur fait donc lui-même le calcul : au-delà d'un milliard de requêtes par jour, on dépasse 1 TWh par an, soit environ 200 000 foyers français. Il conclut sur le manque de données site par site, d'autant que Bruxelles a maintenu la confidentialité des données environnementales des datacenters européens.

## 4. Citations et noms
**Citations** : rien de notable (l'article ne contient pas de citation directe réutilisable).

**Noms cités** :
- *OpenAI* : auteur du rapport analysé.
- *« Inference Water and Energy Use »* : rapport d'OpenAI sur la consommation d'énergie et d'eau par requête.
- *ChatGPT* : service mesuré.
- *Oracle* : fournisseur cloud exclu du périmètre du rapport.
- *Commission européenne* : a maintenu la confidentialité des données environnementales des datacenters européens.

## 5. Mots-clés
sobriété numérique, infrastructure IA, contrepoint, mesure de l'impact, régulation

## Lecture CPO
- **Implications** :
  - Pour les produits IA, prendre la moyenne et non la médiane : les usages intensifs (agents, raisonnement long) font l'essentiel de la consommation, et c'est là que doivent porter les choix de conception (taille de modèle, effort de raisonnement).
  - Les RSE et les achats vont demander des chiffres par usage : la consommation par requête ne suffit pas, il faut des volumes, ce qui suppose d'instrumenter ses propres usages plutôt que de reprendre les chiffres du fournisseur.
  - L'exclusion de l'API du périmètre touche directement les entreprises, qui consomment surtout par l'API : les chiffres publiés ne décrivent pas leur empreinte.
- **Fiabilité** : chiffres publiés par OpenAI, partie intéressée, sur une méthodologie et un périmètre qu'elle a choisis. L'auteur, journaliste, les met en perspective de façon critique ; ses propres extrapolations (France, 1 TWh) sont des estimations à présenter comme telles.
- **Maturité** : Tendance émergente. La transparence environnementale des fournisseurs de modèles commence sous la pression sociale et réglementaire, sans standard de mesure commun.
- **Réutilisation** : post LinkedIn sur « médiane contre moyenne : la requête type ne dit rien de votre usage » ; table ronde sur la sobriété de l'IA, en duo avec la fiche ADEME.
