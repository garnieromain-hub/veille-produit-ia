# IA : pourquoi coder deux fois plus vite ne fait pas livrer plus vite

**Référence** : Fabien Ducher (Slash Intérim), Journal du Net, 15 décembre 2026, chronique (retour d'expérience), https://www.journaldunet.com/intelligence-artificielle/1560385-ia-pourquoi-coder-deux-fois-plus-vite-ne-fait-pas-livrer-plus-vite/

**Axe** : IA appliquée au produit (Product management)

**Avertissement** : l'auteur est partie prenante. Il raconte la transformation de sa propre entreprise et en présente les résultats, sans données vérifiables ni méthode de mesure publiée.

## 1. L'idée clé
L'IA agentique a divisé par deux le temps d'écriture du code chez Slash Intérim, mais pas le délai de livraison : le gain se perd en amont (conception) et en aval (vérification, décision), des étapes dimensionnées pour un rythme humain. L'IA agentique est donc un chantier d'organisation, une « usine logicielle » à construire, pas une licence à acheter.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Dompé, le goulot en amont et en aval du SDLC](2026-12-05-octo-dompe-goulot-amont-aval-sdlc.md), qui pose la même thèse sous forme d'analyse, et la fiche [VentureBeat et LeadDev, la revue de code par les agents](2026-11-25-venturebeat-leaddev-revue-code-agents.md) (la revue comme nouveau goulot). Le discours dominant : le goulot s'est déplacé du code vers la revue et l'intention.
- **Un retour d'expérience daté et chiffré** : écriture deux fois plus rapide entre juillet 2025 et novembre 2026, sans livraison plus rapide. Dompé raisonnait en principe ; Ducher donne un cas, même s'il est invérifiable.
- **Deux chiffres sectoriels sur l'attente de la revue** : selon LinearB, le code issu de l'IA attend 4,6 fois plus longtemps avant d'être relu ; selon Faros AI, le temps de relecture est multiplié par cinq et les incidents augmentent.
- **Des pratiques nommées** : traitement des demandes par lots, première relecture par l'IA, arrêt de la chaîne à chaque dysfonctionnement (proche de l'andon, sans le nommer), décisions laissées aux humains.
- **Des résultats annoncés** : défauts en production de 5 % à 3 % des livraisons, quatre derniers incréments livrés en 10 à 38 jours contre une médiane de 50 jours en 2026, objectif de moins de 30 jours en 2027.

## 3. Résumé
L'auteur part d'un décalage : chez Slash Intérim, les développeurs écrivent deux fois plus vite grâce à l'IA agentique depuis juillet 2025, mais les projets ne sortent pas plus vite. Dans « Un gain de productivité encore invisible », il rapproche ce cas de deux études du secteur : LinearB (« Engineering Benchmarks Report ») mesure que le code issu de l'IA attend 4,6 fois plus longtemps avant relecture, Faros AI (« AI acceleration whiplash ») un temps de relecture multiplié par cinq et davantage d'incidents en production. Il en conclut que la vitesse gagnée se perd en conception, en vérification puis en décision. Dans « Reconstruire la voiture autour du moteur » (métaphore d'un moteur de Formule 1 monté dans une voiture qui n'est pas conçue pour lui), il décrit les changements de 2026 : demandes traitées par lots, première relecture par l'IA pour que l'humain se concentre sur les points critiques, arrêt de la chaîne dès qu'un dysfonctionnement apparaît, contrôle renforcé. La part de livraisons avec un défaut en production passe de 5 % à 3 %. Dans « 2027, l'année des usines logicielles », il définit l'usine logicielle comme une chaîne où des agents produisent, testent et contrôlent le code sous la supervision d'humains qui gardent la décision. Les quatre derniers incréments ont été livrés en 10 à 38 jours (médiane de 50 jours en 2026), l'objectif 2027 est de moins de 30 jours. Il conclut en invitant les dirigeants à traiter l'IA agentique comme un projet de transformation organisationnelle.

## 4. Citations et noms
**Citations** :
- « Ce décalage montre que l'IA agentique relève d'abord d'un chantier d'organisation. » (Fabien Ducher)
- « Le code issu de l'IA attend 4,6 fois plus longtemps avant d'être relu. » (Fabien Ducher, d'après LinearB)
- Avec l'usine logicielle, « une équipe y découvre comment construire puis faire tourner une usine ». (Fabien Ducher)

**Noms cités** :
- *Fabien Ducher* : auteur, chroniqueur au JDN, dirigeant chez Slash Intérim.
- *Slash Intérim* : entreprise de l'auteur, cas unique de l'article.
- *LinearB* : éditeur d'outils de mesure de l'ingénierie, source du chiffre de 4,6 (« Engineering Benchmarks Report »).
- *Faros AI* : éditeur d'outils de mesure de l'ingénierie, source de l'étude « AI acceleration whiplash » (relecture x5, incidents en hausse).
- *Usine logicielle* : concept central, chaîne d'agents qui produisent, testent et contrôlent sous supervision humaine.

## 5. Mots-clés
goulot d'étranglement, vérification, productivité IA, agents IA, retour d'expérience, qualité

## Lecture CPO
- **Implications** :
  - Mesurer le délai de livraison de bout en bout (de la demande à la production), pas la vitesse de codage : c'est là que l'IA ne paie pas encore.
  - Redimensionner la conception et la décision produit : si le code arrive deux fois plus vite, le PM et les arbitrages deviennent le goulot amont.
  - Tester les pratiques citées (lots, première relecture IA, arrêt de la chaîne) et suivre le taux de défauts en production en parallèle du délai.
- **Fiabilité** : faible à moyenne. Dirigeant qui valorise la transformation de sa propre entreprise ; chiffres internes sans méthode ni périmètre (nombre de développeurs, définition d'un incrément) ; les deux études citées viennent d'éditeurs d'outils de mesure, qui ont intérêt à montrer le problème. La thèse reste cohérente avec les fiches précédentes.
- **Maturité** : Tendance émergente : le déplacement du goulot vers la revue et la décision est largement admis ; les pratiques de « l'usine logicielle » en sont aux premiers retours d'expérience.
- **Réutilisation** : post LinkedIn « Coder deux fois plus vite, livrer au même rythme » ; présentation client DSI sur la mesure du délai de bout en bout ; illustration dans un article OCTO sur le goulot amont et aval, en citant ce cas avec prudence.
