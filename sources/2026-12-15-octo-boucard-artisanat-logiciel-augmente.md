# Du Software Craftsmanship à l'artisanat logiciel augmenté

**Référence** : Bruno Boucard, OCTO Talks (blog OCTO), 12 décembre 2026, article de doctrine, https://blog.octo.com/du-software-craftsmanship-a-lartisanat-logiciel-augmente

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
L'IA agentique ne signe pas la fin du Software Craftsmanship : ses finalités (un logiciel bien conçu, utile, maintenable) restent, seuls les moyens changent. Déléguer l'écriture du code ne délègue pas la responsabilité ; l'expertise se déplace vers la compréhension du métier, la conception et deux disciplines nouvelles, le Context Engineering et le Harness Engineering, qui transforment le savoir tacite des experts en patrimoine collectif utilisable par les humains comme par les agents.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Camus, l'équipe face aux agents](2026-12-05-octo-camus-equipe-agents-garanties.md), la fiche [Dompé, l'amont et l'aval du SDLC](2026-12-05-octo-dompe-goulot-amont-aval-sdlc.md), la fiche [Le Ticket, c'est quoi un harnais](2026-12-05-le-ticket-harnais-ia-definition.md) et la fiche [Thiga, Product Builder 2027](2026-11-25-thiga-product-builder-2027.md) (qui citait déjà context et harness engineering).
- **Un tableau qui articule contexte et harnais** : pour chaque situation, ce qu'on donne à l'agent (règle métier, ADR, exigences de sécurité) et ce qui le vérifie (tests d'acceptation, tests d'architecture, outils d'analyse de sécurité). Les fiches précédentes définissaient chaque notion séparément ; celle-ci les rend opérationnelles en paires.
- **Le savoir tacite devient un patrimoine explicite** : le contexte formalise connaissances métier et intentions d'architecture, le harnais formalise pratiques et contrôles ; l'ensemble est réutilisable d'une équipe à l'autre. Lecture voisine de la fiche Devoteam (harnais comme actif capitalisé), mais vue depuis le métier du développeur.
- **Capacité de production contre capacité de maîtrise** : l'IA augmente la première, pas la seconde ; produire plus de code n'est pas produire plus de valeur. Rejoint Dompé sur le goulot déplacé, avec en plus huit axes de renforcement, dont la collaboration métier-ingénierie et la mesure de la valeur effectivement apportée.
- **Les éditeurs passent du poste du développeur au système de production** : JetBrains Air (IDE, Air Teams, Air Governance pour politiques, audit et coûts) et Visual Studio 2026 (agents spécialisés, Agent Harness, BYOM, MCP, Skills), avec la réserve que certains éléments ne sont encore qu'annoncés.
- **L'angle identitaire** : la crise du métier de développeur est traitée comme une transformation humaine (parallèle prudent avec les canuts lyonnais), pas seulement technique.

## 3. Résumé
L'auteur part d'une crise existentielle : l'IA agentique ébranle le sentiment d'utilité des développeurs et touche à leur identité professionnelle. Il esquisse un parallèle prudent avec les révoltes des canuts (1831 et 1834), la singularité actuelle étant la vitesse du changement, en « à peine deux ans ». Il soutient que le manifeste du Software Craftsmanship (2009) reste d'actualité : écrire du code n'a jamais été une fin en soi, et déléguer l'écriture n'est pas déléguer la responsabilité. L'ingénierie logicielle devient plus essentielle : compréhension du métier, modélisation stratégique (DDD), spécification des comportements (BDD, SDD), intentions architecturales, modélisation tactique, processus distribués, qualité. Le développement agentique déplace les exigences sans réduire l'expertise. Il introduit alors deux disciplines : le Context Engineering, qui organise les informations utiles aux agents sans les noyer, et le Harness Engineering, qui conçoit leur environnement d'exécution (instructions, outils, vérifications, boucles de rétroaction, garde-fous), illustrés par un tableau de six situations. Ensemble, elles transforment le savoir individuel en patrimoine collectif. Il analyse ensuite les orientations de JetBrains, qui après 26 ans centrés sur le poste du développeur vise tout le système de production avec Air, et de Microsoft avec Visual Studio 2026. Il appelle à repenser le système d'ingénierie en distinguant capacité de production et capacité de maîtrise, et liste huit axes à renforcer : collaboration métier-ingénierie, qualité des spécifications et modèles métier, explicitation des intentions architecturales, capitalisation des connaissances, industrialisation des pratiques, environnements agentiques adaptés aux équipes, vérification, supervision et gouvernance, mesure de la valeur. Il conclut sur une délégation raisonnée : « Notre raison d'être demeure. Notre savoir-faire évolue. Notre responsabilité reste entière. » L'article se termine par la promotion de deux formations OCTO Academy.

## 4. Citations et noms
**Citations** :
- « L'IA agentique ne signe donc pas la fin du Software Craftsmanship. » (Bruno Boucard)
- « Nous ne sommes plus nécessairement celles et ceux qui écrivent chaque ligne de code, mais nous tenons toujours le manche. » (Bruno Boucard)
- « L'enjeu n'est donc pas de déléguer systématiquement, mais de déléguer avec discernement. » (Bruno Boucard)

**Noms cités** :
- *Bruno Boucard* : auteur, OCTO.
- *Manifesto for Software Craftsmanship (2009)* : référence dont l'auteur défend la permanence.
- *Canuts lyonnais* : parallèle historique sur l'automatisation et l'identité du métier.
- *JetBrains Air, Air Teams, Air Governance (ex-JetBrains Central)* : offre agentique à trois niveaux, du développeur à l'organisation.
- *Microsoft, Visual Studio 2026, Visual Studio Code* : passage à une approche agentique intégrée (Agent Harness, BYOM, MCP, Skills, convergence IDE/CLI).
- *DDD, BDD, SDD, ADR, Example Mapping, EventStorming, Gherkin, Sagas* : pratiques de conception jugées plus centrales que jamais.
- *Context Engineering, Harness Engineering* : les deux disciplines au cœur de la proposition.
- *OCTO Academy* : organisme de formation d'OCTO, promu en fin d'article.

## 5. Mots-clés
harnais agentique, ingénierie du contexte, compétences, spécification, gestion des connaissances, vérification

## Lecture CPO
- **Implications** :
  - Les spécifications, modèles métier et exemples (Example Mapping, Gherkin) deviennent le contexte des agents : la qualité du travail de discovery et de cadrage du PM se répercute directement sur ce que produisent les agents.
  - Mesurer la capacité de maîtrise et pas seulement le débit : une équipe qui produit plus de code sans vérification renforcée accumule de la dette.
  - Traiter le contexte et le harnais comme des actifs d'équipe, versionnés et partagés, avec un responsable : sujet d'organisation, pas seulement d'outillage.
  - Côté recrutement et formation, la conception et la modélisation métier prennent le pas sur la vitesse d'écriture du code.
- **Fiabilité** : doctrine d'un praticien OCTO, cohérente et argumentée, sans données chiffrées ni retour d'expérience client ; intérêt commercial explicite (formations OCTO Academy en fin d'article). Les éléments sur JetBrains et Microsoft sont en partie des annonces.
- **Maturité** : Tendance émergente : context et harness engineering se diffusent dans le discours (plusieurs fiches récentes), mais leur pratique outillée en équipe reste rare.
- **Réutilisation** : article OCTO sur l'agent comme produit (le tableau contexte/harnais comme grille de conception) ; présentation client DSI sur capacité de production contre capacité de maîtrise ; post LinkedIn « Déléguer le code, pas la responsabilité ».
