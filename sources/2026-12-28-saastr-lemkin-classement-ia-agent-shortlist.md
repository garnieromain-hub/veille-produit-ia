# 37 B2B Apps Rank Top 3 in ChatGPT or Claude. Our AI Agent Wouldn't Shortlist Any of Them. (37 applications B2B sont dans le top 3 de ChatGPT ou Claude, notre agent IA n'en retiendrait aucune)

**Référence** : Jason Lemkin (fondateur de SaaStr), SaaStr, 26 décembre 2026, billet d'analyse avec données propriétaires, https://www.saastr.com/37-b2b-apps-rank-top-3-in-chatgpt-or-claude-our-ai-agent-wouldnt-shortlist-any-of-them/

**Axe** : Product management (IA appliquée au produit)

## 1. L'idée clé
Être recommandé par ChatGPT ou Claude ne dit presque rien de la capacité d'un logiciel B2B à être évalué, acheté et utilisé par un agent. Quand les agents deviennent les acheteurs, ce qui compte est l'API, un serveur MCP, des prix publics et des limites d'appel suffisantes : c'est une responsabilité du produit, pas du marketing.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Salesforce : monétisation des agents et serveurs MCP](2026-12-05-lemagit-salesforce-mcp-monetisation-agents.md) (l'accès des agents devient une ligne de facture), la fiche [Google-Agent et le blocage des sites](2026-11-26-bdm-google-agent-blocage-sites.md) (rester lisible par les agents), la fiche [IA et GEO RH](2026-12-07-jdn-shah-salaires-assistants-ia.md) (mesurer ce que les IA disent d'une entreprise) et le discours dominant sur le GEO/AEO, qui traite la visibilité dans les assistants comme un sujet marketing.
- **Une mesure qui sépare visibilité et « achetabilité » par un agent** : sur 812 applications B2B, la corrélation entre rang dans ChatGPT et note d'aptitude aux agents est faible (r = 0,219, 4,8 % de variance expliquée ; Claude : r = 0,154). Les fiches GEO mesuraient la présence dans les réponses, pas ce qui se passe après.
- **Des leaders de catégorie mal notés** : environ un numéro un sur six n'atteint pas le seuil de présélection (Marketo 39, Webex 48, Calendly 55, New Relic 61).
- **Un critère d'achat vécu** : SaaStr a quitté Marketo en 2026 après plus de dix ans parce que ses agents n'avaient qu'environ une heure d'API exploitable par jour, avant une hausse de 12 % au renouvellement. Les limites d'appel deviennent un motif de churn.
- **Le produit responsable de la « note agent »** : marketing ne peut pas corriger des limites d'API ; recommandation de faire tenter l'achat et la mise en route par un agent, sans aide, en une semaine.

## 3. Résumé
Point de départ : ChatGPT et Claude classent Calendly premier de sa catégorie, mais 10K, l'agent de SaaStr présenté comme son « VP Revenue IA », lui donne 55/100, sous le seuil de 70 pour la présélection. SaaStr compare les top 10 des deux assistants (relevés en direct) à la note de 10K pour 812 applications ; la note mesure la capacité d'un agent à évaluer, acheter et exploiter l'application (API, serveur MCP, prix publics, fonctionnement sans interface). 37 applications sont dans un top 3 tout en étant sous 70. Les corrélations sont faibles (ChatGPT r = 0,219, Claude r = 0,154) et nulles avec Synth, le comparatif à l'aveugle de SaaStr (r = 0,010). Les applications présentes dans les deux top 10 notent 76,8 en moyenne, celles absentes des deux 71,6 ; les numéros un, environ 79, mais 17 à 18 % d'entre eux ratent la présélection. L'auteur précise que ces applications ont des clients satisfaits : 10K ne juge que l'aptitude aux agents. Il illustre avec Marketo (heure d'API quotidienne, renouvellement +12 %) et avance une explication non testée : les assistants ont absorbé beaucoup de contenus élogieux sur les leaders, qui n'aident pas un agent bloqué par une clé d'API, un appel commercial obligatoire, des prix cachés ou des limites prévues pour quelques humains. SaaStr achète rarement hors des deux premiers choix de son agent, et une présélection peut tomber en douze heures (prime sans données de conversion, engagement de plusieurs mois, pression par la rareté). Recommandations : confier la note agent au produit, faire tenter l'achat par un agent, publier un prix d'entrée et les paliers, relever les limites d'API avant les renouvellements, et, pour les applications non classées, livrer une API et un serveur MCP en un trimestre. Conclusion : continuer l'AEO, mais vérifier ce qu'un agent pense de son produit (outil Ask10K).

## 4. Citations et noms
**Citations** :
- Le marketing ne peut pas corriger des limites d'API : rendre le produit responsable de la note agent (Jason Lemkin, recommandation paraphrasée)
- Un rapport AEO ne vous dira pas qu'un agent vous a écarté (Jason Lemkin, paraphrase de « An AEO report wouldn't reveal whether an agent has passed on an app »)

**Noms cités** :
- *Jason Lemkin* : fondateur de SaaStr, auteur.
- *10K* : agent IA construit par SaaStr, qui note les applications et produit la « Shortlist » (70) et le « Buy » (85).
- *Synth* : comparatif à l'aveugle par profil client idéal de SaaStr, sans corrélation avec les classements.
- *Ask10K* : outil public de consultation des notes.
- *ChatGPT, Claude* : assistants dont les classements sont comparés.
- *Calendly, Marketo, Webex, Zoho CRM, Gainsight, Eventbrite, Vimeo, New Relic* : leaders classés haut par les assistants mais notés sous 70.
- *AEO (Answer Engine Optimization)* : optimisation de la visibilité dans les réponses des assistants.
- *MCP (serveur)* : interface d'accès des agents, critère de la note.

## 5. Mots-clés
GEO, agents IA, MCP, tarification, stratégie produit, saas

## Lecture CPO
- **Implications** :
  - Ajouter « l'agent comme client » à la stratégie produit B2B : API complète, serveur MCP, prix publics, limites d'appel dimensionnées pour des agents, inscription sans appel commercial.
  - Faire de la note d'aptitude aux agents un indicateur porté par le produit, avec un test régulier : un agent essaie d'acheter et de configurer le produit sans aide, et on corrige le premier blocage.
  - Revoir les limites d'API et les conditions de renouvellement : elles deviennent un motif de départ quand le client automatise.
- **Fiabilité** : SaaStr a construit 10K et sa grille, ce qu'il reconnaît, et promeut Ask10K ; la méthode de notation n'est pas publiée en détail, l'explication des écarts est une opinion non testée ; les chiffres de corrélation sont propriétaires et non vérifiables.
- **Maturité** : Signal faible : l'achat de logiciels par des agents est une pratique revendiquée par un acteur atypique, pas encore observée à grande échelle.
- **Réutilisation** : matière directe pour le thème « l'agent comme produit » (l'agent comme acheteur et utilisateur) ; post LinkedIn « être premier dans ChatGPT ne vous fait pas acheter par un agent » ; présentation client éditeurs SaaS sur l'achetabilité par les agents.
