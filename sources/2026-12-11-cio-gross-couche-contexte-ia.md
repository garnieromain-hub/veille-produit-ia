# IT leaders: Skip the AI context layer at your peril (DSI : sauter la couche de contexte IA, c'est s'exposer)

**Référence** : Grant Gross, CIO.com, 10 décembre 2026, article (enquête auprès de dirigeants d'éditeurs et de cabinets), https://www.cio.com/article/4258822/it-leaders-skip-the-ai-context-layer-at-your-peril.html

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Beaucoup de DSI ont lancé des pilotes d'IA sans concevoir de couche de contexte métier, et cette « dette de contexte » coûtera cher à corriger quand les agents passeront à l'échelle : pour un agent autonome, un mauvais contexte ne donne plus une mauvaise réponse mais une mauvaise action. La couche de contexte devient la principale couche de contrôle des agents.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Sacolick, couche de contexte IA](2026-12-02-cio-sacolick-couche-contexte-ia.md) (même média, même thèse, cinq étapes pour la construire), la fiche [standards de portabilité du contexte](2026-12-09-cio-standards-portabilite-contexte-agents.md) (le contexte comme différenciation et verrou) et la fiche [T-Mobile, contexte des agents](2026-11-23-venturebeat-t-mobile-contexte-agents.md).
- Redite large de Sacolick, avec plusieurs témoins en commun (Collibra). Apports limités :
- **La « dette de contexte » nommée et détaillée** : cinq risques listés par Debojyoti Dutta (Nutanix) : coûts de tokens qui s'emballent avec des prompts gonflés, hallucinations sur données périmées, fuites de conformité, pipelines d'IA fantômes fragmentés, dépendance fournisseur.
- **La « taxe d'hallucination »** : selon une enquête commandée par Collibra, plus de la moitié des décideurs IT disent que leurs équipes passent de nombreuses heures à vérifier et corriger les sorties d'agents avant mise en production. Un coût caché à intégrer au business case.
- **Séparer lire, modifier et agir sans validation** : Raj Bakhru (Datasite) recommande de distinguer ces trois niveaux de droits et de les faire appliquer hors de l'agent, ce qui est plus précis que la « gouvernance des accès » des fiches précédentes.
- **Deux questions de contrôle par agent** (Manish Goyal, IBM Consulting) : comprend-il assez le métier pour agir correctement, et ses actions sont-elles explicables ?

## 3. Résumé
L'article part du constat que le contexte propre à l'entreprise est la condition pour tirer de la valeur de l'IA, d'autant plus quand des agents autonomes agissent sans supervision humaine, et que beaucoup de DSI se sont précipités sur des pilotes sans concevoir cette couche. Debojyoti Dutta (Nutanix) estime que la plupart des entreprises optimisent pour la démo plutôt que pour la production et accumulent une dette de contexte plus chère à rattraper ; il liste les cinq risques d'une absence de stratégie unifiée et ajoute que, quand les modèles deviennent interchangeables, un contexte portable est un avantage concurrentiel. Felix Van de Maele (Collibra) décrit la « taxe d'hallucination » payée par les salariés qui vérifient les sorties d'agents, chiffre issu d'une enquête commandée par Collibra, et rappelle qu'un prototype est facile mais qu'une mise en production est bien plus difficile. Raj Bakhru (Datasite) prend l'exemple d'une opération de fusion-acquisition : l'agent a besoin des données à jour de l'opération, du savoir institutionnel et des droits d'accès ; il recommande de séparer ce que l'agent peut lire, modifier et faire sans approbation, en appliquant ces limites à l'extérieur de l'agent, et précise que le but n'est pas de tout connecter. Manish Goyal (IBM Consulting) cite la fragmentation des données et l'hétérogénéité de la gouvernance comme freins, propose deux questions à poser pour chaque agent et prévient qu'un agent sans contexte peut répéter une erreur sur des centaines de transactions. L'article conclut par des recommandations : intégrer le contexte dans l'architecture dès le départ, identifier les informations et droits nécessaires, borner où l'agent opère, ce qu'il voit et ce qu'il peut faire.

## 4. Citations et noms
**Citations** :
- « Pour un chatbot, un mauvais contexte donne une mauvaise réponse ; pour un agent autonome, un mauvais contexte donne une mauvaise action » (« For a chatbot, bad context means a bad answer; for an autonomous agent, bad context means a bad action »), Debojyoti Dutta, Nutanix
- « Il est facile de prototyper et d'expérimenter, mais mettre réellement un agent en production est bien plus difficile » (« It's easy to prototype and to experiment, but actually taking a real agent in production is a lot harder »), Felix Van de Maele, Collibra
- « Le but n'est pas de connecter l'IA à tout. » (« The goal is not to connect AI to everything. »), Raj Bakhru, Datasite

**Noms cités** :
- *Grant Gross* : journaliste senior à CIO.com, auteur.
- *Debojyoti Dutta (Nutanix)* : chief AI officer, notion de dette de contexte et cinq risques.
- *Felix Van de Maele (Collibra)* : CEO, « taxe d'hallucination » et enquête commandée par Collibra.
- *Raj Bakhru (Datasite)* : global CTO, exemple de la fusion-acquisition et séparation des droits.
- *Manish Goyal (IBM Consulting)* : vice-président, deux questions de contrôle par agent.

## 5. Mots-clés
ingénierie du contexte, agents IA, gouvernance IA, gouvernance des données, dette technique, passage à l'échelle

## Lecture CPO
- **Implications** :
  - Pour chaque agent, documenter trois niveaux de droits (lire, modifier, agir sans validation) et les faire appliquer hors de l'agent, comme une exigence produit et non comme un réglage technique.
  - Chiffrer la « taxe d'hallucination » (temps de vérification humaine) dans le business case des agents, au même titre que le coût des tokens.
  - Poser les deux questions de Goyal (compréhension du métier, explicabilité des actions) comme critères de passage du pilote à la production.
- **Fiabilité** : article journalistique, mais tous les témoins sont des éditeurs ou cabinets qui vendent des briques de contexte, de données ou de conseil (Nutanix, Collibra, Datasite, IBM). Le seul chiffre vient d'une enquête commandée par Collibra, sans méthodologie publiée. Aucun retour d'expérience d'entreprise utilisatrice.
- **Maturité** : Tendance émergente : la couche de contexte est désormais un thème récurrent du discours DSI (troisième fiche CIO.com en dix jours), mais les mises en œuvre décrites restent théoriques.
- **Réutilisation** : citation Dutta (« mauvaise réponse contre mauvaise action ») pour un post LinkedIn ou une slide sur l'agent comme produit ; présentation client sur les critères de passage en production des agents.
