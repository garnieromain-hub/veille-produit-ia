# Cybersécurité : les agents IA prennent le contrôle du cloud plus vite que les entreprises ne sécurisent leurs accès

**Référence** : Louise Costa, Le Monde Informatique, 27 novembre 2026, article (compte rendu d'enquête éditeur : State of Cloud Security Report, 6e édition, Palo Alto Networks), https://www.lemondeinformatique.fr/cybersecurite-conformite/cybersecurite-les-agents-ia-prennent-le-controle-du-cloud-plus-vite-que-les-entreprises-ne-securisent-leurs-acces

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Les entreprises confient déjà aux agents IA des actions sur le code, les pipelines et la production, mais leurs contrôles n'ont pas suivi : les agents agissent sous l'identité des développeurs, leurs actions sont souvent impossibles à reconstituer et leurs accès difficiles à révoquer. Il faut traiter chaque agent comme une nouvelle recrue, avec une identité propre, un responsable humain et des accès révocables vite.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Deloitte State of AI](2026-11-13-deloitte-state-of-ai-enterprise-2026.md) (40 % laissent l'IA agir sans validation humaine), la fiche [Thiga sur le citizen developer](2026-11-25-thiga-fandre-citizen-developer-ia.md) (shadow AI et sécurité by design), la fiche [Thoughtworks Radar](2026-11-19-thoughtworks-radar-vol35.md) (« human-in-the-loop theater ») et la fiche [orchestration agentique en DSI](2026-11-20-itsocial-orchestration-agentique-dsi.md).
- **L'identité des agents comme angle mort chiffré** : 53 % journalisent les actions des agents sous l'identité d'un développeur ou de son jeton personnel, et 40 % ne peuvent pas reconstituer ce qu'un agent a fait (46 % dans les services financiers). Les fiches précédentes parlaient de gouvernance ; celle-ci isole le problème de l'identité non humaine.
- **Des agents déjà en production** : 73 % les autorisent à modifier du code, des configurations CI/CD ou la production, 44 % leur délèguent des tests de sécurité. L'autonomie n'est plus expérimentale côté infrastructure.
- **La validation humaine comme garde-fou principal, jugée fragile** : 56 % comptent sur une intervention humaine pour bloquer les actions risquées, ce qui recoupe la critique du « human-in-the-loop theater » de Thoughtworks, ici avec un chiffre.
- **Le shadow AI côté pipelines** : 43 % ont découvert des agents non approuvés par la sécurité, 30 % des identifiants d'agents non gérés dans leurs CI/CD ; la révocation d'un identifiant compromis prend 2,5 jours en moyenne.

## 3. Résumé
L'article rend compte de la sixième édition du State of Cloud Security Report de Palo Alto Networks, menée auprès de 2 800 dirigeants et professionnels de l'IT, du développement et de la cybersécurité dans dix pays. Constat de départ : 99 % des organisations confient aux agents des tâches autonomes ou semi-autonomes, 73 % les laissent modifier du code, des configurations CI/CD ou la production, et 44 % leur délèguent des tests de sécurité. Conséquence : 82 % voient les changements d'infrastructure s'accélérer, alors qu'en moyenne moins de trois des huit contrôles prévus avant mise en production sont appliqués ; 19 % des failles élevées ou critiques atteignent la production et leur correction prend 18,4 jours. Le contrôle repose sur l'humain pour 56 %, ce que l'article juge susceptible de montrer ses limites. Vient ensuite le cœur du sujet, les identités non humaines : 53 % tracent les actions des agents sous l'identité d'un développeur, 40 % ne peuvent pas les reconstituer, 43 % ont trouvé des agents non approuvés, 30 % des identifiants non gérés dans les pipelines ; 60 % révoquent les accès à la main, en 2,5 jours en moyenne. Focus France : 33 % ont adopté des plateformes de sécurité consolidées (23 % au niveau mondial), les identifiants codés en dur sont la première faiblesse (39 %), et 14 % jugent leur modèle opérationnel non préparé (8 % au niveau mondial). Sur les menaces dopées à l'IA de pointe, 98 % se disent préoccupés, 47 % rapprochent encore à la main vulnérabilités et menaces actives, et 19 % seulement ont une télémétrie unifiée du code à l'exécution. L'article conclut sur la recommandation de Raphaël Marichez (Palo Alto Networks) : traiter chaque agent comme une nouvelle recrue.

## 4. Citations et noms
**Citations** :
- « Un agent est à considérer comme une nouvelle recrue », Raphaël Marichez, CSO France et Europe du Sud, Palo Alto Networks

**Noms cités** :
- *Palo Alto Networks* : éditeur de cybersécurité, auteur de l'enquête et vendeur de plateformes de sécurité consolidées.
- *State of Cloud Security Report (6e édition)* : enquête auprès de 2 800 répondants dans dix pays.
- *Raphaël Marichez* : CSO France et Europe du Sud de Palo Alto Networks, auteur de la recommandation finale (identité propre, responsable humain, accès révocables).

## 5. Mots-clés
agents IA, sécurité, shadow AI, gouvernance IA, traçabilité, enquête

## Lecture CPO
- **Implications** :
  - Pour tout agent intégré au cycle de delivery (code, CI/CD, production), exiger une identité propre et un responsable humain nommé, au même titre qu'un nouvel arrivant.
  - Ajouter la traçabilité des actions d'agents aux critères de « definition of done » des plateformes internes : si on ne peut pas reconstituer, on ne délègue pas.
  - Ne pas faire de la validation humaine le seul garde-fou : outiller la révocation rapide des accès et les contrôles avant mise en production.
  - Pour un CPO d'éditeur, l'identité et la journalisation des agents deviennent des exigences d'achat des clients, à prévoir dans la roadmap.
- **Fiabilité** : enquête d'un éditeur de sécurité qui vend précisément les plateformes consolidées dont l'adoption est valorisée (conflit d'intérêts direct). Taille et pays de l'échantillon indiqués, mais ni questionnaire, ni dates de terrain, ni pondération dans l'article ; certains chiffres (99 %, 98 %) relèvent de formulations très larges.
- **Maturité** : Tendance émergente : la délégation d'actions de production aux agents est déjà massive selon l'enquête, mais la gestion des identités non humaines n'est qu'au début de sa structuration.
- **Réutilisation** : post LinkedIn « un agent est une nouvelle recrue : lui avez-vous donné un badge ? » ; présentation client DSI sur l'onboarding des agents (identité, responsable, révocation) ; article OCTO sur la validation humaine, chiffres à citer avec la réserve sur la source.
