# Copilot Code : Microsoft souhaite que les utilisateurs créent leurs propres applications

**Référence** : Vincent Hermann, Next, 8 décembre 2026, article d'actualité, https://next.ink/272787/copilot-code-microsoft-souhaite-que-les-utilisateurs-creent-leurs-propres-applications/

**Axe** : IA appliquée au produit (Portefeuille numérique)

## 1. L'idée clé
Microsoft ouvre au grand public, en préversion, Copilot Code, un outil intégré à Copilot qui crée des applications en langage naturel à partir de documents Office. Pour l'auteur, Microsoft prend acte de la montée des solutions faites soi-même, mais joue un jeu dangereux : ces applications peuvent concurrencer ses propres logiciels et multiplier le code mal sécurisé écrit par des non-spécialistes.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Claude transforme les artefacts en applications](2026-11-27-next-claude-artefacts-applications.md) (même auteur, Anthropic sur le même terrain deux semaines plus tôt) et la fiche [Colisto sur le build vs buy](2026-11-23-cio-colisto-build-versus-buy-ia.md) (l'IA rebat l'équation construire ou acheter côté DSI).
- **Le point de départ est le document, pas le prompt** : Word, PDF, Excel, CSV ou images servent de base à l'application. Microsoft branche le vibe coding sur le patrimoine bureautique, ce qu'Anthropic ne fait pas.
- **Trois modes de contrôle** : Interactive par défaut, Plan (validation avant toute modification), Automatic (moins d'interruptions, approbations conservées), plus un bac à sable désactivable mais déconseillé. Le niveau d'autonomie devient un réglage utilisateur.
- **Microsoft revend les modèles concurrents** : choix entre modèles Microsoft, OpenAI et Anthropic, tout facturé par Microsoft en crédits partagés avec Cowork, avec plafond hebdomadaire. L'abonnement Microsoft 365 devient le guichet unique.
- **Une passerelle vers l'ingénierie** : connexion à GitHub (dépôts, branches, commits, demandes de fusion), ce qui ouvre un chemin du prototype métier vers une équipe de développement.

## 3. Résumé
Microsoft constate qu'un nombre croissant de personnes utilisent l'IA générative pour se construire des solutions personnalisées. Copilot Code, réservé aux entreprises depuis septembre, s'ouvre au grand public via le programme Windows Insider. Il crée des applications simples (suivi de lecture, tableau de bord de dépenses, site d'événement, script de tri de fichiers), éventuellement à partir de documents joints ou d'un dossier. Trois modes encadrent l'autonomie (Interactive, Plan, Automatic) ; le modèle se choisit entre Microsoft, OpenAI et Anthropic ; GitHub peut être connecté. Côté sécurité : projets enregistrés en local et exportables, accès à internet sur autorisation, validation requise pour exécuter des commandes ou supprimer des fichiers, bac à sable activé par défaut ; Microsoft prévient que le code peut contenir des erreurs. Conditions : États-Unis et Canada, dernière préversion de Windows, compte personnel et abonnement Microsoft 365 Premium ou Pro ; crédits inclus partagés avec Cowork, crédits supplémentaires au prix inconnu. Limites : aperçu en direct partiel, pas de reprise des conversations dans Chat ou Cowork, pas de partage simplifié, pas de modèle local. L'auteur replace l'outil face à Codex et Claude Code, rappelle la fonction d'Anthropic qui transforme des artefacts en applications, et conclut sur le double risque : cannibaliser les logiciels de Microsoft et multiplier les applications mal sécurisées.

## 4. Citations et noms
**Citations** :
- « Microsoft a bien remarqué qu'un nombre croissant de personnes se servaient des IA génératives pour construire des solutions personnalisées », Vincent Hermann
- « Microsoft se retrouve à jouer un jeu dangereux », Vincent Hermann

**Noms cités** :
- *Microsoft, Copilot Code* : éditeur et outil de création d'applications en langage naturel.
- *Copilot Cowork* : agent de Microsoft qui partage la même enveloppe de crédits.
- *Windows Insider* : programme de préversion par lequel l'outil s'ouvre au grand public.
- *OpenAI (Codex), Anthropic (Claude Code)* : fournisseurs de modèles intégrés et concurrents directs.
- *GitHub* : plateforme de code connectable à Copilot Code.

## 5. Mots-clés
vibe coding, citizen developer, outils internes, sécurité, dépendance fournisseur, build vs buy

## Lecture CPO
- **Implications** :
  - Les métiers pourront bientôt fabriquer des applications à partir de leurs fichiers Excel sans sortir de Microsoft 365 : la DSI doit décider où ces applications vivent, qui les maintient et quand elles entrent dans le parc applicatif.
  - Le mode « Plan » et la connexion GitHub offrent un point d'appui pour une règle de passage prototype métier vers produit maintenu.
  - La facturation en crédits partagés avec Cowork rend le coût de ces usages peu lisible : à suivre dans le FinOps de l'IA.
  - Pour les éditeurs de petits outils SaaS, la menace vient désormais de la suite bureautique elle-même.
- **Fiabilité** : média tech indépendant, à partir du billet Windows Insider de Microsoft, avec regard critique ; préversion grand public limitée à l'Amérique du Nord, aucune donnée d'usage.
- **Maturité** : Tendance émergente : après Anthropic, Microsoft industrialise la création d'applications par les utilisateurs, avec une base installée sans équivalent.
- **Réutilisation** : article OCTO sur la gouvernance des applications faites par les métiers (avec les fiches Claude artefacts et Fandre) ; table ronde DSI sur le build vs buy ; post LinkedIn « Excel devient une usine à applications ».
