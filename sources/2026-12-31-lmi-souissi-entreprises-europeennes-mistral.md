# Des entreprises européennes misent sur Mistral pour réduire leur dépendance à l'IA américaine

**Référence** : Mohamed Ali Souissi, Le Monde Informatique, 30 décembre 2026, article (reprise d'une enquête de Business Insider publiée le 29 décembre 2026, six entreprises interrogées), https://www.lemondeinformatique.fr/it-direction/des-entreprises-europeennes-misent-sur-mistral-pour-reduire-leur-dependance-a-l-ia-americaine

**Axe** : Portefeuille numérique (Transformation des entreprises)

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude ; la suspension de modèles d'Anthropic est l'élément déclencheur de l'article.

## 1. L'idée clé
Depuis la suspension temporaire de deux modèles d'Anthropic en juin, des PME et ETI européennes traitent la dépendance aux fournisseurs d'IA américains comme un risque opérationnel. Elles ne basculent pas tout vers Mistral : elles découpent leurs usages tâche par tâche et confient les tâches simples (extraction, OCR, synthèse) à des modèles européens ou ouverts, en gardant les modèles américains pour le développement et les tâches exigeantes.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Banque des Territoires et ses assistants sur Mistral](2026-11-27-itsocial-banque-territoires-assistants-mistral.md) et la fiche [Crédit Agricole et Mistral](2026-12-05-itforbusiness-credit-agricole-gajda-mistral.md) (grands comptes français), la fiche [modèles à poids ouverts](2026-12-25-cio-gross-modeles-open-weight.md) (« vous devenez le fournisseur ») et le discours dominant, qui pose la souveraineté comme un choix de principe à l'échelle de l'entreprise.
- **Un incident qui rend le risque concret** : l'interdiction par Washington, le 12 juin, de l'accès des ressortissants étrangers à Claude Fable 5 et Mythos 5 a conduit Anthropic à suspendre les deux modèles pour tous ses clients jusqu'au 30 juin. Les fiches sur la souveraineté raisonnaient sur l'extraterritorialité juridique ; ici, une coupure a eu lieu.
- **Un portefeuille de modèles géré tâche par tâche** : Qualy sépare collecte et traitement pour déplacer seulement les tâches simples, DigiQuip remplace OpenAI par Mistral pour l'image et par Linkup pour la recherche web, Klarx ne bascule que l'extraction de factures. La souveraineté devient une décision d'architecture, pas un changement global de fournisseur.
- **Des PME et ETI hors de France** : entreprises norvégienne, suédoise, allemande et autres. Les fiches précédentes portaient surtout sur de grands comptes français.
- **Le double standard développement / produit** : DigiQuip et Factor10 réservent Mistral aux fonctions destinées aux clients, mais leurs développeurs gardent Claude, Codex, Copilot ou Cursor. La souveraineté s'arrête souvent aux outils internes.
- **Des modèles chinois ouverts dans la boucle** : Radyant et BaseFortify utilisent GLM-5.3, hébergé en Europe (dont sur Scaleway), pour les tâches exigeantes. Réduire la dépendance américaine ne veut pas dire n'utiliser que des modèles européens.

