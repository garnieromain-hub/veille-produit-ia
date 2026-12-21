# NVIDIA envisage de louer ses puces IA pour mieux en contrôler les usages

**Référence** : Alexandre Laurent, Next, 18 décembre 2026, article d'analyse (à partir de Bloomberg, The Information et Reuters), https://next.ink/274700/nvidia-envisage-de-louer-ses-puces-ia-pour-mieux-en-controler-les-usages/

**Axe** : Investissement tech

## 1. L'idée clé
NVIDIA étudie un passage de la vente à la location de ses puces IA, avec partage des revenus du calcul. Présenté comme une réponse à la contrebande vers la Chine, ce modèle lui donnerait surtout un contrôle durable sur les usagers finaux, les prix et le marché de l'occasion, au prix d'une croissance comptable fortement ralentie.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [The Next Platform sur les prévisions de dépenses IA](2026-12-01-nextplatform-previsions-depenses-ia-gartner.md), qui voit Nvidia comme moteur d'une dépense d'infrastructure portée par les prix, et la fiche [Amazon et Decart](2026-11-25-siecle-digital-amazon-decart-optimisation-puces.md), sur la concurrence des puces maison.
- **Un modèle de rente sur l'usage** : selon Bloomberg, NVIDIA prendrait les 5 premiers dollars de chaque heure de calcul d'un GPU Vera Rubin 200, le cloud garderait la tranche de 5 à 8 dollars et le surplus serait partagé. Le fournisseur de puces deviendrait associé au revenu du calcul.
- **Un effet comptable chiffré** : selon une simulation de The Information, si 20 % des ventes du dernier trimestre avaient été louées sur cinq ans, la croissance annuelle serait passée de 103 % à 65 %. Le chiffre d'affaires serait étalé et les puces resteraient au bilan.
- **Un transfert de risque vers les néoclouds** : CoreWeave, Nebius ou Nscale s'endetteraient moins, mais perdraient des garanties d'emprunt et resteraient exposés à la baisse du prix du calcul.
- **La puce comme outil de politique d'exportation** : rester propriétaire permettrait de suivre la destination finale des systèmes, ce qui ferait de NVIDIA un levier de la politique américaine.

## 3. Résumé
L'article part d'un projet à l'étude : NVIDIA passerait de la vente à la location avec partage de revenus, d'abord pour lutter contre la contrebande vers la Chine, mais peut-être aussi auprès des grands clouds. Bloomberg détaille le mécanisme (5 premiers dollars par heure de GPU Vera Rubin 200 pour NVIDIA, 5 à 8 dollars pour le cloud, partage au-delà), avec des engagements pluriannuels et la possibilité de relouer les serveurs inutilisés ; la cible serait surtout étrangère, sans exclure les clients américains. Jensen Huang a évoqué l'idée lors d'auditions au Congrès, liées à l'affaire Megaspeed et à des soupçons de fuite de puces vers la Chine, et a parlé le 10 décembre d'un « modèle économique axé sur la conformité de bout en bout ». L'auteur pointe ensuite le pari comptable : aujourd'hui, la vente est reconnue à l'expédition ; demain, le revenu serait étalé et les puces amorties au bilan. The Information simule une croissance ramenée de 103 % à 65 % pour 20 % des ventes louées ; Reuters rappelle que 40 % du chiffre d'affaires vient de l'international ; un loyer indexé sur l'usage rend incertain le traitement comptable. Pour les néoclouds, moins de dette mais moins de garanties et une exposition au prix du calcul. Enfin, en restant propriétaire, NVIDIA suivrait les usagers, fixerait les prix et tiendrait le marché de l'occasion, position qui ne tiendra que tant que son avance technologique empêche les clients de chercher ailleurs.

## 4. Citations et noms
**Citations** :
- Un « modèle économique axé sur la conformité de bout en bout », Jensen Huang, déclaration écrite au Congrès, citée par Next

**Noms cités** :
- *NVIDIA, Jensen Huang* : fabricant de puces et son dirigeant, auteurs du projet.
- *Vera Rubin 200* : génération de GPU prise pour exemple du mécanisme de partage.
- *Bloomberg, The Information, Reuters* : sources du mécanisme, de la simulation comptable et de la part internationale.
- *Megaspeed* : affaire de soupçons de fuite de puces vers la Chine, à l'origine des auditions.
- *CoreWeave, Nebius, Nscale* : néoclouds dont le modèle de financement serait modifié.

## 5. Mots-clés
infrastructure ia, coût du calcul, souveraineté numérique, modèle économique, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Pour les DSI qui achètent du calcul IA : un prix indexé sur l'usage et capté en partie par le fabricant pourrait rigidifier le coût du calcul ; à intégrer dans les scénarios FinOps et les contrats pluriannuels.
  - La dépendance à un fournisseur dominant se renforce : la diversification (puces maison des hyperscalers, autres fournisseurs) devient un argument d'arbitrage.
  - Pour les acteurs hors États-Unis, l'accès au calcul pourrait dépendre de critères de conformité fixés par le fabricant et la politique américaine.
- **Fiabilité** : média indépendant qui synthétise des sources reconnues (Bloomberg, The Information, Reuters) ; projet encore à l'étude, simulation comptable hypothétique.
- **Maturité** : Signal faible : un projet évoqué, sans décision ni calendrier.
- **Réutilisation** : post LinkedIn (« Et si NVIDIA ne vendait plus ses puces ? ») ; présentation client DSI sur le coût du calcul et la souveraineté ; table ronde sur l'investissement en infrastructure IA.
