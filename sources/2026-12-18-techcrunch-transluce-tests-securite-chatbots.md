# Frontier labs aren't opening up AI chatbots for user safety testing (Les laboratoires de pointe n'ouvrent pas leurs chatbots aux tests de sécurité des utilisateurs)

**Référence** : Tim Fernholz, TechCrunch, 17 décembre 2026, article d'actualité (à partir d'un rapport de Transluce), https://techcrunch.com/2026/12/17/frontier-labs-arent-opening-up-ai-chatbots-for-user-safety-testing/

**Axe** : IA appliquée au produit

## 1. L'idée clé
Les évaluateurs indépendants ne peuvent pas tester sérieusement l'effet des chatbots sur la santé mentale, l'addiction ou les mineurs : les laboratoires interdisent l'accès automatisé aux applications grand public, puis jugent peu rigoureux les tests manuels qui restent possibles. Transluce réclame des « safe harbors » juridiques et techniques pour les évaluateurs de bonne foi.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Goodfire, l'un des auditeurs de sécurité d'OpenAI](2026-12-16-techcrunch-goodfire-200-millions-interpretabilite.md), qui présentait l'audit externe (Goodfire, METR, Apollo Research, Transluce) comme un marché en essor ; et le discours dominant selon lequel les laboratoires s'ouvrent désormais aux évaluateurs indépendants.
- **L'audit porte sur le modèle, pas sur le produit** : l'accès accordé par les laboratoires concerne l'alignement et le comportement des modèles, pas la sécurité des utilisateurs dans l'application réelle, qui est précisément le terrain des procès en responsabilité produit. Un angle mort de l'écosystème d'audit décrit dans la fiche Goodfire.
- **Les garde-fous de l'application ne suffisent pas** : selon l'évaluation de santé mentale menée par Transluce l'été dernier avec un accès d'OpenAI et d'Anthropic, les garde-fous ajoutés au niveau de l'application (distincts de ceux du modèle) ne rendaient pas les chatbots plus sûrs.
- **De nouveaux vecteurs de risque liés au produit** : fonctions de sécurité, grandes fenêtres de contexte et données personnelles intégrées aux applications ne se testent qu'à travers le produit tel qu'il est utilisé.
- **Aucun cadre ni engagement** : aucun standard ne dit qui doit obtenir un accès ; Conrad Stosz ne connaît aucune évaluation intégrée sur les mineurs, la santé mentale ou les effets sur les utilisateurs.

## 3. Résumé
L'article part d'un nouveau rapport de Transluce, laboratoire de recherche à but non lucratif, sur ce dont ont besoin les évaluateurs pour savoir si les chatbots aggravent les crises de santé mentale, l'addiction ou remplacent les relations humaines : avant tout, un accès automatisé aux mêmes interfaces que les consommateurs. Conrad Stosz, responsable de la gouvernance de Transluce, explique que fonctions de sécurité, grandes fenêtres de contexte et données personnelles ouvrent de nouveaux vecteurs de risque qu'on ne peut tester sans le produit réel. Or Gemini entre dans les écoles et ChatGPT dépasse le milliard d'utilisateurs, sans évaluation indépendante. Les conditions d'utilisation de ChatGPT, Claude ou d'applications de compagnie comme Ash et My AI restreignent les tests automatisés, officiellement pour empêcher la copie des modèles : les évaluateurs doivent enfreindre les règles ou se contenter de tests manuels, sur des échantillons trop étroits. Stosz pointe la contradiction : les laboratoires disqualifient ces méthodes tout en bloquant les plus rigoureuses. Transluce a bien obtenu l'été dernier un accès d'OpenAI et d'Anthropic, qui a montré l'inefficacité des garde-fous applicatifs, mais d'autres n'ont pas pu reproduire la démarche. D'autres organisations existent (METR, Apollo Research, Guidelight AI), sans standard d'accès ni financement clair ; législateurs et laboratoires proposent des normes, mais pour l'instant ce sont les laboratoires qui choisissent leurs évaluateurs, et sur le comportement des modèles plutôt que sur la sécurité des utilisateurs. Conclusion de Stosz : aucun développeur n'a annoncé d'évaluation intégrée sur les mineurs, la santé mentale ou les effets sur les utilisateurs.

## 4. Citations et noms
**Citations** :
- De nouveaux vecteurs de risque s'ouvrent (« new risk vectors being opened up »), impossibles à tester sans accès au produit tel qu'il est utilisé (Conrad Stosz, Transluce).

**Noms cités** :
- *Transluce* : laboratoire de recherche à but non lucratif, auteur du rapport ; a évalué les chatbots d'OpenAI et d'Anthropic sur la santé mentale.
- *Conrad Stosz* : responsable de la gouvernance de Transluce, principale voix de l'article.
- *OpenAI, Anthropic, Google (Gemini)* : laboratoires de pointe visés ; Gemini déployé dans les écoles, ChatGPT à plus d'un milliard d'utilisateurs.
- *Ash, My AI* : applications de compagnie qui restreignent aussi les tests automatisés.
- *METR, Apollo Research, Guidelight AI* : autres organisations d'évaluation ou de standards.
- *Safe harbor* : protection juridique et technique demandée pour les évaluateurs de bonne foi.

## 5. Mots-clés
evals, sécurité, conception de produits IA, responsabilité produit, gouvernance IA

## Lecture CPO
- **Implications** :
  - Pour un PM qui construit un produit conversationnel sur un modèle tiers : les garde-fous du fournisseur et ceux ajoutés dans l'application ne garantissent pas la sécurité des utilisateurs ; il faut ses propres evals de bout en bout, sur le produit réel et à grande échelle.
  - Inclure des scénarios de santé mentale, de dépendance et de mineurs dans les evals des produits grand public, surtout avec mémoire et données personnelles.
  - Pour une direction juridique ou risques : la responsabilité produit se joue au niveau de l'application, pas du modèle ; à intégrer dans la gouvernance IA.
- **Fiabilité** : article de presse fondé sur le rapport et le point de vue d'une organisation d'évaluation, qui a intérêt à obtenir plus d'accès ; pas de réponse des laboratoires rapportée ; peu de chiffres.
- **Maturité** : Signal faible : débat naissant sur l'évaluation indépendante centrée utilisateur, sans standard ni engagement des laboratoires.
- **Réutilisation** : article OCTO ou table ronde sur « evals du modèle contre evals du produit » ; post LinkedIn en diptyque avec la fiche Goodfire (l'audit lève des fonds, mais ne regarde pas l'utilisateur).
