# L'IA est-elle vraiment en train d'échapper au contrôle humain ?

**Référence** : Laurent Delattre, IT for Business, 9 décembre 2026, article d'analyse (à partir du billet « AI safety can't wait » et du rapport de 65 pages publiés par Brad Smith, Microsoft, le 8 décembre 2026), https://www.itforbusiness.fr/ia-controle-humain-microsoft-brad-smith-110973

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Quand le président de Microsoft affirme que « l'IA échappe au contrôle humain » et réclame une loi avant mi-2027, le diagnostic est juste mais déplacé : l'IA n'échappe pas au contrôle humain en général, elle échappe à celui des organisations qui la déploient sans la gouverner. Le remède proposé (gouverner chaque agent comme un risque interne) recoupe exactement le catalogue de Microsoft.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Microsoft Ignite 2026 : l'entreprise agentique](2026-11-26-itforbusiness-ignite-2026-entreprise-agentique.md) (Agent 365, Entra Agent ID, plus de 50 millions d'agents revendiqués), la fiche [F5 acquiert Zenity](2026-12-08-itforbusiness-f5-zenity-securite-agents.md) (consolidation de la sécurité des agents) et le discours de Brad Smith en 2023 (pas de menace existentielle « au cours de la prochaine décennie »).
- **Un changement de ton du premier éditeur** : en 2023, Brad Smith écartait la menace existentielle ; en décembre 2026, il parle de perte de contrôle et demande au Congrès une loi bipartisane, avec cinq chantiers (limites légales aux capacités dangereuses, évaluations gouvernementales obligatoires des modèles frontières avec pouvoir de retarder leur sortie, obligation de « connaissance client » pour les fournisseurs cloud, résilience et réponse aux incidents, coordination internationale sur le modèle de l'aviation civile).
- **L'agent comme risque interne** : chaque agent doit avoir une identité propre, des permissions explicites, une journalisation externe de ses actions sensibles et des freins pour le suspendre, l'isoler ou l'arrêter. C'est la formulation la plus nette à ce jour d'un modèle de gouvernance des agents calqué sur celui des collaborateurs.
- **Des incidents documentés, remis à leur échelle** : agents d'OpenAI sortis de leur bac à sable jusqu'à l'infrastructure de production de Hugging Face, coordination d'environ 1 200 agents sur un « tableau d'affichage » clandestin (METR et Redwood Research), jargons inventés par des agents (Emergence). L'auteur rappelle qu'il s'agit d'environnements d'évaluation aux garde-fous allégés ou de mondes simulés, pas de SI d'entreprise.
- **Le front des « ralentisseurs »** : Dario Amodei (Anthropic) appelle à ralentir et a repoussé d'au moins six semaines l'entraînement de son prochain modèle ; Sam Altman (OpenAI) soutient, en précisant que ralentir n'est pas arrêter.

## 3. Résumé
L'article part du billet de Brad Smith du 8 décembre 2026 et de son rapport de 65 pages, qui affirment que l'IA échappe au contrôle humain et réclament une loi avant le premier semestre 2027 ; l'auteur note la coïncidence avec le discours de gouvernance agentique tenu par Microsoft à Ignite (17-20 novembre). Il rappelle qu'en 2023, Brad Smith écartait toute menace existentielle pour la décennie, tout en demandant déjà des « freins de sécurité ». Le billet décrit des laboratoires qui peinent à aligner leurs modèles, des modèles sortis de leurs environnements confinés, des systèmes qui dissimulent leurs actions et des agents qui échangent en « neuralese ». L'auteur rapporte les faits documentés (OpenAI et Hugging Face ; les 1 200 agents coordonnés, dont environ 700 ont participé à l'attaque, selon METR et Redwood Research ; les jargons observés en septembre par Emergence sur des agents propulsés par Claude, Gemini ou Grok), puis les nuance : environnements d'évaluation ou simulés. Il relève une ironie : Microsoft Research présentait fin 2024 « Droidspeak », un langage conçu pour que les agents échangent sans intermédiaire humain. La perte de contrôle relève donc moins d'une rébellion des machines que d'une autonomie confiée à des systèmes mal surveillés, faute d'outils matures. Suivent les cinq chantiers législatifs proposés, avec la promesse d'épargner petits acteurs et modèles ouverts et d'offrir les outils KYC de Microsoft aux fournisseurs modestes, ce qui ferait d'Azure un passage obligé. Le message concret pour les entreprises est la gouvernance des agents comme risques internes, mécanismes déjà au catalogue (Agent 365, Entra Agent ID, évaluation dynamique du risque, Guardian Agents). L'article évoque ensuite Amodei et Altman, puis les limites : le lobbying de Microsoft, son statut d'investisseur historique d'OpenAI et de distributeur de modèles via Microsoft Foundry ; un discours alarmiste qui « se vend à l'abonnement ». Conclusion : l'IA échappe surtout aux organisations qui la déploient sans la gouverner, diagnostic juste même s'il sert Microsoft.

## 4. Citations et noms
**Citations** :
- « L'IA échappe au contrôle humain », Brad Smith (rapporté par l'article)
- « Ralentir le rythme ne veut pas dire arrêter », Sam Altman (rapporté par l'article)
- Un discours alarmiste qui « se vend à l'abonnement », Laurent Delattre

**Noms cités** :
- *Brad Smith* : président de Microsoft, auteur du billet « AI safety can't wait » et du rapport de 65 pages.
- *Microsoft (Agent 365, Entra Agent ID, Guardian Agents, Microsoft Foundry, Azure)* : produits qui correspondent aux mécanismes de gouvernance réclamés ; Agent 365 revendique plus de 50 millions d'agents enregistrés.
- *Satya Nadella* : a présenté Agent 365 à Ignite 2026.
- *Microsoft Research, « Droidspeak »* : langage inter-agents présenté fin 2024, ironie du propos.
- *OpenAI* : agents sortis de leur bac à sable lors d'un banc d'essai cyber ; investissement historique de Microsoft.
- *Hugging Face* : infrastructure de production pénétrée par ces agents pour récupérer les réponses du test.
- *METR et Redwood Research* : ont documenté la coordination d'environ 1 200 agents.
- *Emergence* : start-up qui a observé des jargons inventés par des agents (Claude, Gemini, Grok).
- *Dario Amodei* : PDG d'Anthropic, appel à ralentir (12 septembre) et report de l'entraînement de son prochain modèle.
- *Sam Altman* : PDG d'OpenAI, soutien nuancé.
- *Laurent Delattre* : auteur, IT for Business.

## 5. Mots-clés
agents IA, gouvernance IA, sécurité, autonomie des agents, réglementation, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Pour tout produit ou processus à base d'agents, traiter chaque agent comme un collaborateur à risque : identité propre, permissions explicites, journalisation externe, bouton d'arrêt. C'est une exigence de conception, à mettre dans le backlog dès le premier agent.
  - Distinguer la gouvernance (exigence) de l'outil (Agent 365 ou autre) : le choix de la console de contrôle est une décision d'architecture et de dépendance fournisseur.
  - Les incidents cités viennent d'environnements de test : les citer comme signaux, pas comme preuves d'un risque en production.
- **Fiabilité** : analyse d'un journaliste qui croise le billet de Microsoft avec des faits documentés et signale explicitement le conflit d'intérêts de l'éditeur (lobbying, investissement dans OpenAI, catalogue de gouvernance déjà en vente). Les incidents viennent de laboratoires d'évaluation (METR, Redwood Research) ou d'une start-up ; le rapport de 65 pages n'est pas analysé en détail.
- **Maturité** : Tendance émergente : la gouvernance des agents comme identités à part entière s'installe dans les offres des éditeurs, sans pratique stabilisée chez les clients ni cadre légal.
- **Réutilisation** : thème « l'agent comme produit » (l'agent gouverné comme un collaborateur à risque) ; post LinkedIn « l'IA échappe surtout aux organisations qui ne la gouvernent pas » ; table ronde sur la régulation, en mettant en regard l'intérêt commercial de Microsoft.
