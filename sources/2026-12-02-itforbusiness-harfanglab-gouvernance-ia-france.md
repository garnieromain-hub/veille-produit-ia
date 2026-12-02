# IA : les entreprises françaises incapables d'encadrer les usages ?

**Référence** : Guillaume Perissat, IT for Business, 1er décembre 2026, article (présentation du « State of Cybersecurity Report 2026 » de HarfangLab, réalisé par Sapio Research), https://www.itforbusiness.fr/gouvernance-ia-entreprises-francaises-110483

**Axe** : Transformation des entreprises

## 1. L'idée clé
L'adoption de l'IA avance plus vite que son encadrement, et la France est en retard : elle affiche plus d'ambition que la moyenne européenne (47 % placent l'IA parmi leurs priorités stratégiques, contre 41 %), mais seuls 34 % des dirigeants français ont fixé des règles sur les données confiées à l'IA. L'arrivée des agents, qui accèdent aux ressources internes et agissent, rend ce retard plus coûteux.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Dans la zone euro, une adoption plus rapide de l'IA qu'aux États-Unis](2026-12-01-next-bce-adoption-ia-zone-euro.md) (l'adoption mesurée par la BCE), la fiche [Les agents IA prennent le contrôle du cloud plus vite que les entreprises ne sécurisent leurs accès](2026-11-30-lmi-palo-alto-agents-ia-acces-cloud.md) (même écart adoption et sécurité, vu par un autre éditeur) et la fiche [L'AMF encadre l'usage de l'IA dans les conseils du CAC 40](2026-11-25-linformatique-amf-conseils-cac40-ia.md) (la gouvernance au niveau des conseils).
- **Un écart chiffré propre à la France** : 34 % ont des règles sur les données saisies dans l'IA (44 % en Europe, 53 % en Allemagne) et 39 % ont des mécanismes contre les fuites (51 % en Italie). L'écart entre adoption et gouvernance était connu ; le décrochage français par rapport aux voisins l'est moins.
- **La part sécurité des budgets IA** : 16 % des budgets IA vont à la cyberdéfense, deuxième poste derrière les gains de productivité (23 %).
- Pour le reste, redite du discours éditeur déjà fiché (agents qui élargissent la surface d'attaque, IA au service des SOC, expertise humaine à maintenir).

## 3. Résumé
L'article s'ouvre sur un paradoxe : 77 % des dirigeants européens prévoient d'augmenter leurs investissements en IA et en automatisation, mais moins de la moitié ont des règles claires sur les données utilisables dans ces outils. L'étude de HarfangLab, réalisée par Sapio Research auprès de 750 dirigeants dans six pays européens, donne les chiffres européens : 44 % ont des règles sur les données, 46 % imposent une revue de sécurité avant déploiement, 40 % ont une politique formelle d'usage. La France se distingue par plus d'ambition (47 % font de l'IA une priorité stratégique, 49 % prévoient une hausse significative des dépenses à 12 ou 24 mois) et moins d'encadrement (34 % de règles sur les données, contre 53 % en Allemagne ; 39 % de dispositifs contre les fuites, contre 51 % en Italie). L'article explique ensuite que les agents élargissent l'exposition : ils accèdent à des ressources internes, passent d'une application à l'autre et exécutent des actions, ce qui oblige la DSI à savoir quelles données, quelles autorisations et quelles opérations sont en jeu. Côté défense, l'IA aide les SOC à trier et corréler les alertes (exemple d'une activité PowerShell suspecte à reconstituer). Les budgets IA consacrent 16 % à la cyberdéfense. L'éditeur pose trois conditions d'une adoption sûre : des technologies gouvernées, de la transparence sur les modèles et les données, et le maintien de l'expertise humaine dans les décisions critiques. Conclusion : la majorité avance sans garde-fous systématiques, et l'assistance IA en sécurité doit rester explicable et vérifiable.

## 4. Citations et noms
**Citations** :
- « les risques sont davantage liés au développement massif et rapide d'IA "agentiques" polyvalentes », Anouck Teiller, CEO adjointe de HarfangLab.
- Les clients « s'inquiètent en parallèle des enjeux de protection des données et de sécurisation de ces agents », Guillaume Ruty, Chief Product Officer de HarfangLab.

**Noms cités** :
- *HarfangLab* : éditeur français de cybersécurité, commanditaire de l'étude.
- *Sapio Research* : institut qui a réalisé l'enquête (750 dirigeants, six pays).
- *Anouck Teiller* : CEO adjointe de HarfangLab, sur le risque des agents polyvalents.
- *Guillaume Ruty* : CPO de HarfangLab, sur les inquiétudes des clients.
- *State of Cybersecurity Report 2026* : l'étude présentée.

## 5. Mots-clés
gouvernance IA, sécurité, enquête, agents IA, adoption IA, conformité

## Lecture CPO
- **Implications** :
  - Pour un produit qui embarque de l'IA ou des agents, la politique de données (ce qui peut être saisi, ce qui sort) devient un critère d'achat chez les clients : la documenter dès la conception.
  - Côté organisation, une revue de sécurité avant déploiement (46 % en Europe) est un minimum à intégrer au cycle produit des fonctionnalités IA.
  - Pour une DSI française, l'écart avec l'Allemagne donne un argument de benchmark pour financer une politique d'usage.
- **Fiabilité** : étude commanditée par un éditeur de sécurité qui a intérêt à montrer un déficit de gouvernance. L'échantillon est annoncé (750 dirigeants), mais les dates de terrain, la liste complète des pays et les critères de sélection ne sont pas donnés. L'article reprend le communiqué sans contradiction.
- **Maturité** : Pratique établie : l'écart entre adoption et gouvernance est documenté par de nombreuses enquêtes ; seul le différentiel français est nouveau.
- **Réutilisation** : chiffre d'accroche pour une présentation client sur la gouvernance IA (34 % en France, 53 % en Allemagne) ; à citer avec la réserve sur le commanditaire.
