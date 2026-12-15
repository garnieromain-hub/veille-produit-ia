# Projet SAP : les coûteuses leçons du distributeur britannique Asda

**Référence** : Reynald Fléchaux, IT for Business, 14 décembre 2026, article (retour d'expérience présenté à la conférence du club des utilisateurs SAP britanniques et irlandais, complété par Computer Weekly, Diginomica et The Register), https://www.itforbusiness.fr/asda-projet-sap-lecons-111109-111109

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
En voulant à la fois se séparer du SI de Walmart et moderniser son architecture, Asda a démultiplié des risques sous-évalués et sous-financés : plus de 1,2 milliard de livres, un an et demi de retard et des ventes pénalisées. Selon son responsable SAP, la qualité des données doit être un prérequis des mises en production, et un « no go » est la preuve que les contrôles fonctionnent, pas un échec.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Birmingham et Oracle, 128 M£](2026-11-30-register-birmingham-oracle-128m.md) (autre échec ERP britannique, causé par les personnalisations), la fiche [Perancin (USF), code spécifique et S/4HANA](2026-12-14-itforbusiness-perancin-usf-code-specifique-s4hana.md) et le discours dominant sur les dérives ERP (personnalisation et gouvernance défaillante).
- **Le coût d'un double objectif** : séparer et moderniser en même temps, sur plus de 2 000 systèmes et un parc passé de 620 à plus de 1 400 points de vente. L'échec ne vient pas ici de la personnalisation (Birmingham) mais du cumul assumé de deux transformations.
- **Un coût complet, sorti des comptes** : 1,224 Md£ dont seulement 168 M£ d'investissements, et 284,2 M£ de charges exceptionnelles sur 2025 (pertes de marchandises, surcoûts en magasin, conseil, prolongation des systèmes Walmart). Le gros de la facture est opérationnel, pas du capex IT.
- **Les interfaces comme lieu du risque** : un écart de valorisation de stock de 21 M£ entre Manhattan et SAP, qui a touché les comptes trimestriels. « Chaque interface entre systèmes est un endroit où les chiffres peuvent diverger. »
- **Le report comme mécanisme de gouvernance** : bascules suspendues avant les périodes commerciales sensibles ou faute de critères remplis, présentées comme une réussite du contrôle.

## 3. Résumé
L'article présente Asda (près de 26 Md£ de chiffre d'affaires, environ 130 000 salariés) et le bilan tiré par Mitch Collinson, responsable SAP, à Birmingham, d'un projet achevé en 2025 avec un an et demi de retard. « Project Future » devait affranchir Asda du SI de Walmart, qui l'avait cédé en 2021. Selon les comptes de la holding Bellis Finco, il a mobilisé 1,224 Md£ fin 2025, dont 168 M£ d'investissements, et généré 284,2 M£ de charges exceptionnelles sur le seul exercice 2025. La direction reconnaît l'effet des bascules sur les ventes du second semestre, la disponibilité en rayon et l'expérience en ligne : chiffre d'affaires hors carburant en recul de 3,3 %, résultat opérationnel avant exceptionnels en baisse d'environ 55 %, même si la politique de baisse des prix joue aussi. Asda a choisi de moderniser plutôt que de copier Walmart : S/4HANA via RISE with SAP, Manhattan Active pour les entrepôts, Blue Yonder pour la préparation en ligne, plus de 2 000 systèmes concernés, pendant que le réseau doublait. Collinson ne regrette pas le choix à long terme, mais reconnaît des risques démultipliés qui auraient dû être mieux évalués et financés. Les alertes étaient là dès 2024 : écart de 21 M£ entre stocks Manhattan et SAP révélé par The Register, bascule des grands magasins repoussée à 2025. La leçon principale porte sur la qualité des données avant mise en production, avec des effets directs sur le réapprovisionnement. Collinson défend le droit au report. Il conclut sur un retour à la normale : incidents majeurs soutenables depuis novembre 2025, disponibilité au-dessus de 95 % (plus haut depuis huit ans), et la plateforme doit désormais servir l'IA pour le réapprovisionnement et la tarification.

## 4. Citations et noms
**Citations** :
- « Chaque interface entre systèmes est un endroit où les chiffres peuvent diverger », Mitch Collinson (Asda), rapporté par Diginomica
- Un « no go » montre que les mécanismes de contrôle fonctionnent et n'est pas un échec, Mitch Collinson (propos rapportés)

**Noms cités** :
- *Asda* : distributeur britannique, cas étudié.
- *Mitch Collinson* : responsable SAP d'Asda, auteur du retour d'expérience.
- *Walmart* : ancien propriétaire, dont il fallait quitter le SI.
- *Project Future* : nom du programme de séparation et de modernisation.
- *Bellis Finco* : holding d'Asda, dont les comptes chiffrent le coût.
- *SAP S/4HANA (RISE with SAP), Manhattan Active, Blue Yonder* : briques de la nouvelle architecture.
- *UKISUG* : club des utilisateurs SAP britanniques et irlandais, cadre de la prise de parole.
- *Computer Weekly, Diginomica, The Register* : médias sources de compléments (dont le rapport d'incident interne).

## 5. Mots-clés
rationalisation applicative, dérive des projets, qualité des données, gestion des risques, retour d'expérience, dette technique

## Lecture CPO
- **Implications** :
  - Dans un arbitrage de portefeuille, chiffrer explicitement le risque de cumuler séparation et modernisation, et le financer, plutôt que de le présenter comme une simple économie d'échelle.
  - Inclure dans le business case les coûts opérationnels de bascule (pertes, surcoûts en magasin, prolongation de l'ancien système) : ici, l'essentiel de la facture.
  - Faire de la qualité des données et de la réconciliation aux interfaces un critère de go/no go formel, et valoriser le report comme décision de pilotage.
  - Pour les DSI qui voient l'ERP comme socle de l'IA, garder en tête que la stabilisation précède tout usage IA.
- **Fiabilité** : journaliste spécialisé, qui croise la prise de parole du responsable SAP (intéressé à présenter un bilan positif) avec les comptes publiés et un rapport d'incident interne révélé par la presse ; chiffres financiers sourcés.
- **Maturité** : Pratique établie : les leçons (qualité des données, critères de bascule, risques des programmes cumulés) sont connues ; l'apport est un cas chiffré récent.
- **Réutilisation** : présentation client sur les grands programmes ERP et la gouvernance des bascules, en duo avec Birmingham ; post LinkedIn « le no go est un succès du contrôle » ; argumentaire contre les programmes big bang.
