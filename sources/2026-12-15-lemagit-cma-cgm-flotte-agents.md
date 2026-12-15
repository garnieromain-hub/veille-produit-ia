# La flotte d'agents IA de CMA CGM

**Référence** : Christophe Auffray, LeMagIT, 14 décembre 2026, étude de cas (propos de Virgile Boëssé, CMA CGM, et Jordan Ngata, Wavestone, au salon Adopt AI 2026), https://www.lemagit.fr/etude/La-flotte-dagents-IA-de-CMA-CGM

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Chez CMA CGM, distribuer 100 000 licences d'IA générative ne vaut pas adoption : il faut piloter l'IA interne comme un produit, avec des métriques d'usage hebdomadaires. Pour passer aux agents sur un processus critique (la mainlevée des conteneurs), le groupe construit une unité modèle réplicable, gradue la gouvernance selon le risque (les « pistes de ski agentiques ») et rend le métier propriétaire des agents et de leurs résultats.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Adopt AI, processus et agents](2026-12-08-lemagit-adopt-ai-processus-agents.md) (même salon, process owners et prolifération des agents), la fiche [Johnson, responsabilité des agents](2026-12-11-cio-johnson-responsabilite-agents.md) (un propriétaire nommé par agent) et la fiche [DHL](2026-12-14-cio-dhl-ia-rh-600000-salaries.md) (gouvernance qui ralentit, assumée).
- **Une gouvernance graduée, avec des délais de mise en production** : vert (assistants, environ une semaine), bleu (workflows internes, un mois), rouge (actions dans des systèmes tiers, deux à trois mois), noir (agents autonomes et systèmes critiques, quatre à cinq mois). Là où DHL assume une gouvernance lente uniforme, CMA CGM proportionne le délai au risque.
- **Un processus critique réellement opéré par des agents** : plus de 60 agents en micro-tâches assurent la mainlevée des conteneurs, où une erreur engage la responsabilité financière du groupe. Les cas Adopt AI fichés restaient des prototypes ou des processus moins exposés.
- **« Commencer par une maison »** : une unité modèle réplicable à environ 80 %, puis une matrice de capacités qui active ou désactive des agents selon la maturité de chaque agence, plutôt qu'un système central.
- **L'adoption interne pilotée comme un produit B2C** : directs hebdomadaires façon Twitch, ateliers « Labs » de deux heures, champions locaux, DRH sponsor, suivi chaque lundi des utilisateurs actifs hebdomadaires par domaine. La métrique d'adoption devient l'usage actif, pas le nombre de licences.
- **Un rôle nouveau, le « Fleet Agent Manager »** : responsable de la flotte d'agents d'une entité, appuyé sur un plan de contrôle qui suit en temps réel tokens, conformité, précision et arrêts d'urgence.

## 3. Résumé
L'article part du déploiement de l'IA générative chez CMA CGM, présenté à Adopt AI 2026 : 80 000 licences Vibe Work (modèles Mistral) et 20 000 licences Microsoft Copilot distribuées via les filiales. Le déploiement s'est heurté à des contraintes variées selon les pays : AI Act et explicabilité en Europe (justifier l'attribution des licences selon le profil d'usage), cadres spécifiques en Californie et en Corée du Sud, Great Firewall à contourner en Chine pour accéder aux instances Mistral. Virgile Boëssé, head of AI product, refuse les formations descendantes et applique un pilotage produit inspiré du B2C, testé chez Air France : parcours en ligne suivis par des milliers de salariés chaque semaine, direct hebdomadaire façon Twitch, ateliers « Labs » de 6 à 20 personnes qui construisent leurs propres prompts, champions locaux, DRH en « Executive Influencer » qui interpelle les équipes sur leur participation, suivi hebdomadaire des inactifs par entité. La feuille de route compte quatre axes : « AI for all », « Fix the basic », « Deeply transformative process » et des produits clients (statut des expéditions en direct). Le cas phare est la délivrance du fret (Cargo Release) : vérifications réglementaires, identité du destinataire, documents hétérogènes, dernier prérequis au paiement ; plus de 60 agents y extraient des données, rédigent des courriels et croisent CRM, statuts douaniers et heures d'arrivée. Le groupe a construit une unité modèle répliquée à 80 % dans les agences, combinant règles déterministes et validation humaine quand les contrôles ne concluent pas, avec éditeurs, Data Factories internes et start-up (dont des agents vocaux). La gouvernance repose sur les « Agentic Ski Slopes », des agents de cybersécurité et de conformité qui auditent les dossiers de qualification, une « usine d'ingénierie » agentique et un Governance Control Plane à deux niveaux (direction et Fleet Agent Managers). L'article conclut sur la responsabilité : le métier possède le processus, l'agent et ses résultats ; la direction suit chaque lundi les utilisateurs actifs du portefeuille d'applications IA.

