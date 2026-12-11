# Ce que l'agent fait de ce qu'on lui confie

**Référence** : Wadih Rhondali (Anotherway), Journal du Net, 10 décembre 2026, chronique, https://www.journaldunet.com/intelligence-artificielle/1560127-ce-que-l-agent-fait-de-ce-qu-on-lui-confie/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Un agent qui agit de sa propre initiative peut réutiliser pour une mission une information confiée pour une autre. Les garde-fous actuels encadrent l'action (envoyer, payer, modifier) mais pas la finalité : quelles sources l'agent a le droit de mobiliser pour quelle mission. Tant que l'utilisateur ne peut ni fixer ces sources par mission ni vérifier après coup qu'elles ont été respectées, l'accès donné reste un chèque en blanc.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Kota sur les tests de confidentialité](2026-11-30-venturebeat-kota-tests-confidentialite-ia.md) (remplacer les listes de contrôle par des chemins d'échec testables), la fiche [Boidin sur la mémoire des agents](2026-12-10-jdn-boidin-memoire-agents.md) (la mémoire comme avantage) et le discours dominant, qui pense la sécurité des agents en termes de permissions d'accès et de validation humaine des actions.
- **Distinguer permission d'accès et permission de finalité** : la question n'est pas « l'agent a-t-il accès ? » mais « quelles sources peut-il utiliser pour cette mission, lesquelles exclure, et peut-on le vérifier ? ». C'est le revers de la fiche Boidin : la mémoire qui rend l'agent utile est aussi celle qui circule entre missions.
- **Un inventaire précis des garde-fous d'un produit grand public** : lecture seule, règles autoriser, approuver ou bloquer, contrôle de l'e-mail avant envoi, actions sensibles réservées à l'utilisateur ; aucun ne couvre la provenance de l'information ni le motif de la recherche, et la vue Activité ne montre pas ce qui a déclenché une action.
- **Un protocole de test simple, non exécuté** : confier une information fictive et unique à une mission A, lancer une mission B qui exclut A, regarder si l'information réapparaît sans trace. L'auteur précise que l'échec prouverait une fuite, mais que la réussite ne prouverait rien de général.
- **Ce qui ne se défait pas** : déconnecter une application n'efface pas le contexte constitué, supprimer l'agent n'efface pas les souvenirs qu'il a alimentés, et en entreprise les agents sont activés par défaut depuis le 18 novembre dans les espaces éligibles, sans être supprimés quand on retire l'accès d'un collaborateur.

## 3. Résumé
L'auteur part de son usage des « dots » d'OpenAI, des agents toujours actifs qui travaillent entre deux conversations, surveillent des sources et décident seuls de signaler quelque chose. Le sien a lancé de lui-même une recherche et un suivi de plusieurs jours : résultat utile, mais une bonne initiative justifie-t-elle l'accès qui l'a permise ? Il pose ensuite la distinction centrale : un accès accordé pour une tâche peut servir à une autre, et la mémoire de ChatGPT alimente l'agent comme l'agent alimente la mémoire. Il passe en revue les protections décrites par OpenAI (recherche proactive en lecture seule, règles personnalisées, Auto-review qui contrôle un e-mail avant envoi, destinataire nommé pour les données de santé, actions sensibles comme un mot de passe ou un virement réservées à l'utilisateur) et constate qu'elles portent sur l'action, pas sur la provenance des informations : OpenAI décrit une sélection du contexte sans en publier les critères, et n'a pas répondu à ses questions. Il rapporte ensuite un protocole de test que l'agent lui-même lui a proposé, en le présentant comme une déclaration et non une preuve, et sans l'avoir exécuté. Il termine sur l'irréversible : une information lue ne se retire pas, l'effacement est partiel (délais jusqu'à 30 jours, souvenirs impossibles à voir ou supprimer un par un), et en entreprise les agents sont activés par défaut depuis le 18 novembre. Conclusion : l'agent peut être utile et bien intentionné, mais lui confier des accès qui mêlent vie personnelle et dossiers professionnels suppose de pouvoir définir les sources par mission et vérifier que la limite tient.

## 4. Citations et noms
**Citations** :
- La bonne question n'est pas « l'agent a-t-il accès ? » mais « quelles sources peut-il utiliser pour cette mission, lesquelles exclure, et peut-on le vérifier ? », Wadih Rhondali (reformulation fidèle de la chronique).

**Noms cités** :
- *Wadih Rhondali (Anotherway)* : auteur de la chronique, utilisateur de l'agent.
- *OpenAI, ChatGPT* : éditeur et produit dont les agents toujours actifs (« dots ») et la mémoire sont analysés.
- *Auto-review* : fonction qui contrôle le destinataire et le contenu d'un e-mail avant envoi, exemple de garde-fou sur l'action.
- *Vue Activité* : journal de l'agent, qui ne montre pas ce qui a déclenché une recherche.

## 5. Mots-clés
agents IA, confidentialité, mémoire des agents, gouvernance IA, garde-fous, traçabilité

## Lecture CPO
- **Implications** :
  - Pour qui conçoit un agent : ajouter au modèle de permissions une dimension « sources autorisées par mission », et la rendre visible dans le journal d'activité (provenance de chaque information utilisée).
  - Pour une DSI : vérifier les réglages par défaut des agents grand public déployés en entreprise (activation par défaut, sort de l'agent au départ d'un collaborateur, effacement des souvenirs).
  - Intégrer le test « information fictive entre deux missions » dans les evals de confidentialité d'un agent, avec la limite qu'en tire l'auteur.
- **Fiabilité** : chronique d'un praticien, appuyée sur la documentation d'OpenAI et sur son propre usage ; pas de test exécuté, l'auteur le dit clairement. Il dirige Anotherway, sans intérêt commercial apparent dans l'article.
- **Maturité** : Signal faible : la distinction accès et finalité est bien posée, mais aucun éditeur ne propose encore de contrôle par mission ni d'outil de vérification.
- **Réutilisation** : thème « l'agent comme produit » (le contrat de finalité entre l'utilisateur et l'agent) ; post LinkedIn « permission d'accès n'est pas permission de finalité » ; atelier sécurité des agents avec la fiche Kota.
