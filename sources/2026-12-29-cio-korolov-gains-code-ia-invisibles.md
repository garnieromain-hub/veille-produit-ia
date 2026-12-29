# If AI speeds up coding, why don't companies see real benefits? (Si l'IA accélère le code, pourquoi les entreprises n'en voient-elles pas les bénéfices ?)

**Référence** : Maria Korolov, CIO.com, 28 décembre 2026, article de fond (enquête avec témoignages), https://www.cio.com/article/4261682/if-ai-speeds-up-coding-why-dont-companies-see-real-benefits.html

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
L'IA accélère bien l'écriture du code, mais le gain se perd en route : il bute sur les décisions métier, le déploiement et l'adoption, et les entreprises mesurent les jetons consommés plutôt que les résultats. Pour voir un bénéfice, il faut partir du résultat métier, mesurer ce qui compte et rendre les gains visibles.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Fred Plais (Upsun), software factory](2026-12-28-itforbusiness-plais-upsun-software-factory.md), la fiche [OCTO, goulot amont et aval du cycle de développement](2026-12-05-octo-dompe-goulot-amont-aval-sdlc.md), la fiche [Derouet, les développeurs délèguent le code](2026-12-24-informatiquenews-derouet-developpeurs-deleguer-code.md), la fiche [CloudBees, coûts de livraison](2026-11-27-lemagit-cloudbees-livraison-couts-ia.md) et la fiche [NBER, données d'entreprises sur l'IA](2026-11-13-nber-firm-data-on-ai.md). Le discours dominant est déjà « le goulot se déplace après le code ».
Redite de la thèse du goulot ; apports chiffrés :
- **Une mesure à grande échelle de l'écart** : selon une étude NBER (w35275, plus de 500 000 développeurs GitHub), l'activité de code augmente de 30 % (autocomplétion) à 180 % (agents interactifs) et 240 % (agents autonomes), mais les mises en production d'environ 30 % seulement.
- **Un cas chiffré de déperdition** : chez un client retail de Publicis Sapient, +76 % de productivité des développeurs se réduisent à environ 8 % d'économies nettes, à cause de la « dette de décision » (validations métier qui n'arrivent pas) et de comportements imprévus des agents.
- **Le gain capté par le développeur, pas par l'entreprise** : chez STACK Construction, un développeur qui finit en avance sans le dire améliore son équilibre de vie, pas la production ; il faut des incitations qui rendent le gain visible.
- **Le coût d'IA comme ligne explicite du business case** : Framestore intègre les coûts de traitement IA dans le calcul de ROI des projets de transformation.

## 3. Résumé
L'article explique d'abord pourquoi l'IA excelle en code : on peut vérifier automatiquement le résultat en exécutant des tests, comme en mathématiques. L'adoption est massive : selon JetBrains (près de 30 000 développeurs, novembre 2026), 96 % utilisent au moins un outil d'IA, plus de la moitié confient plus de 60 % de leurs tâches à des agents, 76 % codent plus vite, mais 58 % passent plus de temps à relire ; plus d'un tiers des entreprises ne mesurent pas l'impact, et celles qui le font suivent surtout la consommation de jetons, donc un coût. L'étude NBER montre le décalage entre activité de code et mises en production, attribué à des « goulots humains dans la chaîne de production ». Premier cas : Publicis Sapient, où Shubhradeep Guha décrit des gains de 76 % ramenés à 8 % ; s'il recommençait, il partirait du résultat métier, construirait moins d'agents, concevrait les flux plus tôt et ajouterait des points de contrôle humains. Deuxième cas : Framestore, dont le CTO Lincoln Wallen compte explicitement les coûts d'IA dans le ROI. Colm Sparks-Austin (EY) estime qu'environ 5 % des entreprises mesurent un impact pertinent pour le métier. Enfin Ben Coffman (STACK Construction) revendique +500 % de fonctionnalités livrées en un an, mais prévient que les gains restent invisibles si les incitations ne récompensent pas des résultats visibles.

## 4. Citations et noms
**Citations** :
- « Les forts gains de productivité de l'IA sont atténués par les goulots humains de la chaîne de production. » (auteurs de l'étude NBER ; « The strong productivity gains from AI are attenuated by human bottlenecks in the production chain. »)
- « Tout le monde y a accès, tout le monde l'adopte, mais nous n'avons vu aucun retour. » (Colm Sparks-Austin, EY ; « We've enabled everybody, everyone's adopting it, but we haven't seen any returns. »)
- « L'entreprise ne verra aucun gain. Le développeur a simplement un meilleur équilibre entre vie pro et vie perso. » (Ben Coffman, STACK Construction ; « The company won't see any gains. The developer just has a healthier work-life balance. »)

**Noms cités** :
- *Maria Korolov* : autrice, journaliste à CIO.com.
- *Shubhradeep Guha* : directeur mondial de la delivery chez Publicis Sapient, cas des 76 % ramenés à 8 %.
- *Lincoln Wallen* : CTO de Framestore, coûts d'IA intégrés au ROI.
- *Colm Sparks-Austin* : responsable conseil technologique EY Amériques, estimation des 5 %.
- *Ben Coffman* : SVP produit et ingénierie de STACK Construction Technologies, incitations et visibilité des gains.
- *JetBrains* : enquête développeurs 2026.
- *NBER (document de travail w35275)* : étude sur l'activité de code et les mises en production.
- *Dette de décision* : concept de Guha, retard des décisions métier qui annule les gains.

## 5. Mots-clés
goulot d'étranglement, productivité IA, mesure de la valeur, mesure du ROI, agents IA, business case

## Lecture CPO
- **Implications** :
  - Pour un CPO : la « dette de décision » pointe directement l'organisation produit ; si les arbitrages métier restent lents, accélérer le code ne sert à rien.
  - Mesurer les mises en production et les résultats métier, pas les jetons ni les lignes de code ; prévoir la consommation d'IA comme ligne explicite des business cases.
  - Revoir les incitations des équipes pour que le temps gagné soit rendu visible et réalloué.
- **Fiabilité** : journaliste ; données sourcées (JetBrains, NBER) ; témoignages de cabinets de conseil (Publicis Sapient, EY) qui vendent l'accompagnement ; l'estimation des 5 % est une opinion, le +500 % de STACK n'est pas vérifiable.
- **Maturité** : Tendance émergente : le constat du goulot est largement partagé, les pratiques de mesure par résultat restent rares.
- **Réutilisation** : chiffre NBER (+240 % d'activité, +30 % de mises en production) et cas 76 % ramené à 8 % pour une présentation client ou un article OCTO sur la mesure de la valeur ; post LinkedIn sur la « dette de décision ».
