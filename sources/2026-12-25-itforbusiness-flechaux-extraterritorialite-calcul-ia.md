# Après les données, le droit extraterritorial des États-Unis s'étend aux capacités de calcul IA

**Référence** : Reynald Fléchaux, IT for Business, 24 décembre 2026, article d'analyse (rubrique Eco), https://www.itforbusiness.fr/extraterritorialite-droit-americain-gpu-ia-europe-111488

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
Héberger ses GPU dans un datacenter français ne suffit plus à échapper au droit américain : après les données (FISA 702, Cloud Act), Washington encadre l'usage et la localisation des accélérateurs IA exportés. L'indépendance capitalistique et juridique d'un fournisseur ne le protège plus si son matériel est américain ; les DSI doivent élargir leur analyse des dépendances au calcul et à ses conditions juridiques.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [LeMagIT sur la loi de contrôle des exportations](2026-12-23-lemagit-loi-controle-export-puces-ia.md) (même texte, lu sous l'angle géopolitique et NVIDIA, avec des éléments spéculatifs) et la fiche [Derouet, souveraineté : l'année des preuves](2026-12-23-informatiquenews-derouet-souverainete-annee-preuves.md).
- **Les règles s'appliquent déjà aux datacenters européens** : une réglementation du BIS en vigueur depuis le 19 novembre soumet à autorisation des changements d'usage des accélérateurs sans qu'ils quittent le datacenter, y compris les H100 et H200, avec effet rétroactif et une échéance au 17 février 2027 pour les prestations existantes. La fiche LeMagIT présentait un dispositif futur.
- **Un seuil concret** : 12 millions de TPP, soit environ 760 H100 SXM, atteignable en additionnant des datacenters interconnectés. Un hébergeur européen de taille moyenne est donc concerné.
- **Un correctif à la lecture de LeMagIT** : selon IT for Business, le texte exclut expressément la désactivation à distance et la géorestriction ; il prévoit des vérifications de localisation (audits, attestations, serveur de référence) et un possible registre des équipements et des utilisateurs finaux. LeMagIT évoquait une « coupure possible du calcul ».
- **La question posée à SecNumCloud et aux clouds de confiance** : pas d'incompatibilité établie avec le référentiel de l'ANSSI, mais une dépendance matérielle qui interroge Bleu, S3NS et les offres « souveraines » des hyperscalers.
- **Cinq questions actionnables à poser à son fournisseur** : périmètre juridique, informations transmissibles, accès des filiales étrangères, continuité de service, réversibilité.

## 3. Résumé
L'article ouvre sur un constat : héberger ses serveurs IA en France pourrait ne plus suffire. Le Congrès a adopté le S. 6088 (Export Controls Modernization Act of 2026), voté à l'unanimité au Sénat le 20 décembre puis à la Chambre, pas encore promulgué. Il porte sur l'accès à distance aux accélérateurs et la localisation des équipements exportés ; un volet donne 150 jours aux alliés comme les Pays-Bas (donc ASML) pour aligner leurs contrôles sur les machines de fabrication de puces. Première partie : les restrictions touchent déjà les datacenters européens via la réglementation BIS du 19 novembre (périmètre, seuil de 12 millions de TPP, FAQ du 1er décembre sur la rétroactivité, échéance du 17 février 2027) ; le texte imposerait au Commerce de réglementer l'accès à distance sous 60 jours. Deuxième partie : vers un registre américain des GPU exportés, avec des vérifications de localisation dans l'année, mais sans « kill switch ». Troisième partie : SecNumCloud face à une nouvelle extraterritorialité ; l'auteur rappelle que l'ANSSI vise aussi la disponibilité face aux injonctions extra-européennes et interroge Bleu, S3NS et les engagements de continuité des hyperscalers. Conclusion : un nouveau niveau de dépendance, d'autant que les alternatives aux accélérateurs américains restent limitées, suivi d'un encadré de cinq questions à poser à son fournisseur de cloud.

## 4. Citations et noms
**Citations** :
- « Vos GPU sont en France, leur mode d'emploi s'écrit à Washington » (IT for Business, intertitre de l'article)
- « Il ne s'agirait donc pas de doter Washington d'un kill switch sur les infrastructures IA européennes. » (Reynald Fléchaux)

**Noms cités** :
- *Export Controls Modernization Act of 2026 (S. 6088)* : loi adoptée par le Congrès, en attente de promulgation.
- *BIS (Bureau of Industry and Security), département du Commerce* : auteurs de la réglementation du 19 novembre et futurs gestionnaires du registre.
- *Nvidia (H100, H200, B200, B300), AMD* : fabricants des accélérateurs concernés.
- *ASML* : fabricant néerlandais de machines à puces visé par l'alignement des alliés.
- *ANSSI, SecNumCloud* : référentiel français de cloud de confiance, dont la compatibilité est interrogée.
- *Bleu, S3NS* : offres de cloud de confiance sur technologies Microsoft Azure et Google Cloud.
- *FISA section 702, Cloud Act (2018)* : précédents d'extraterritorialité sur les données.
- Aucun juriste ni analyste n'est cité.

## 5. Mots-clés
réglementation, souveraineté, infrastructure ia, dépendance fournisseur, réversibilité, continuité d'activité

## Lecture CPO
- **Implications** :
  - Ajouter l'origine des accélérateurs et leur régime d'export à la cartographie des dépendances des produits IA, au même titre que la localisation des données.
  - Reprendre les cinq questions de l'article dans les appels d'offres cloud et IA de 2027, et vérifier les exclusions des clauses de continuité.
  - Pour les projets d'IA internalisée (GPU sur site ou chez un hébergeur français), intégrer l'échéance du 17 février 2027 et le coût d'éventuelles autorisations dans le business case.
- **Fiabilité** : journaliste spécialisé, analyse fondée sur les textes (loi, réglementation et FAQ du BIS) ; aucune source humaine citée, et une partie des dispositions reste au conditionnel tant que la loi n'est pas promulguée. Plus prudent et plus sourcé que l'article de LeMagIT sur le même texte.
- **Maturité** : Signal faible : la réglementation du BIS s'applique déjà, mais la loi n'est pas promulguée et ses modalités (registre, vérifications) restent à définir.
- **Réutilisation** : table ronde souveraineté (angle « après les données, le calcul ») ; check-list des cinq questions dans une présentation client DSI ; à croiser avec la fiche LeMagIT en signalant la divergence sur le « kill switch ».
