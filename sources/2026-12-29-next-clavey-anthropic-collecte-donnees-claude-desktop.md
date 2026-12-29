# Anthropic collectait des données de configuration de certains ordinateurs via Claude

**Référence** : Martin Clavey, Next, 28 décembre 2026, article, https://next.ink/275768/anthropic-collectait-des-donnees-de-configuration-de-certains-ordinateurs-via-claude/

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
L'application Claude Desktop pour Windows et macOS a embarqué, sur plusieurs versions, un module chiffré capable de dresser un rapport détaillé de la configuration de la machine. Anthropic l'a présenté comme un test contre les fermes de comptes et l'a retiré, mais l'épisode montre qu'un client IA installé sur les postes peut collecter bien plus que des conversations.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [OpenRouter écarte trois fournisseurs après des vols de conversations d'IA](2026-11-24-solutions-numeriques-openrouter-vols-conversations.md) (risque sur les données échangées avec les modèles) et le discours dominant sur la confidentialité de l'IA, centré sur l'usage des prompts et des conversations pour l'entraînement.
- **Le risque se déplace du contenu vers le poste de travail** : le module ne lisait pas les conversations selon Anthropic, mais inventoriait matériel, modules chargés (Frida, MinHook, Sandboxie, Proxifier), proxy, fichier hosts, TPM, Secure Boot, ports ouverts, sessions et noms d'utilisateur : 153 requêtes et un rapport de 136 champs sous Windows.
- **Une découverte par rétro-ingénierie, pas par la documentation** : c'est un développeur tiers (WJZ-P, projet LiteLoaderCC) qui a trouvé le binaire chiffré umber-finch.bin, déchiffré via une clé temporaire récupérée sur un serveur, absent de la version Linux.
- **La lutte anti-fraude comme justification** : la collecte visait, selon Anthropic, la détection des fermes de comptes et de la revente d'accès, ce qui pose la question de l'arbitrage entre protection du modèle économique de l'éditeur et confidentialité du poste client.

## 3. Résumé
Le développeur chinois WJZ-P inspecte les paquets Windows et macOS de Claude Desktop publiés sur GitHub et y trouve un fichier chiffré contenant un binaire, umber-finch.bin, absent de la version Linux ; il documente ses constats dans LiteLoaderCC, son framework de plugins pour Claude Desktop. D'après lui, le module récupère une clé temporaire sur un serveur pour déchiffrer un programme WebAssembly local, qui lance 153 requêtes sous Windows et produit un rapport de 136 champs : matériel, modules d'instrumentation ou de contournement chargés, proxy, fichier hosts, TPM, Secure Boot, ports d'écoute, sessions, noms d'utilisateur. Il identifie cinq voies de remontée : statistiques d'usage, performances des pages, lignes d'erreur anonymisées, erreurs et dumps mémoire Sentry (un instantané non expurgé peut être joint), vérification de l'appareil. Les versions concernées vont de 19.39161.4 à 20.3155.1. Côté Anthropic, Addy Osmani, présenté par Next comme employé de l'entreprise, reconnaît implicitement le module sur X : un test pour repérer les fermes de comptes et la revente d'accès, sans lecture des conversations, désormais désactivé, avec plus d'informations promises s'il est retenu. WJZ-P confirme que la version 20.3155.2 ne contient plus le module, sous Windows comme sous macOS, mais prévient qu'il pourrait revenir sous une autre forme. Des utilisateurs appellent à saisir la FTC et les autorités européennes au titre du RGPD.

## 4. Citations et noms
**Citations** : rien de notable (l'article rapporte les propos sans citation directe exploitable).

**Noms cités** :
- *Martin Clavey* : auteur, journaliste à Next.
- *WJZ-P* : développeur chinois (pseudonyme), auteur de la découverte et du projet LiteLoaderCC.
- *LiteLoaderCC* : framework open source de plugins pour Claude Desktop, où l'analyse est publiée.
- *Anthropic* : éditeur de Claude Desktop, auteur du module.
- *Addy Osmani* : présenté par Next comme employé et développeur d'Anthropic, auteur de la réponse sur X.
- *Sentry* : service de suivi d'erreurs, l'une des cinq voies de remontée identifiées.
- *FTC, RGPD* : régulateur américain et règlement européen invoqués par les utilisateurs.

## 5. Mots-clés
gouvernance des données, sécurité des agents, télémétrie, poste de travail, confiance

## Lecture CPO
- **Implications** :
  - Ajouter les clients IA de bureau (Claude Desktop, équivalents) au périmètre des revues sécurité et achats : télémétrie, voies de remontée, possibilité de la désactiver, contractualisation.
  - Pour un éditeur de produit IA, documenter publiquement toute collecte anti-fraude : une découverte par rétro-ingénierie coûte plus en confiance que la transparence en amont.
  - Inscrire dans les grilles de choix d'outils IA un critère de transparence sur la télémétrie, à côté de l'usage des données pour l'entraînement.
- **Fiabilité** : média indépendant à abonnement, article en accès libre. Les détails techniques viennent d'un seul développeur tiers, non vérifiés de façon indépendante par Next ; la réponse d'Anthropic passe par un message sur X, pas par un communiqué officiel. Conflit d'intérêts à signaler : Anthropic, éditeur de Claude qui rédige cette fiche, est le sujet de l'article.
- **Maturité** : Signal faible : incident isolé, sans suite réglementaire connue à ce stade, mais révélateur d'un angle mort des politiques d'usage de l'IA.
- **Réutilisation** : présentation client sur la gouvernance des outils IA sur les postes (au-delà des prompts) ; table ronde sur la confiance dans les éditeurs d'IA ; post LinkedIn sur la télémétrie anti-fraude.
