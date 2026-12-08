# Hugo Duminil-Copin, mathématicien : « comprendre ce que l'on fait devient une compétence rare »

**Référence** : Reynald Fléchaux, IT for Business, 7 décembre 2026, article (compte rendu d'une intervention au salon FOST, Paris-La Défense, 1er décembre 2026), https://www.itforbusiness.fr/hugo-duminil-copin-ia-comprendre-competence-rare-110795

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
L'IA produit désormais des résultats mathématiques mieux que les mathématiciens, et ces résultats peuvent être vérifiés formellement. Mais vérifier n'est pas comprendre : quand la production devient abondante, la compréhension devient la ressource rare, et le vrai danger est que les nouvelles générations n'acquièrent jamais les compétences qui permettent de comprendre.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Macif et Inria sur les « dettes » de l'IA](2026-11-30-alliancy-macif-inria-dettes-ia.md) (dette de compétences chez les développeurs, transmission aux juniors), la fiche [Anderson sur la dette technique](2026-11-24-cio-anderson-faa-dette-technique-ia.md) et la fiche [revue de code par les agents](2026-11-25-venturebeat-leaddev-revue-code-agents.md) (les agents qui écrivent le code le relisent aussi).
- **L'argument vient du terrain le plus formel qui soit** : en mathématiques, la vérification par Lean est exhaustive, et pourtant la compréhension manque. L'analogie avec un logiciel qui passe ses tests sans que l'équipe le maîtrise rend l'argument plus fort que les alertes habituelles sur la qualité du code généré.
- **Une grille de trois questions avant d'utiliser l'IA** : l'outil est-il nécessaire, peut-on contrôler le résultat, peut-on le comprendre ? C'est plus simple et plus réutilisable que les cinq « dettes » de la chaire Macif-Inria.
- **L'inversion de la rareté** : les résultats deviennent abondants, la compréhension rare. L'auteur en tire une piste pour les DSI : consacrer plus de ressources à comprendre et maîtriser le code produit, et non à en produire davantage.
- **Une chronologie 2026 des annonces mathématiques des laboratoires** (Erdős, percolation, Navier-Stokes, Yang-Mills, Riemann), utile comme repère, mais présentée comme non validée scientifiquement.

## 3. Résumé
Hugo Duminil-Copin, médaille Fields 2022 et professeur à l'IHES, part d'un constat personnel : il y a quatre ans, ChatGPT le contredisait à tort sur l'un de ses propres résultats ; aujourd'hui, l'IA surpasse nettement les mathématiciens dans la résolution de problèmes. Il attribue ce saut à trois ruptures de 2026 : l'association des modèles avec Lean, un langage de vérification formelle des démonstrations ; la capacité des modèles à faire des analogies entre domaines éloignés ; les systèmes multi-agents, qui produisent des démonstrations plus élaborées. OpenAI a ainsi publié plus de 700 manuscrits en octobre. Puis vient le retournement : une démonstration validée formellement n'est pas pour autant comprise, comme un logiciel peut passer ses tests sans que ses développeurs sachent comment il fonctionne. Il propose trois questions à se poser avant d'utiliser l'IA (nécessité, contrôle, compréhension). Le plus grand risque, selon lui, est que les jeunes générations ne développent jamais ces compétences faute de pratique ; l'article le transpose aux développeurs juniors et à la « dette cognitive » en entreprise. Il évoque aussi le plaisir du travail intellectuel, menacé par l'automatisation. Il rappelle que William Thurston, dès 1994, voyait la finalité des mathématiques dans la compréhension plutôt que dans les démonstrations. Conclusion de l'article : la production devient abondante, la compréhension rare, et les DSI pourraient devoir investir davantage pour comprendre et maîtriser le code. Un encadré liste les annonces de 2026, de la réfutation d'une conjecture d'Erdős par un modèle d'OpenAI (20 mai) à l'hypothèse de Riemann annoncée par Levent Alpöge (Anthropic) avec Claude (20 novembre), toutes non validées scientifiquement à ce stade.

## 4. Citations et noms
**Citations** :
- « Comprendre ce que l'on fait devient une compétence rare », Hugo Duminil-Copin
- « [L'IA] nous fait aussi oublier pourquoi nous exerçons ces activités en premier lieu », Hugo Duminil-Copin
- « Nous devons construire les concepts qui expliquent ce monde mathématique et être capables de les transmettre », Hugo Duminil-Copin

**Noms cités** :
- *Hugo Duminil-Copin* : mathématicien, médaille Fields 2022, professeur à l'IHES, intervenant.
- *FOST (Future of Software Technologies)* : salon où il est intervenu le 1er décembre.
- *Lean* : langage de vérification formelle des démonstrations, combiné aux modèles d'IA.
- *OpenAI* : plus de 700 manuscrits publiés en octobre, annonces sur Erdős et Navier-Stokes.
- *Anthropic, Claude, Levent Alpöge* : démonstration attribuée à Claude en théorie de la percolation, annonce sur l'hypothèse de Riemann.
- *William Thurston* : mathématicien qui, en 1994, plaçait la compréhension au-dessus de la démonstration.
- *Dette cognitive* : notion reprise par l'article pour transposer le propos à l'entreprise.

## 5. Mots-clés
compétences, talents juniors, vérification, dette cognitive, esprit critique

## Lecture CPO
- **Implications** :
  - Ajouter « peut-on comprendre le résultat ? » aux critères d'usage de l'IA dans les équipes produit et tech, à côté de « peut-on le contrôler ? ».
  - Ne pas confondre tests verts et maîtrise : prévoir du temps de compréhension du code et des prototypes générés, surtout avant qu'ils deviennent des produits.
  - Protéger des parcours d'apprentissage pour les PM et développeurs juniors, qui risquent de ne jamais construire les compétences que l'IA court-circuite.
- **Fiabilité** : un scientifique de tout premier plan, sans intérêt commercial ; propos rapportés par un journaliste, la transposition à l'entreprise (juniors, DSI) est en partie celle de l'article. Les annonces mathématiques citées ne sont pas validées.
- **Maturité** : Tendance émergente : l'inquiétude sur la perte de compréhension et la transmission aux juniors se diffuse, sans pratiques établies pour y répondre.
- **Réutilisation** : post LinkedIn sur « vérifier n'est pas comprendre » et les trois questions ; article OCTO sur les dettes cachées de l'IA (avec Macif-Inria et Anderson) ; table ronde sur les compétences des juniors.
