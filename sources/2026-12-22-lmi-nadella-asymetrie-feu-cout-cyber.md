# Le PDG de Microsoft alerte sur le coût croissant de la cybersécurité face à l'IA

**Référence** : Hanna Elgodjam, Le Monde Informatique, 21 décembre 2026, article (compte rendu de l'essai de Satya Nadella « The asymmetry of fire and new physics of cyber », publié le 20 décembre 2026 sur son blog https://snscratchpad.com/posts/the-asymmetry-of-fire/, lu également), https://www.lemondeinformatique.fr/cybersecurite-conformite/le-pdg-de-microsoft-alerte-sur-le-cout-croissant-de-la-cybersecurite-face-a-l-ia

**Axe** : Investissement tech (Transformation des entreprises)

## 1. L'idée clé
Avec l'IA, l'attaque devient moins chère et plus rapide que la défense : un simple message à un agent suffit à lancer un attaquant persistant aux capacités autrefois étatiques, et le délai pour corriger une faille critique passe de jours à minutes. Sans rééquilibrage, chaque nouveau modèle obligera les entreprises à dépenser plus pour simplement garder leur niveau de sécurité, une « taxe » permanente sur l'économie numérique que Nadella veut réduire.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [IA et cybersécurité : les entreprises contraintes de revoir leurs priorités](2026-11-25-lmi-techshow-priorites-budgets-it-cyber.md) (même journaliste : l'IA financée à budget constant risque d'être payée par la cyber), la fiche [Accenture, 95 % adoptent, 10 % protégées](2026-12-17-lmi-accenture-cybersecurite-ia-protection.md) (écart adoption et sécurisation, pertes projetées) et le discours dominant « l'IA aide autant les défenseurs que les attaquants ».
- **La cyber présentée comme une taxe qui monte à chaque génération de modèle** : jusqu'ici, la hausse du budget cyber venait de la surface d'attaque (agents, API) ; ici, c'est la capacité offensive des modèles eux-mêmes qui renchérit la défense, et c'est le PDG d'un fournisseur de modèles qui le dit.
- **Une proposition tarifaire inhabituelle** : des systèmes de défense combinant plusieurs familles de modèles, facturés au coût du calcul et non avec les marges appliquées aux tokens, pour tous les défenseurs. Un éditeur qui propose de renoncer à sa marge sur un usage précis, c'est un signal sur la tarification de l'IA.
- **Un accès anticipé et encadré aux modèles de pointe pour les défenseurs** : différer l'accès général des capacités offensives, ce qui fait de la date de sortie d'un modèle une question de sécurité.
- **Un appel aux laboratoires à réorienter leur recherche** vers la défense (vérification dès la conception, briques vérifiables et auto-réparables) plutôt que vers la recherche d'exploits.

## 3. Résumé
L'article du Monde Informatique part de la prise de position publiée par Satya Nadella le 20 décembre. L'IA facilite la découverte de vulnérabilités et rend accessibles des capacités autrefois réservées aux États. L'asymétrie est classique (l'attaquant n'a besoin que d'une faille, le défenseur doit toutes les corriger), mais elle s'aggrave dans le temps : une entreprise qui avait plusieurs jours pour tester et déployer un correctif critique n'a parfois plus que quelques minutes. Conséquence économique : les entreprises pourraient devoir augmenter leur budget cyber juste pour maintenir leur niveau de protection. L'article liste ensuite les pistes de Nadella : accès anticipé et abordable aux modèles avancés pour les défenseurs, combinaison de modèles de plusieurs fournisseurs, facturation au calcul consommé plutôt qu'au volume de tokens, réorientation d'une partie de la recherche des laboratoires vers la défense. Il rappelle que plusieurs organismes publics américains ont été visés par des attaques exploitant une faille d'un logiciel Microsoft.
L'essai original, plus développé, part d'une pique de Jamie Dimon (acheter sa cyberdéfense aux laboratoires d'IA, c'est « acheter un extincteur aux pyromanes »), que Nadella dit comprendre. Il file l'analogie du feu empruntée à Michael Nielsen : une allumette ne coûte rien, la protection contre l'incendie coûte des centaines de milliards par an, et les sociétés ont mis des siècles à bâtir codes, pompiers et assurances, un temps dont on ne dispose pas avec l'IA. Il propose trois actions : donner une longueur d'avance aux défenseurs, réduire la « taxe », adopter un nouveau modèle opérationnel des infrastructures (cloisonner les réseaux, trouver et corriger les failles plus tôt, agilité cryptographique, IA pour raccourcir les délais de réaction sans créer de nouveau risque d'initié). Il demande aussi aux gouvernements de sanctionner les cybercriminels et aux fournisseurs d'infrastructure de perturber les attaques qui partent de chez eux. Aucun chiffre de coût dans l'un ou l'autre texte.

## 4. Citations et noms
**Citations** :
- « À mesure que l'IA progresse, cassons-nous plus de choses que nous n'en construisons ? » (« As AI advances, are we breaking more things than we're building? »), Satya Nadella
- « une forme de prélèvement permanent sur l'économie numérique », Le Monde Informatique, résumant Nadella sur le coût de la cyber
- « L'humanité a appris à maîtriser le feu en apprenant à mieux le contenir. » (« Humanity learned to harness fire by getting better at containing it. »), Satya Nadella

**Noms cités** :
- *Satya Nadella* : PDG de Microsoft, auteur de l'essai et des propositions.
- *Jamie Dimon* : PDG de JPMorgan, auteur de la formule de l'extincteur acheté aux pyromanes, point de départ de l'essai.
- *Michael Nielsen* : chercheur et essayiste, source de l'analogie du feu (coût de l'allumette contre coût de la protection).
- *Microsoft* : fournisseur de modèles et de logiciels, dont une faille a servi contre des organismes publics américains.
- *Asymétrie attaque-défense* : concept central, aggravé par la vitesse des agents offensifs.

## 5. Mots-clés
sécurité, budgets IT, tarification IA, modèles frontière, coûts des tokens

## Lecture CPO
- **Implications** :
  - Dans les business cases IA, prévoir une ligne cyber qui augmente avec chaque génération de modèle, et pas seulement avec le périmètre déployé.
  - Le délai de correctif devient une exigence produit : un produit qui ne sait pas livrer un correctif en heures, voire en minutes, porte un risque nouveau ; c'est un argument pour investir dans la chaîne de livraison et l'observabilité.
  - Pour les arbitrages de portefeuille, la cyber ne peut plus servir de variable d'ajustement pour financer l'IA à budget constant.
  - Surveiller la piste d'une tarification au calcul pour la défense : si elle se concrétise, elle peut changer le coût des usages de sécurité.
- **Fiabilité** : prise de position d'un PDG dont l'entreprise vend à la fois des modèles, du cloud et de la sécurité, et dont un logiciel vient d'être exploité contre des organismes publics : l'appel à rééquilibrer en faveur des défenseurs sert aussi son offre. Aucun chiffre, aucune donnée sur l'ampleur réelle de la hausse des coûts. L'article de LMI est un relais court et fidèle, sans contrepoint.
- **Maturité** : Tendance émergente : la hausse du coût de la défense sous l'effet de l'IA offensive est reconnue au plus haut niveau, mais les propositions (tarification au calcul, accès anticipé) restent des intentions.
- **Réutilisation** : post LinkedIn (« la cyber, taxe qui monte à chaque nouveau modèle, dixit le PDG de Microsoft ») ; présentation client DSI ou comex sur les budgets IT 2027 ; table ronde sur le coût caché de l'IA.
