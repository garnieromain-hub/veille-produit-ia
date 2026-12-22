# Copilot : le ROI des licences Microsoft à l'épreuve des usages réels

**Référence** : Reynald Fléchaux, IT for Business, 21 décembre 2026, article d'analyse (à partir des rapports d'évaluation du HMRC et du Home Office publiés sur gov.uk), https://www.itforbusiness.fr/roi-licences-copilot-microsoft-111345

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
Les évaluations du gouvernement britannique confirment que Microsoft 365 Copilot fait gagner du temps, mais ce temps ne se traduit pas encore en productivité mesurable ; et rapporté à Copilot Chat, gratuit, le surcoût de la licence payante se justifie mal. Les DSI doivent gérer finement l'attribution des licences et mesurer la performance des processus métier plutôt que l'usage.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Comment Microsoft calcule la « valeur métier » de Copilot Cowork](2026-11-24-silicon-copilot-cowork-valeur-metier.md) (barème de minutes gagnées construit par l'éditeur, à partir notamment de l'expérimentation britannique de 2025), la fiche [Beyond adoption](2026-12-02-microsoft-nagle-beyond-adoption.md) (mesurer le rendement net au niveau du workflow) et le discours dominant qui juge Copilot sur les minutes déclarées.
- **Le gain marginal de la licence payante, et pas le gain brut** : au Home Office, 1 h 42 par semaine déclarée avec Copilot payant contre 1 h 09 avec Copilot Chat ; la valeur à payer n'est que l'écart, soit 33 minutes par semaine. Les fiches précédentes comparaient Copilot à l'absence d'outil.
- **Le coût d'une heure gagnée** : en retenant cet écart (24,75 heures par an sur 45 semaines) et le tarif public de 277,20 £ HT par an, l'heure supplémentaire coûte 11,20 £, contre 3,62 £ si l'on compte tout le gain. Avec un coût horaire chargé de 30 £, il faut valoriser plus de 37 % de ce temps pour amortir la licence, hors formation et exploitation. Calcul de l'auteur, sur hypothèses explicites.
- **L'usage ne prédit pas le gain** : le service du Home Office au taux d'activité le plus élevé (92 %) déclare le gain le plus faible (29 minutes par semaine). Un argument direct contre le pilotage par les tableaux d'usage.
- **La réallocation des licences en pratique** : le Home Office a retiré 895 licences, notamment pour sous-utilisation, et l'usage reste surtout individuel (31 %), occasionnel (26 %) ou expérimental sans changement de processus (20 %).
- **Les biais nommés** : auto-évaluation, durabilité non mesurée au-delà de trois mois, licences payantes distribuées de façon non aléatoire, utilisateurs payants mieux accompagnés et plus répondants.

## 3. Résumé
L'article part du coût théorique d'une généralisation de Copilot au fisc britannique : près de 20 M£ par an au tarif catalogue pour 70 000 agents, face à un bénéfice net estimé par le HMRC jusqu'à 75 M£ par an. La phase 4 de l'expérimentation du HMRC (4 500 agents tirés au sort, février à avril 2026) fait état de 85 minutes gagnées par semaine, contre 60 à la phase précédente, mais le HMRC lui-même souligne le caractère indicatif de ces résultats, en partie auto-déclarés et non suivis au-delà de trois mois.

Le Home Office, qui expérimente depuis mai 2025 avec 9 800 licences payantes, permet la comparaison avec Copilot Chat : 1 h 42 contre 1 h 09 par semaine. L'auteur relève que la comparaison est biaisée, faute de distribution aléatoire des licences. Des exercices pratiques (19 exercices, 44 agents, groupe témoin) montrent toutefois 28 % de temps gagné et une qualité des livrables jugée en hausse de 59 % par des évaluateurs indépendants.

Vient la question du passage du temps gagné à la productivité : l'usage reste largement individuel ou expérimental, sans transformation des processus, et quelques minutes économisées sur un courriel ne font pas des économies budgétaires réellement constatées. L'auteur recommande aux DSI de réallouer les licences (comme le Home Office, qui en a retiré 895) et de suivre des indicateurs de performance des processus métier plutôt que des taux d'activité, en notant que le service le plus actif est celui qui gagne le moins. Il termine par son calcul du coût d'une heure gagnée : 11,20 £ en ne comptant que l'apport de la licence payante, « soit trois fois plus » que les 3,62 £ obtenus en comptant tout le gain.

## 4. Citations et noms
**Citations** :
- « Quelques minutes économisées sur la rédaction d'un courriel » ne font pas « des économies budgétaires réellement constatées » (Reynald Fléchaux)
- Le HMRC insiste sur « le caractère indicatif de ces résultats » (rapport du HMRC, cité par l'article)

**Noms cités** :
- *Microsoft 365 Copilot, Copilot Chat* : licence payante évaluée et version sans surcoût qui sert de point de comparaison.
- *HMRC* : fisc britannique, expérimentation sur 4 500 agents tirés au sort (phase 4).
- *Home Office* : ministère britannique de l'Intérieur, 9 800 licences payantes, comparaison avec Copilot Chat et retrait de 895 licences.
- *gov.uk* : publication des rapports d'évaluation.

## 5. Mots-clés
mesure du ROI, business case, licences, productivité, gestion des licences, mesure de la valeur

## Lecture CPO
- **Implications** :
  - Dans tout business case d'assistant IA, comparer la licence payante à l'option gratuite déjà disponible, pas à l'absence d'outil.
  - Revoir trimestriellement l'attribution des licences IA et retirer celles qui ne produisent pas de gain constaté.
  - Remplacer les tableaux d'usage par des indicateurs de processus (délai, qualité, volume traité) : l'activité ne prédit pas le gain.
  - Distribuer les licences de façon aléatoire ou avec groupe témoin lors des pilotes, pour pouvoir conclure.
- **Fiabilité** : journaliste indépendant de l'éditeur, données publiques d'administrations britanniques ; gains largement auto-déclarés et comparaison biaisée, ce que l'article dit lui-même ; le calcul du coût par heure repose sur des hypothèses explicites (45 semaines, 30 £ de l'heure).
- **Maturité** : Pratique établie : les pilotes Copilot à grande échelle et leur évaluation sont désormais courants ; la question se déplace de l'adoption vers la rentabilité de chaque licence.
- **Réutilisation** : présentation client sur le business case des assistants IA (coût de l'heure marginale, comparaison avec l'option gratuite) ; post LinkedIn « le service le plus actif est celui qui gagne le moins ».
