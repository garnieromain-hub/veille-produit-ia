# F5 acquiert Zenity pour garder les agents IA sous contrôle

**Référence** : Laurent Delattre, IT for Business, 7 décembre 2026, article, https://www.itforbusiness.fr/f5-zenity-securite-agents-ia-110825

**Axe** : Investissement tech (IA appliquée au produit)

## 1. L'idée clé
En rachetant Zenity pour environ 700 millions de dollars, F5 veut relier l'inventaire et l'analyse comportementale des agents IA à ses contrôles réseau et API, pour bloquer une action hors mission avant qu'elle n'atteigne l'application ou le modèle. L'opération est logique dans un marché de la sécurité qui se consolide autour des agents, mais elle ne règle ni l'empilement des rachats ni la gouvernance de la chaîne agentique complète.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [CIO, le marché agentique en plein chaos](2026-12-01-cio-gross-marche-agentique-chaos.md), où le RSSI de Zenity décrivait une « guerre totale » sur la couche de contrôle, la fiche [Orchestration agentique et DSI](2026-11-20-itsocial-orchestration-agentique-dsi.md) (le verrouillage passe du modèle à la console) et la fiche [re:Invent 2026 du même auteur](2026-12-07-itforbusiness-reinvent-2026-tour-controle-agents.md) (tour de contrôle des agents chez AWS).
- **La guerre de la couche de contrôle se règle par rachats** : Check Point et Cyata (février), Cisco et Astrix Security (juin), CrowdStrike et Fiddler AI (novembre), F5 et Zenity (décembre). Les spécialistes de la sécurité des agents sont absorbés par les grands éditeurs de sécurité, en parallèle des consoles des hyperscalers.
- **Le contexte de mission comme critère de sécurité** : l'exemple de l'agent qui peut résumer un dossier mais aussi le partager à l'extérieur résume le problème. Les droits d'accès ne suffisent plus, il faut savoir si l'action sert la tâche.
- **Une couverture inégale selon les plateformes** : dans Microsoft Copilot Studio, Zenity surveille mais bloque peu. La sécurité tierce dépend de ce que la plateforme d'agents laisse faire.
- **Un acheteur en série** : quatrième rachat IA de F5 depuis juin 2025 (Fletch, CalypsoAI, SurePath AI), sans calendrier d'intégration ; l'auteur doute d'une console unifiée.

## 3. Résumé
F5, acteur historique de la distribution et de la sécurité applicatives (BIG-IP, protection des API), a signé le 3 décembre le rachat de la totalité du capital de Zenity, startup israélienne de sécurité des agents IA, pour environ 700 millions de dollars hors dette et trésorerie, plus des actions réservées à la rétention de salariés ; la clôture est attendue entre janvier et mars 2027 selon le dépôt à la SEC. L'auteur replace l'opération dans un mouvement général : Microsoft (Agent 365), Google, AWS, OpenAI et Anthropic poussent tous des outils de contrôle des agents, et les éditeurs de sécurité rachètent (Check Point, Cisco, CrowdStrike). Zenity, connu d'abord pour la gouvernance du no-code, s'est recentré sur les agents construits ou déployés par les métiers : inventaire, cartographie des droits, gouvernance des actions selon le contexte de la tâche, sur postes, SaaS, cloud public et datacenters. F5 veut brancher ces données sur ses propres contrôles pour bloquer une requête en amont ; selon son PDG, François Locoh-Donou, la télémétrie de trafic de F5 nourrira les modèles comportementaux de Zenity, qui rendront en retour les contrôles plus précis. Le produit SaaS de Zenity restera vendu seul. L'argument pour les DSI : relier l'inventaire des agents aux contrôles existants plutôt qu'ajouter un outil. L'auteur conclut sur ses réserves : quatrième rachat IA de F5, recouvrements entre technologies, enjeu réel situé dans la chaîne agentique multi-plateformes, et une double question pour 2027 sur les actions bloquées et les actions légitimes cassées.

## 4. Citations et noms
**Citations** :
- « Un agent chargé de résumer un dossier peut aussi avoir les droits nécessaires pour le partager à l'extérieur. », Laurent Delattre
- « Combien d'actions hors mission la solution de sécurisation de l'agentique saura-t-elle bloquer ? Et combien d'actions légitimes cassera-t-elle au passage ? », Laurent Delattre

**Noms cités** :
- *F5* : acquéreur, spécialiste de la distribution et de la sécurité applicatives (BIG-IP).
- *Zenity* : startup israélienne de sécurité et de gouvernance des agents IA, rachetée.
- *François Locoh-Donou* : PDG de F5, décrit la boucle entre télémétrie de trafic et modèles comportementaux.
- *Fletch, CalypsoAI, SurePath AI* : précédents rachats IA de F5.
- *Check Point / Cyata, Cisco / Astrix Security, CrowdStrike / Fiddler AI* : autres rachats de la consolidation de la sécurité des agents.
- *Microsoft (Agent 365, Copilot Studio), Google, AWS, OpenAI (Frontier), Anthropic (Claude Managed Agents)* : plateformes qui proposent leurs propres outils de contrôle des agents.
- *SEC* : dépôt réglementaire d'où viennent le calendrier et les conditions.

## 5. Mots-clés
fusions et acquisitions, sécurité, agents IA, gouvernance IA, consolidation, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Pour un produit d'agents, exposer la mission de chaque agent (tâche, actions attendues) de façon exploitable par des outils de sécurité tiers : c'est le critère que les acheteurs vont outiller.
  - Côté DSI, privilégier une sécurité des agents branchée sur les contrôles existants plutôt qu'un outil de plus, mais vérifier sa couverture réelle sur chaque plateforme d'agents (cas Copilot Studio).
  - Dans les choix de fournisseurs, anticiper la consolidation : un spécialiste de la sécurité des agents choisi aujourd'hui sera probablement racheté demain, avec un risque sur la feuille de route.
  - Mesurer les faux positifs autant que les blocages : une sécurité qui casse des actions légitimes tue l'adoption.
- **Fiabilité** : article de presse fondé sur l'annonce et le dépôt SEC, avec une analyse critique de l'auteur ; montant et calendrier sourcés, propos du PDG rapportés au discours indirect.
- **Maturité** : Tendance émergente : la consolidation de la sécurité des agents est engagée (quatre rachats en un an), mais les produits intégrés ne sont pas encore disponibles.
- **Réutilisation** : revue trimestrielle capital-risque et M&A (avec la fiche Crunchbase de novembre) ; présentation client sur la pile de gouvernance des agents (avec les fiches re:Invent et orchestration agentique) ; post LinkedIn sur la question « combien d'actions légitimes cassées ».
