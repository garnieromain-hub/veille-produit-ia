# Capital-risque : l'IA fait le tri, l'humain garde le pari

**Référence** : Pierre Berthoux, Maddyness, 17 décembre 2026, décryptage réalisé avec Sopra Steria Ventures (entretiens), https://www.maddyness.com/2026/12/17/capital-risque-ia-fonds-sopra-steria-ventures-elaia/

**Axe** : Investissement tech

## 1. L'idée clé
Les fonds confient désormais à l'IA le tri des dossiers, la pré-analyse et le reporting, avec des gains de temps massifs ; mais une IA qui raisonne en médiane dit non à l'exception, alors que la performance d'un fonds tient à quelques succès hors norme. Le paramétrage de l'erreur dépend donc de la thèse du fonds, et la différence se fera sur le réseau, la réputation et des profils capables de challenger la machine.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches capital-risque déjà dans `sources/` ([moral des VC à Slush](2026-11-24-maddyness-moral-vc-helsinki-slush.md), [prédictions VC 2027 de Moatti](2026-12-11-crunchbase-moatti-predictions-vc-2027.md)), qui traitent de ce que les fonds financent, pas de la manière dont ils travaillent avec l'IA.
- **Un fonds outillé de 19 agents, avec ses chiffres** : chez Sopra Steria Ventures, un mémo passe de 30 à 50 heures d'analyste à 2 ou 3 heures de rédaction plus autant de relecture, un teaser de 1 à 2 semaines à 3 à 5 heures, et 80 % des fondateurs reçoivent une réponse en moins de deux semaines (contre 20 à 25 %).
- **Le taux d'erreur comme choix de thèse** : le fonds corporate, qui vise 1,5 à 2 fois sa mise sans loi de puissance, règle ses agents de tri pour tolérer 25 à 30 % d'erreurs plutôt que de risquer des faux négatifs ; Elaia, fonds VC, réserve l'humain aux « zones grises » pour repêcher l'exception. Un même outil, deux réglages opposés selon le modèle économique.
- **Le premier filtre n'est pas de l'IA générative** : chez Elaia, 80 à 90 % des 5 000 dossiers annuels sont écartés par des règles simples, et l'outil de sourcing du marché est devenu une « commodité ».
- **Former sans l'IA d'abord** : les nouveaux arrivants d'Elaia travaillent sans IA pour savoir la challenger ; Sopra Steria Ventures écarte les profils purement financiers au profit de profils hybrides data, ingénierie ou no code.

## 3. Résumé
L'article part de l'étude Affinity *Private Capital Predictions for 2026* (275 professionnels du capital-investissement) : la part qui utilise l'IA dans ses décisions passe de 13 % à 28 %, et plus de la moitié consacre au moins 21 heures par semaine à l'étude de dossiers. Socheat Chhay décrit ensuite les 19 agents construits en un an et demi chez Sopra Steria Ventures, du sourcing au suivi : vérification des decks au regard de la thèse, premiers jets de mémos, veille sur les participations, reporting. Exemples : repérage de la start-up varsovienne Quesma, détection d'un écart de 40 % entre le business plan d'une participation et ses chiffres actuels, mise en relation réussie d'une participation avec d'autres clients du groupe. Les gains chiffrés suivent, sous une règle « ops neutral » : le coût des outils doit être couvert par les heures économisées. Alexis Frentz décrit l'entonnoir d'Elaia (5 000 opportunités, une quinzaine d'investissements), un premier filtre à base de règles, puis une pré-analyse automatique validée par un humain, et insiste sur la confidentialité (données non utilisées pour l'entraînement, conservation jusqu'à 30 jours chez les fournisseurs, modèles ouverts en local pour une confidentialité totale). Vient la tension centrale, le « piège de la médiane » : Frentz doute qu'une machine repère l'exception, quand Chhay, dont le fonds ne joue pas la loi de puissance, préfère des agents permissifs. L'article se clôt sur la formation et le recrutement, puis sur un consensus : l'IA deviendra un standard comme l'e-mail, et la différence se jouera sur l'historique, le réseau, et des analystes qui retournent voir fondateurs et clients au lieu de produire des slides.

## 4. Citations et noms
**Citations** :
- « Les faux négatifs, je n'en veux pas. » (Socheat Chhay, Sopra Steria Ventures)
- « 19 agents IA qui couvrent tout notre métier » (Socheat Chhay)

**Noms cités** :
- *Socheat Chhay* : directeur général de Sopra Steria Ventures, fonds corporate du groupe Sopra Steria ; porte l'approche « agents partout, tolérance à l'erreur ».
- *Alexis Frentz* : partner chez Elaia ; porte la réserve sur l'exception et la formation sans IA.
- *Sopra Steria Ventures* : fonds corporate, partenaire du décryptage.
- *Elaia* : fonds VC français d'une quarantaine de personnes, du pre-seed au pre-IPO, agréé AMF.
- *Affinity* : éditeur américain, auteur du rapport *Private Capital Predictions for 2026* (enquête menée du 22 septembre au 31 octobre 2025, 275 répondants), https://www.affinity.co/report/affinity-investment-predictions-report
- *Quesma* : start-up de Varsovie repérée par les agents de Sopra Steria Ventures.
- *Loi de puissance* : principe du VC selon lequel quelques succès font la performance ; explique l'écart entre les deux fonds.

## 5. Mots-clés
capital-risque, agents IA, humain dans la boucle, retour d'expérience, compétences, confidentialité des données

## Lecture CPO
- **Implications** :
  - Pour tout produit IA de tri ou de recommandation, le réglage faux positifs / faux négatifs est une décision métier liée au modèle économique, pas un paramètre technique : à poser explicitement avec le métier.
  - La règle « ops neutral » (le coût de l'outillage IA couvert par les heures économisées) est un critère de business case simple, réutilisable en dehors du capital-risque.
  - Former d'abord sans l'IA pour pouvoir la challenger : piste concrète pour l'intégration des juniors dans les équipes produit et data.
- **Fiabilité** : contenu réalisé avec Sopra Steria Ventures (partenariat éditorial), donc vitrine de ses pratiques ; gains déclarés, non audités. Le chiffre Affinity est sourcé, mais l'enquête date de septembre-octobre 2025 : le passage de 13 % à 28 % décrit donc 2025, pas l'année écoulée ; Affinity vend un CRM aux fonds.
- **Maturité** : Tendance émergente : outillage IA en cours de banalisation dans les fonds (28 % selon Affinity), avec quelques fonds très avancés.
- **Réutilisation** : table ronde ou article OCTO sur « régler l'erreur selon la stratégie » ; post LinkedIn sur le piège de la médiane ; exemple de retour d'expérience agentique hors tech pour une présentation client.