## 3. Résumé
L'article s'appuie sur une enquête de Business Insider auprès de six entreprises. Il part de Qualy (paiements dans l'enseignement international), qui utilisait Gemini pour la recherche web et l'extraction : ses développeurs ont séparé la collecte des données de leur traitement pour confier à Mistral des tâches simples, auparavant traitées par OpenAI et Qwen ; son dirigeant classe désormais la dépendance aux fournisseurs américains parmi les risques opérationnels. Le contexte : le 12 juin, Washington interdit l'accès des ressortissants étrangers à Claude Fable 5 et Mythos 5 ; Anthropic suspend les deux modèles pour tous ses clients, rétablit Mythos 5 pour certaines organisations américaines le 26 juin, et les restrictions sont levées le 30 juin (Fable 5 de nouveau accessible partout le 1er juillet). Radyant, non concernée par la suspension (elle utilisait Claude Haiku), passe tout de même à Mistral Small 4 et confie les tâches exigeantes à GLM-5.3 via des hébergeurs européens. DigiQuip (Norvège) migre depuis le 28 février : Mistral pour l'image, le texte, la voix et l'OCR, Linkup pour la recherche web, mais ses développeurs restent sur Cursor et les modèles d'Anthropic. Factor10 (Suède) a quitté OpenAI Team il y a environ deux ans et n'utilise que Mistral pour les fonctions client, Mistral ne représentant que 10 à 15 % de ses travaux de programmation. Klarx (Allemagne) n'a basculé que l'extraction de factures, sans chiffres de précision ni de coût ; l'origine européenne n'a pas été décisive. L'article rappelle la tarification de Scaleway (au token en serverless, à la ressource provisionnée en inférence dédiée) et termine par BaseFortify, qui mutualise avec d'autres entreprises locales l'hébergement de modèles ouverts (GLM-5.3 sur Scaleway) : l'enjeu dépasse la dépendance et touche à la maîtrise des infrastructures et des données.

## 4. Citations et noms
**Citations** :
- « La dépendance aux fournisseurs américains figure désormais parmi les risques opérationnels de Qualy » (Raphael Arias, dirigeant de Qualy, propos rapportés)

**Noms cités** :
- *Business Insider* : auteur de l'enquête d'origine (29 décembre 2026).
- *Anthropic, Claude Fable 5, Mythos 5, Claude Haiku* : modèles suspendus en juin (Haiku non concerné), élément déclencheur.
- *Programme Glasswing* : programme de partenaires d'Anthropic qui avait seul accès à Mythos 5.
- *Mistral (Mistral Small 4)* : fournisseur européen choisi pour les tâches simples.
- *Qualy, Raphael Arias* : séparation collecte / traitement, dépendance classée en risque opérationnel.
- *Radyant, Niklas Buschner* : bascule préventive vers Mistral Small 4 et GLM-5.3.
- *DigiQuip* : éditeur norvégien, migration vers Mistral et Linkup.
- *Linkup* : moteur de recherche web français pour agents, remplaçant d'OpenAI chez DigiQuip.
- *Factor10, Daniel Raneland* : cabinet suédois, Mistral exclusif pour les fonctions client.
- *Klarx, Mathias Michel* : bascule limitée à l'extraction de documents.
- *Scaleway* : hébergeur européen, exemple de tarification serverless ou dédiée.
- *BaseFortify, James Piggott* : mutualisation de l'hébergement de modèles ouverts.
- *GLM-5.3* : modèle chinois à poids ouverts hébergé en Europe.
- *OpenAI, Gemini, Qwen, Cursor, Codex, Copilot* : fournisseurs et outils remplacés ou conservés.

## 5. Mots-clés
souveraineté, dépendance fournisseur, multi-modèles, modèles ouverts, gestion des risques, retour d'expérience

## Lecture CPO
- **Implications** :
  - Traiter les modèles d'IA comme un portefeuille de fournisseurs : cartographier les usages tâche par tâche et identifier lesquels peuvent passer sur un modèle alternatif sans perte de qualité.
  - Concevoir les produits IA pour la substituabilité (séparer collecte et traitement, abstraire l'appel au modèle) : c'est ce qui a permis aux entreprises citées de basculer vite.
  - Ajouter la coupure d'un fournisseur de modèle au plan de continuité et au registre des risques, avec un précédent daté (12-30 juin 2026).
  - Assumer explicitement le double standard entre outils de développement et fonctions client, plutôt que de le découvrir lors d'un audit.
- **Fiabilité** : reprise d'une enquête de Business Insider fondée sur des témoignages de six entreprises volontaires, sans données de qualité ni de coût (le média le note pour Klarx) ; échantillon de petites structures, non représentatif.
- **Maturité** : Tendance émergente : plusieurs entreprises de pays différents agissent après un incident réel, mais les bascules restent partielles et peu mesurées.
- **Réutilisation** : présentation client DSI sur la gestion d'un portefeuille de modèles et la réversibilité ; post LinkedIn « la souveraineté se décide tâche par tâche » ; exemple concret pour une table ronde sur la dépendance aux fournisseurs d'IA.