## 4. Citations et noms
**Citations** :
- « Le déploiement n'est pas synonyme d'adoption. », Virgile Boëssé (CMA CGM)
- « On ne commence pas par construire une immense tour. », Virgile Boëssé
- « La gouvernance n'est pas un gros mot. », Jordan Ngata (Wavestone)

**Noms cités** :
- *CMA CGM* : armateur, cas étudié.
- *Virgile Boëssé* : head of AI product de CMA CGM, auparavant chez Air France, porteur du pilotage produit de l'adoption et de la doctrine « le business est propriétaire du processus ».
- *Jordan Ngata* : Senior Manager AI chez Wavestone, co-intervenant, défend une gouvernance au rythme de l'IA.
- *Adopt AI 2026* : salon où le cas a été présenté.
- *Vibe Work (Mistral) et Microsoft Copilot* : les deux outils d'IA générative distribués (80 000 et 20 000 licences).
- *Cargo Release* : processus de délivrance du fret, opéré par plus de 60 agents.
- *Agentic Ski Slopes* : matrice de gouvernance en quatre couleurs proportionnée au risque.
- *Governance Control Plane et Fleet Agent Managers* : outil de supervision centralisé et responsables de flotte d'agents par entité.
- *Data Factories* : équipes internes d'industrialisation.
- *AI Act* : réglementation européenne qui impose d'expliquer l'attribution des licences.

## 5. Mots-clés
agents IA, gouvernance des agents, adoption IA, conduite du changement, retour d'expérience, passage à l'échelle

## Lecture CPO
- **Implications** :
  - Mesurer l'adoption d'un outil IA interne en utilisateurs actifs hebdomadaires par domaine, comme un produit, et non en licences distribuées.
  - Adopter une gouvernance à paliers de risque, avec un délai de qualification cible par palier, pour éviter que tout agent subisse le régime le plus lourd.
  - Concevoir les agents comme une unité réplicable avec une matrice de capacités activables localement, plutôt qu'un système central unique.
  - Clarifier dès le départ que le métier est propriétaire de l'agent et de ses résultats, et créer un rôle de responsable de flotte d'agents.
- **Fiabilité** : compte rendu journalistique d'une prise de parole de salon, où l'entreprise et son cabinet de conseil (Wavestone) présentent leur projet sous un jour favorable. Chiffres de déploiement (licences, nombre d'agents, délais) sans résultat mesuré sur la mainlevée (taux d'erreur, délais, coûts).
- **Maturité** : Tendance émergente : la gouvernance graduée et la responsabilité métier se diffusent, mais les déploiements d'agents sur processus critiques restent rares et peu documentés en résultats.
- **Réutilisation** : présentation client sur la gouvernance des agents (les quatre pistes de ski comme visuel) ; article OCTO « l'agent comme produit » avec le Fleet Agent Manager et l'unité réplicable ; post LinkedIn sur « déploiement n'est pas adoption ».
