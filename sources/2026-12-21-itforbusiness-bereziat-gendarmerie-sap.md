# Général Vincent Béréziat (Gendarmerie) : « Nous sommes notre propre intégrateur de SAP »

**Référence** : Laurent Delattre, IT for Business, 18 décembre 2026, article tiré d'un entretien (Matinale d'IT for Business, entretien mené par Thomas Pagbé), https://www.itforbusiness.fr/vincent-bereziat-gendarmerie-sap-s4hana-integrateur-111314

**Axe** : Portefeuille numérique

## 1. L'idée clé
La Gendarmerie migre son ERP RH vers SAP S/4HANA (bascule prévue fin mars 2027) avec ses propres équipes, sur ses propres datacenters : un centre de compétences interne de gendarmes lui permet de décider seule de ses évolutions et de leur calendrier, malgré la dépendance à l'éditeur. Le prochain enjeu n'est plus l'ERP lui-même mais le contrôle des flux de données face aux usages d'IA non officiels et aux agents.

## 2. Ce qui est nouveau
**Par rapport à** : [Projet SAP : les coûteuses leçons du distributeur britannique Asda](2026-12-15-itforbusiness-asda-sap-lecons.md) (migration SAP intégrée, dérive de coûts et de délais). Discours dominant : une migration S/4HANA se fait avec un intégrateur et, de plus en plus, vers le cloud de l'éditeur.
- **L'internalisation complète de l'intégration** : un centre de compétences composé de gendarmes, contre-modèle du recours à l'intégrateur, présenté comme un moyen de garder la maîtrise malgré la dépendance à SAP.
- **On-premise assumé, cloud envisagé pour deux raisons précises** : les innovations (dont l'IA) que SAP réserve à ses offres cloud et la capacité de redémarrer ailleurs en cas de panne.
- **Le risque IA vu depuis l'ERP** : petites applications d'IA non officielles autour du système, fuite de données RH, agents agissant dans l'ERP alors que les effectifs ne suivront pas.

## 3. Résumé
La Gendarmerie nationale prépare la bascule de son ERP RH (actes de gestion, temps de travail, paie des militaires) vers SAP S/4HANA pour fin mars 2027, avec ses équipes et sur ses infrastructures. Le général de brigade Vincent Béréziat, sous-directeur du SI des ressources humaines, explique que l'institution a son centre de compétences interne, composé de gendarmes qui développent et adaptent l'ERP, d'où le titre. Elle exploite aussi ses datacenters, avec des personnels surtout militaires, et un contrat opérationnel de continuité même en crise grave. Le choix de SAP, vieux de près de vingt ans, crée une dépendance à un éditeur européen et à sa feuille de route, mais le centre de compétences laisse la Gendarmerie maîtresse des modifications et du calendrier. Au départ, elle avait déjà SAP HANA et un ECC à jour ; il a fallu concilier projets métier en cours et traitement de la dette technique, sur un chantier de plus de deux ans. Le général attend de voir si la nouvelle version simplifiera les procédures. La migration se fait sur site ; le cloud intéresse pour l'accès aux innovations que SAP y réserve et pour la reprise ailleurs. Sur l'IA, des usages échappent déjà aux circuits officiels ; il anticipe la multiplication de petites applications autour de l'ERP, avec un risque de fuite de données RH, et veut d'abord contrôler les flux entrants et sortants. Il anticipe aussi des agents virtuels agissant directement dans l'ERP, faute d'effectifs suffisants, et veut s'y préparer pour garder la main.

## 4. Citations et noms
**Citations** :
- « Nous sommes notre propre intégrateur de SAP » (Vincent Béréziat)
- « Notre contrat opérationnel, c'est de continuer à fonctionner et d'être les derniers à tomber. » (Vincent Béréziat)
- « Nous opérons nos propres datacenters, mais nous n'en avons pas trente-six. » (Vincent Béréziat)

**Noms cités** :
- *Vincent Béréziat* : général de brigade, sous-directeur du SI des ressources humaines de la Gendarmerie nationale.
- *Thomas Pagbé* : journaliste d'IT for Business, mène l'entretien.
- *SAP (S/4HANA, ECC, HANA)* : éditeur et versions de l'ERP RH.
- *Gendarmerie nationale* : terrain du retour d'expérience.

## 5. Mots-clés
rationalisation applicative, internalisation, dépendance fournisseur, dette technique, shadow ia, retour d'expérience

## Lecture CPO
- **Implications** :
  - Internaliser la compétence d'intégration sur un progiciel critique redonne la maîtrise du calendrier : un arbitrage à poser face au coût d'un intégrateur.
  - Une migration ERP doit concilier explicitement roadmap métier et dette technique dans le même portefeuille.
  - Cartographier dès maintenant les flux de données autour de l'ERP, avant la vague d'applications IA et d'agents.
  - Anticiper la pression de l'éditeur vers le cloud (innovations réservées) dans la stratégie de dépendance.
- **Fiabilité** : responsable public parlant de son propre programme, sans chiffres de coûts ni d'effectifs ; pas d'intérêt commercial. Le contexte régalien (continuité en crise) limite la transposition.
- **Maturité** : Pratique établie : migration S/4HANA et dilemme on-premise contre cloud sont classiques ; l'apport est le modèle d'intégration internalisée et le regard sur l'IA autour de l'ERP.
- **Réutilisation** : présentation client secteur public sur l'internalisation des compétences et la souveraineté opérationnelle ; duo avec la fiche Asda dans une présentation sur les grands programmes ERP ; post LinkedIn « être son propre intégrateur ».
