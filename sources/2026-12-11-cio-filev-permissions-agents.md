# Why your AI agent permission model might fail, and how we rebuilt ours twice (Pourquoi votre modèle de permissions d'agents risque d'échouer, et comment nous avons refait le nôtre deux fois)

**Référence** : Andrew Filev (fondateur et PDG de Hops, fondateur de Wrike), CIO.com, 10 décembre 2026, tribune de praticien, https://www.cio.com/article/4258618/why-your-ai-agent-permission-model-might-fail-and-how-we-rebuilt-ours-twice.html

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Donner à chaque agent sa propre identité, comme à un salarié, est une impasse pour un agent généraliste : contexte incomplet, arbitrages d'accès intenables, catalogue d'agents ingérable. Le bon modèle est un agent unique qui hérite des permissions de la personne qui l'utilise, avec une double identité et un contrôle, dans le code du harnais, de ce qu'il a le droit de partager, pas seulement de lire.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [L'IA est-elle vraiment en train d'échapper au contrôle humain ?](2026-12-10-itforbusiness-brad-smith-controle-humain-ia.md) et la fiche [Cybersécurité : les agents IA prennent le contrôle du cloud](2026-11-30-lmi-palo-alto-agents-ia-acces-cloud.md) (l'agent gouverné comme une nouvelle recrue, avec identité propre), ainsi que la fiche [Gemini Agent](2026-12-10-jdn-gemini-agent-google-entreprise.md) (agents d'équipe dotés de leur propre compte).
- **Contre-pied du discours dominant** : alors que Microsoft (Ignite 2026), Palo Alto ou Google poussent l'agent doté de sa propre identité, l'auteur montre, par l'expérience, que ce modèle « salarié » (qu'il qualifie de design « skeuomorphe social ») échoue pour un agent généraliste et le réserve aux tâches automatisées.
- **Lire n'est pas partager** : le risque principal n'est pas l'accès mais la diffusion. Exemple : la DRH qui demande l'augmentation moyenne dans un canal de quarante managers, et l'agent qui, pour être utile, révèle les plus fortes hausses et leurs bénéficiaires.
- **Un contrôle avant publication dans un espace partagé** : si tous les lecteurs de la réponse ont accès aux sources, l'agent répond ; sinon, un second contrôle par IA évalue l'intention et la sensibilité, et demande l'accord de l'utilisateur.
- **Une grille de choix par usage** : agent hérité de l'utilisateur pour le travail demandé par des personnes ; identité propre et moindre privilège pour les tâches planifiées ; agent par espace pour les problèmes ponctuels.

## 3. Résumé
L'auteur part de l'annonce de Microsoft à Ignite 2026 de donner à chaque agent sa propre identité, et raconte les trois modèles de permissions successifs de son entreprise.
1. **Un agent par espace** (projet, canal) qui ne voit que cet espace : simple et sûr, mais le travail traverse les espaces, et ce modèle ne résout que des problèmes ponctuels.
2. **Un agent qui ressemble à un salarié**, construit autour d'un rôle (par exemple un agent « product manager » avec son nom et ses accès). Ses défauts : il ne connaît que ce qu'on a pensé à lui donner ; les arbitrages d'accès sont intenables (un agent RH qui accède aux données privées peut révéler le salaire d'un collègue, sans cet accès il sert peu) ; les salariés se retrouvent face à un catalogue d'agents et doivent deviner lequel est bien habilité ; certaines demandes sont impossibles (deux personnes aux questions privées différentes pour le même agent RH). Comme les modèles restent vulnérables à l'injection de prompt et se trompent parfois, les garde-fous doivent vivre dans le code déterministe du harnais, pas dans les instructions de l'agent.
3. **L'omni-agent** : un agent unique pour toute l'entreprise, qui hérite des permissions de son utilisateur et suit leurs changements ; ses actions portent une double identité (la personne qui demande, l'agent qui agit). Il a fallu le retravailler car lire un document ne donne pas le droit d'en partager le contenu : d'où le contrôle avant publication dans un espace partagé décrit plus haut.
L'auteur conclut par la place de chaque modèle et l'espoir que cette comparaison aide les entreprises à donner des agents très capables à leurs salariés sans sacrifier la confidentialité.

## 4. Citations et noms
**Citations** :
- « Le fait d'avoir le droit de lire un document ne signifie pas nécessairement qu'on a le droit d'en partager le contenu », Andrew Filev (« But having permission to read a document doesn't necessarily mean you have permission to share its contents. »)
- « La troisième version repose sur deux identités qui travaillent ensemble : la personne qui demande et l'agent qui agit pour elle », Andrew Filev (« The third version depends on two identities working together: the person who asks, and the agent that acts for them. »)

**Noms cités** :
- *Andrew Filev* : auteur, PDG de Hops, fondateur de Wrike ; parle de son propre produit.
- *Hops* : entreprise de l'auteur, dont l'agent a connu les trois modèles.
- *Microsoft, Ignite 2026* : déclencheur de l'article, avec l'identité propre pour chaque agent.
- *Design « skeuomorphe social »* : expression de l'auteur pour l'agent calqué sur un salarié.
- *Injection de prompt* : vulnérabilité qui justifie des garde-fous dans le code plutôt que dans les instructions.
- *Principe du moindre privilège* : règle retenue pour les tâches automatisées.

## 5. Mots-clés
agents IA, identité des agents, gouvernance des agents, sécurité, confidentialité, harnais

## Lecture CPO
- **Implications** :
  - Pour un agent interne généraliste, concevoir le modèle de permissions comme une décision produit de premier rang, avant les fonctionnalités : hériter des droits de l'utilisateur ou donner une identité propre change l'expérience, le risque et le catalogue d'agents.
  - Ajouter au backlog un contrôle « qui verra la réponse ? » pour tout agent qui publie dans un canal ou un document partagé.
  - Placer les garde-fous dans le harnais (code déterministe), pas dans le prompt : critère de revue d'architecture.
  - Réserver les identités propres d'agents aux tâches planifiées, avec moindre privilège : à confronter aux offres des éditeurs (Agent 365, agents d'équipe de Google).
- **Fiabilité** : retour d'expérience d'un fondateur qui décrit son propre produit (intérêt commercial direct) ; aucun chiffre, aucune donnée d'usage ni d'incident. Le raisonnement est néanmoins concret et les exemples vérifiables par tout concepteur d'agent.
- **Maturité** : Tendance émergente : la question des permissions des agents est au cœur des annonces des éditeurs, mais aucun modèle ne fait consensus et celui-ci contredit l'orientation de Microsoft.
- **Réutilisation** : thème « l'agent comme produit » (le modèle de permissions comme choix de conception) ; article OCTO comparant agent-salarié et agent hérité de l'utilisateur ; post LinkedIn « lire n'est pas partager ».
