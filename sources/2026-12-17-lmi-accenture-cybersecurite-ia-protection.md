# IA en entreprise : 95 % des organisations l'adoptent, mais seules 10 % sont suffisamment protégées

**Référence** : Louise Costa, Le Monde Informatique, 16 décembre 2026, article (compte rendu du rapport « State of Cybersecurity 2026 » d'Accenture), https://www.lemondeinformatique.fr/donnees-ia/ia-en-entreprise-95-des-organisations-l-adoptent-mais-seules-10-sont-suffisamment-protegees

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
L'adoption de l'IA va beaucoup plus vite que sa sécurisation : 95 % des grandes entreprises ont déployé des outils d'IA avancés, mais 10 % seulement disposent de l'ensemble des pratiques et contrôles nécessaires. Les architectures de sécurité ont été conçues avant l'IA et ne couvrent pas ses nouveaux points d'exposition, en particulier les agents.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Cybersécurité : les agents IA prennent le contrôle du cloud plus vite que les entreprises ne sécurisent leurs accès](2026-11-30-lmi-palo-alto-agents-ia-acces-cloud.md) (même autrice, enquête éditeur sur le même écart) et la fiche [Pourquoi votre modèle de permissions d'agents risque d'échouer](2026-12-11-cio-filev-permissions-agents.md).
Redite largement du constat « adoption plus rapide que sécurisation » ; apports :
- **Un écart chiffré sur un large échantillon** : 2 275 dirigeants de grandes entreprises, 17 pays, 18 secteurs, avec un écart de 95 % contre 10 % plus frappant que les chiffres de Palo Alto.
- **Une projection financière** : jusqu'à 687 milliards de dollars de pertes cumulées entre 2027 et 2030 sans renforcement, et des pertes annuelles qui passeraient de 59 à près de 299 milliards de dollars entre 2026 et 2030. C'est un scénario modélisé par un cabinet qui vend du conseil cyber, pas un bilan.
- **La faiblesse de la préparation organisationnelle** : 30 % ont déployé une feuille de route cyber intégrée, 15 % ont testé leur résilience, 68 % sont aux niveaux de maturité les plus faibles.

## 3. Résumé
L'article part du constat d'Accenture : l'IA est déjà massivement déployée (95 % des grandes entreprises ont adopté des outils d'IA avancés), mais sa sécurisation est en retard (10 % ont l'ensemble des pratiques et contrôles). Il décrit ensuite les nouveaux risques : modèles, jeux de données, API, agents autonomes, extensions et connexions tierces élargissent la surface d'attaque. Un agent doté de droits étendus peut atteindre des ressources sensibles sans que les contrôles classiques s'appliquent. Côté menace, 96 % des organisations ont vu augmenter les cyberattaques impliquant l'IA, et les techniques sophistiquées utilisant l'IA auraient progressé de 300 % depuis 2023. La préparation organisationnelle reste faible : 30 % ont déployé à grande échelle une feuille de route cyber intégrée, 15 % ont testé et validé leur résilience, 68 % sont classées aux niveaux de maturité les plus bas. L'article présente ensuite la projection financière d'Accenture, explicitement comme un scénario : jusqu'à 687 milliards de dollars de pertes cumulées entre 2027 et 2030 sans renforcement. Il termine sur les recommandations du cabinet : étendre les contrôles à tout l'écosystème IA, gérer les identités des agents, appliquer le moindre privilège, encadrer les actions autonomes, prévoir confinement, reprise et tests réguliers. La méthodologie annoncée : 2 275 dirigeants d'entreprises de plus de 300 millions de dollars de chiffre d'affaires, 18 secteurs, 17 pays.

## 4. Citations et noms
**Citations** :
- « L'IA s'installe dans les systèmes d'information, mais sa sécurisation reste à la traîne. » (Louise Costa, Le Monde Informatique)

**Noms cités** :
- *Accenture* : cabinet de conseil, auteur du rapport « State of Cybersecurity 2026 » et des recommandations.
- *State of Cybersecurity 2026* : enquête auprès de 2 275 dirigeants de grandes entreprises.

## 5. Mots-clés
sécurité, agents IA, identité des agents, gouvernance IA, enquête

## Lecture CPO
- **Implications** :
  - Tout agent mis en production doit avoir une identité propre, des droits minimaux et des actions autonomes bornées : à intégrer aux critères de « prêt pour la production » des produits IA.
  - Les tests de résilience (confinement, reprise après une action erronée d'un agent) sont à budgéter dans les initiatives IA, pas à laisser à la seule équipe cyber.
  - Pour un comité de portefeuille, le chiffre de 10 % sert d'argument pour conditionner le passage à l'échelle d'un cas d'usage IA à un niveau de sécurisation vérifié.
- **Fiabilité** : enquête d'un cabinet qui vend du conseil en cybersécurité, relayée sans recul critique. L'article ne précise ni le mode de collecte, ni la pondération, ni les critères du classement de maturité. Les pertes projetées viennent d'une modélisation non détaillée.
- **Maturité** : Tendance émergente : l'écart entre adoption et sécurisation de l'IA, surtout agentique, est confirmé par plusieurs enquêtes d'éditeurs et de cabinets, mais les pratiques de sécurisation des agents restent naissantes.
- **Réutilisation** : présentation client DSI et RSSI (« 95 % adoptent, 10 % sont protégés ») ; à citer avec prudence dans un article OCTO sur l'agent comme produit (identité et droits de l'agent comme exigences produit).
