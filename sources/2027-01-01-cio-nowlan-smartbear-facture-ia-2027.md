# The AI bill comes due in 2027, and changes everything (En 2027, la facture de l'IA arrive, et cela change tout)

**Référence** : Fitz Nowlan (vice-président IA et architecture chez SmartBear), CIO.com, 22 décembre 2026, tribune (opinion), https://www.cio.com/article/4264045/the-ai-bill-comes-due-in-2027-and-changes-everything.html

**Axe** : Investissement tech (Transformation des entreprises)

## 1. L'idée clé
En 2027, la phase d'expérimentation de l'IA se termine : DSI et directeurs financiers vont examiner les budgets IA avant la décision, et non après, et exiger un ROI mesuré. Comme pour le cloud, qui a mis près de vingt ans à se doter du FinOps, il faudra des métriques standard, des références de départ avant chaque déploiement et un responsable nommé par initiative.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Jetons moins chers, facture plus salée](2026-11-24-itsocial-jetons-moins-chers-facture-ia.md) (qui présentait déjà la Tokenomics Foundation), la fiche [Julien Kopp (Deloitte) sur la fin du tokenmaxxing](2026-12-05-lmi-kopp-deloitte-tokenmaxxing.md), la fiche [Uber et son budget IA](2026-11-20-uber-budget-ia-reglages-agents-code.md) et la fiche [5 questions pratiques que l'IA a posées en 2026](2026-12-21-silicon-bohic-questions-pratiques-ia-2026.md). Largement une redite du discours « après le tokenmaxxing, le ROI » ; seuls apports :
- **Un chiffre sur la confiance aveugle dans le code généré** : selon une enquête de SmartBear (près de 1 500 dirigeants et praticiens), 46 % ont livré du code écrit par l'IA qui a ensuite échoué en production, mais 69 % gardent une confiance forte ou totale dans ce code ; près des trois quarts des dirigeants contre 52 % des praticiens. À prendre avec précaution : l'enquête vient de l'employeur de l'auteur, qui vend des outils de test.
- **Une grille de court terme** : commencer par des workflows isolés et bien définis, définir le ROI selon le type d'IA (le machine learning sur cas d'usage défini est plus facile à mesurer que le travail intellectuel), mesurer le workflow avant d'ajouter l'IA, dire non aux petites initiatives peu rentables, nommer un responsable du résultat pour chaque initiative.
- **L'analogie chiffrée avec le cloud** : environ vingt ans pour stabiliser les métriques de dépense et de valeur ; selon IDC, 75 % du Forbes Global 2000 avaient une pratique FinOps en 2024.
- **La fin du ROI IA comme question à part** : Accenture ne publie plus séparément ses résultats liés à l'IA avancée ; pour l'auteur, une fois l'IA partout, son ROI se confondra avec celui des processus.

## 3. Résumé
Nowlan part du constat que l'expérimentation cède la place à l'exigence de ROI : Gartner prévoit que les dépenses d'IA feront plus que doubler d'ici 2030, et le « tokenmaxxing » a marqué 2026. Il compare avec le cloud, apparu vers 2006, qui a mis une vingtaine d'années à normaliser ses métriques, et cite la Tokenomics Foundation (Linux Foundation, 30 membres fondateurs dont Accenture, BNY, IBM, JPMorganChase, SAP et ServiceNow), qui veut faire de même pour les tokens. Goldman Sachs prévoit une consommation de tokens multipliée par 24 d'ici 2030, tandis que selon Gartner 84 % des directeurs financiers peinent à mesurer le ROI de l'IA. Il annonce que le chiffre d'affaires deviendra le retour attendu principal (Deloitte : 28 % des entreprises relient leur croissance actuelle à l'IA en octobre, contre 20 % en janvier), à côté de la qualité, de la vitesse et de la fidélisation. Il observe que les achats passent de spécialistes du test à des responsables de tout le cycle de développement, puis présente l'enquête SmartBear sur le code généré et parle de « confiance aveugle ». Il prévoit que les dirigeants examineront les dépenses avant de décider, et cite Uber, qui a plafonné les dépenses IA de ses employés après des factures élevées. Il donne cinq recommandations de court terme, évoque à long terme l'IA agentique pour livrer des produits de façon autonome, et conclut avec Accenture : mesurer sert à arrêter plus tôt les projets qui échouent et à accélérer ceux qui marchent.

## 4. Citations et noms
**Citations** :
- « 84 % des directeurs financiers peinent à mesurer le ROI de l'IA » (« 84% of CFOs struggle to measure AI ROI »), Gartner, cité par Fitz Nowlan
- L'IA est « intégrée d'une manière ou d'une autre à presque tout ce que nous faisons » (« embedded in some way across nearly everything we do »), Julie Sweet, CEO d'Accenture, citée par Fitz Nowlan

**Noms cités** :
- *SmartBear* : éditeur d'outils de test, employeur de l'auteur et commanditaire de l'enquête sur le code généré.
- *Tokenomics Foundation (Linux Foundation)* : groupe qui veut normaliser la mesure des dépenses de tokens.
- *Gartner* : doublement des dépenses IA d'ici 2030, 84 % des directeurs financiers en difficulté sur le ROI.
- *Goldman Sachs* : consommation de tokens multipliée par 24 d'ici 2030.
- *Deloitte* : 28 % des entreprises relient leur croissance actuelle à l'IA.
- *IDC* : 75 % du Forbes Global 2000 avec une pratique FinOps en 2024.
- *Uber* : plafonnement des dépenses IA des employés après des factures élevées.
- *Accenture, Julie Sweet* : fin du suivi séparé des résultats liés à l'IA.

## 5. Mots-clés
mesure du ROI, FinOps, coûts des tokens, budgets IT, gouvernance IA, qualité

## Lecture CPO
- **Implications** :
  - Pour un business case IA 2027, mesurer le workflow avant d'introduire l'IA et nommer un responsable métier du résultat : sans référence de départ, le ROI reste invérifiable.
  - Pour un comité d'arbitrage de portefeuille, refuser les petites initiatives IA dispersées et concentrer le budget sur des workflows isolés et différenciants.
  - Pour une équipe produit qui utilise des agents de code, traiter l'écart entre confiance et incidents en production (46 % contre 69 %, chiffre à vérifier) comme un risque à mesurer : incidents liés au code généré, taux de retour.
- **Fiabilité** : conflit d'intérêts net : l'auteur est dirigeant de SmartBear, qui vend des outils de test ; l'enquête citée est celle de son employeur (méthodologie non détaillée), et l'idée que les achats passent aux responsables de tout le cycle de développement sert son offre. Les autres chiffres sont attribués (Gartner, Goldman Sachs, Deloitte, IDC) mais sans lien vérifié ; l'exemple d'Uber simplifie la fiche VentureBeat, qui décrivait des réglages par défaut plutôt qu'un simple plafond.
- **Maturité** : Tendance émergente : la pression sur le ROI de l'IA est largement partagée, mais les standards de mesure (Tokenomics Foundation, FinOps pour l'IA) sont encore en construction.
- **Réutilisation** : présentation client DSI et direction financière sur les business cases IA 2027 (grille en cinq points, analogie avec le FinOps) ; post LinkedIn « confiance aveugle dans le code généré », en citant la source et son intérêt.
