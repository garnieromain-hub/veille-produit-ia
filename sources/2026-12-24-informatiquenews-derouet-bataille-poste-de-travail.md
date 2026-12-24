# Windows, macOS, Android : la nouvelle bataille du poste de travail

**Référence** : Thierry Derouet, InformatiqueNews, 23 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 7 sur 63), https://www.informatiquenews.fr/windows-macos-bataille-poste-de-travail-307794

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
En 2026, trois visions du poste de travail s'affrontent : Apple descend en gamme, Google monte en gamme avec Android et Gemini, et Microsoft s'allie à Nvidia pour faire du PC une machine qui exécute des agents IA. Au même moment, la pénurie de mémoire fait chuter les volumes et monter les prix. Pour les DSI, la question n'est plus de choisir un système, mais de savoir quels usages justifient du calcul local et quels équipements peuvent encore servir.

## 2. Ce qui est nouveau
**Par rapport à** : les autres « signaux de 2026 » du même auteur, la fiche [Broadcom et la virtualisation](2026-12-23-informatiquenews-broadcom-reveil-virtualisation.md) et la fiche [l'IA fait grimper les dépenses sans garantir les marges](2026-12-22-informatiquenews-derouet-ia-depenses-marges.md), qui traitent du coût de l'infrastructure et des logiciels, pas du poste de travail. Discours dominant : le « PC IA » est d'abord un argument marketing des constructeurs.
- **Le poste de travail redevient un arbitrage d'architecture** : plateforme Nvidia RTX Spark (processeur Arm, GPU Blackwell, mémoire unifiée), Windows conçu pour les agents, qui répartit les traitements entre la machine et le cloud, puce Apple M6 dédiée à l'inférence locale. Le choix d'un parc engage désormais la répartition du calcul IA entre le local et le cloud.
- **Un renouvellement plus cher avec moins de machines** : IDC (2 décembre) prévoit des livraisons mondiales de PC en baisse de 13,9 % en 2026 et de 11,2 % en 2027, et un prix moyen en hausse de 15,7 % en 2027. Les fiches précédentes sur la hausse des coûts IT portaient sur le cloud et les licences ; celle-ci étend le constat au matériel.
- **Apple et Google échangent leurs positions** : MacBook Neo à 599 dollars sur une puce d'iPhone, Googlebook à partir de 899 dollars chez cinq constructeurs. Le duo Windows et macOS n'est plus la seule option pour équiper des postes professionnels.
- Limite : l'article est court (environ deux minutes de lecture) et récapitule des annonces de l'année plus qu'il ne les analyse.

## 3. Résumé
L'auteur part du CES de janvier, où Loïc Duval avait repéré deux signaux : la pénurie de mémoire et le projet Aluminium OS de Google. Onze mois plus tard, la pénurie pèse sur les budgets et le projet est devenu un produit. Il décrit d'abord l'échange de rôles entre Apple et Google : le MacBook Neo, annoncé le 4 mars à 599 dollars, reprend la puce A18 Pro de l'iPhone avec des concessions sur la mémoire et le stockage ; les Googlebook, annoncés en mai et en précommande depuis le 21 septembre à partir de 899 dollars (Acer, Asus, Dell, HP, Lenovo), misent sur la continuité entre Android, les applications et Gemini. Vient ensuite Windows : la plateforme RTX Spark de Nvidia, proche de l'architecture Apple Silicon, arrive dans les machines le 16 octobre, et Microsoft présente en octobre un Windows pensé pour les agents IA, qui partage les traitements entre la machine et le cloud ; Apple répond le 27 octobre avec la puce M6. Le retour à la réalité arrive en novembre : Microsoft optimise Windows 11 pour les PC à 8 Go de RAM, puis IDC annonce le recul des livraisons et la hausse des prix. Conclusion : jamais le choix n'a été aussi large, alors que renouveler son parc coûte plus cher.

## 4. Citations et noms
**Citations** :
- « le paradoxe de 2026 : jamais le poste de travail n'a offert autant de choix », Thierry Derouet

**Noms cités** :
- *Loïc Duval* : journaliste d'InformatiqueNews, auteur des deux signaux relevés au CES de janvier.
- *Apple (MacBook Neo, A18 Pro, M6)* : descend en gamme avec un portable à 599 dollars et lance une puce dédiée à l'inférence locale.
- *Google (Googlebook, Aluminium OS, Gemini)* : monte en gamme avec des portables Android à partir de 899 dollars.
- *Acer, Asus, Dell, HP, Lenovo* : constructeurs partenaires des Googlebook.
- *Microsoft (Windows 11, Windows conçu pour les agents)* : répartit les traitements IA entre la machine et le cloud, et optimise Windows 11 pour les machines à 8 Go.
- *Nvidia (RTX Spark)* : plateforme Arm et GPU Blackwell à mémoire unifiée pour les PC Windows.
- *IDC* : prévisions de livraisons de PC et de prix moyens pour 2026 et 2027.

## 5. Mots-clés
budgets IT, poste de travail, infrastructure IA, coût total de possession, achats IT

## Lecture CPO
- **Implications** :
  - Pour une DSI, le prochain renouvellement de parc devient un choix d'architecture IA : quels usages justifient de l'inférence locale (confidentialité, latence, coût des tokens) et lesquels restent dans le cloud.
  - Prévoir dans le budget une hausse du coût unitaire (+15,7 % de prix moyen en 2027 selon IDC) et une durée de vie des postes allongée, avec les contraintes de compatibilité que cela implique.
  - Pour une équipe produit qui conçoit des outils internes ou des agents, la diversité des postes (Windows Arm, macOS, Android) rend la compatibilité et le partage local ou cloud des traitements plus difficiles à garantir.
- **Fiabilité** : journaliste spécialisé, sans intérêt commercial apparent. Les prix viennent des annonces des constructeurs, les prévisions de marché d'IDC (source nommée et datée). Pas d'analyse de coût total ni de retour d'entreprise.
- **Maturité** : Tendance émergente : les machines et les systèmes conçus pour les agents sont sur le marché depuis l'automne, mais aucun usage d'entreprise n'est encore décrit.
- **Réutilisation** : présentation client DSI sur les arbitrages budgétaires 2027 (renouvellement du parc et inférence locale) ; post LinkedIn sur le paradoxe « plus de choix, parc plus cher ».
