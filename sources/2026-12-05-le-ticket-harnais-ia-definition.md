# C'est quoi un harnais en IA ?

**Référence** : Kevin Deniau, Le Ticket, 5 décembre 2026, article pédagogique, https://www.le-ticket.fr/harnais-ia-llm-definition-barreaux-mcp/152010/

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
Pour la plupart des usages, le harnais compte plus que le modèle : le même LLM donne des résultats très différents selon ce qui l'entoure. Le harnais se gravit comme une échelle en sept barreaux, quatre pour personnaliser (prompts, instructions, skills, plugins) et trois pour agir (outils, MCP, API et CLI), et la plupart des gains se font sur les trois ou quatre premiers.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Le harnais, l'angle mort de la souveraineté de l'IA](2026-11-26-jdn-clair-harnais-souverainete-ia.md) (le harnais comme enjeu de dépendance) et la fiche [Koleva (Mistral) à la School of Product](2026-12-02-octo-school-of-product-koleva-mistral-frontier-ai.md) (le gain vient de la recherche, pas du modèle).
- **Une échelle lisible pour les équipes produit** : la distinction entre barreaux de personnalisation (qui donnent au modèle une meilleure connaissance de l'utilisateur, sans le rendre plus intelligent) et barreaux d'action (outils, MCP, API) donne un vocabulaire commun aux PM non techniques.
- **Le produit comme harnais** : l'exemple de YouSpot, le CRM personnel de Dharmesh Shah, décrit « un harnais d'IA avec un CRM à l'intérieur », où l'IA choisit son contexte au lieu que le logiciel le choisisse pour elle. C'est une inversion de conception utile pour penser un produit IA.
- Définition grand public : l'article précise lui-même que les ingénieurs entendent par harnais une mécanique plus technique (boucle, fenêtre de contexte, mémoire, permissions).

## 3. Résumé
L'article compare le LLM au moteur d'une voiture : il ne fait que compléter du texte, sans mémoire d'une conversation à l'autre ni accès aux outils ou aux données. Le harnais est « le reste de la voiture », un empilement de couches qui comble ces manques. Les quatre premiers barreaux personnalisent : prompts précis, instructions réutilisables, skills (des playbooks avec consignes, scripts, modèles et exemples) et plugins (connexions à des applications et données). Les trois suivants permettent d'agir : les outils (une action unique, exécutée par le harnais à la demande du modèle), le MCP (un standard comparé à l'USB-C, pour qu'un serveur d'outils fonctionne avec n'importe quelle IA) et les API et CLI, que Dharmesh Shah réunit sous le nom d'« expérience utilisateur agentique ». L'article distingue les harnais généralistes (ChatGPT, Claude) des harnais sur mesure, et prend l'exemple de YouSpot. Un tableau associe chaque barreau à un besoin. Conclusion : il n'est pas obligatoire de monter tous les barreaux ; ceux qui tirent le plus de valeur de l'IA n'ont pas de prompt secret, ils ont simplement gravi quelques barreaux de plus.

## 4. Citations et noms
**Citations** :
- « le harnais compte plus que le modèle » (Kevin Deniau)
- « YouSpot n'est pas un CRM avec de l'IA à l'intérieur. » (Kevin Deniau, d'après Dharmesh Shah)

**Noms cités** :
- *Dharmesh Shah* : cofondateur et CTO de HubSpot, auteur du concept d'expérience utilisateur agentique et créateur de YouSpot.
- *MCP (Model Context Protocol)* : standard de connexion des outils aux modèles.
- *ChatGPT, Claude* : harnais généralistes cités en exemple.

## 5. Mots-clés
harnais agentique, agents IA, conception de produits IA, adoption IA, interopérabilité

## Lecture CPO
- **Implications** :
  - Utiliser l'échelle en sept barreaux comme grille de maturité pour l'adoption de l'IA dans une équipe produit.
  - Pour un produit IA, se demander qui choisit le contexte : le logiciel ou l'agent.
  - Prioriser instructions et skills partagées avant d'investir dans des agents outillés.
- **Fiabilité** : article pédagogique d'un média produit francophone, sans données ; s'appuie largement sur Dharmesh Shah, dirigeant d'un éditeur (HubSpot) qui a intérêt à promouvoir l'approche agentique.
- **Maturité** : Pratique établie : le vocabulaire (skills, MCP, outils) est stabilisé ; c'est sa vulgarisation pour les PM qui est utile.
- **Réutilisation** : schéma de l'échelle pour une formation de PM à l'IA ; post LinkedIn « le harnais compte plus que le modèle ».
