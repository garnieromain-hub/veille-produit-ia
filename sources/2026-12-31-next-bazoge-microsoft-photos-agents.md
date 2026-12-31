# Microsoft raconte comment les agents IA ont réécrit l'interface de Photos

**Référence** : Mickael Bazoge, Next, 30 décembre 2026, article (compte rendu d'un post-mortem publié par Microsoft), https://next.ink/276049/microsoft-raconte-comment-les-agents-ia-ont-reecrit-linterface-de-photos/

**Axe** : IA appliquée au produit (Product management)

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude ; Claude Code et les modèles d'Anthropic font partie des outils utilisés par Microsoft.

## 1. L'idée clé
L'équipe de l'application Photos de Windows 11 a reconstruit son interface avec des agents IA, qui écrivent désormais l'essentiel du code, du ticket validé jusqu'à la soumission pour revue humaine. Le gain est réel, mais la limite n'est plus l'écriture : c'est la vitesse à laquelle on peut vérifier le code. Une bonne partie du travail des ingénieurs a donc consisté à construire des outils de contrôle.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [2026, l'année où les développeurs ont commencé à déléguer le code](2026-12-24-informatiquenews-derouet-developpeurs-deleguer-code.md) et la fiche [Cloudbees sur la livraison et les coûts](2026-11-27-lemagit-cloudbees-livraison-couts-ia.md) (la vérification devient le goulot), ainsi que la fiche [OpenAI, Performance Factory avec Codex](2026-11-20-openai-performance-factory-codex.md) (un produit construit par des agents chez un éditeur d'IA).
- **Un produit grand public d'un éditeur généraliste, pas d'un vendeur d'IA** : la preuve vient d'une application installée sur des centaines de millions de postes, avec un récit daté de fin 2024 à juin 2026.
- **Une chronologie de maturité utile pour les équipes produit** : en 2024, prototypes rapides mais production hors de portée ; en mars 2026, base de code refaite en une semaine de hackathon ; depuis juin, les agents prennent les tâches validées et vont jusqu'à la revue humaine.
- **Le harnais décrit concrètement** : base de connaissances pour les agents (consigne principale : privilégier la performance), skills pour lancer l'application, manipuler l'interface, faire des captures d'écran et lire la télémétrie, outil de mesure sur une photothèque de 47 000 images. La base de connaissances répond à un problème précis : les agents réintroduisaient des bugs déjà corrigés.
- **Le coût caché assumé** : bugs sérieux au début, rythme ralenti, fonctions retirées temporairement. Confirme le goulot de vérification déjà fiché, avec un exemple vécu plutôt qu'une étude.

## 3. Résumé
Mi-octobre, Microsoft présente la nouvelle application Photos de Windows 11 et publie un post-mortem sur le rôle des agents dans son développement. Fin 2024, l'équipe prototype une galerie en WebGL avec GitHub Copilot dans Visual Studio Code : un ingénieur doit guider l'agent pas à pas, les modèles peinent sur les tâches d'envergure, l'expérience est « à la fois magique et limitée » et la production semble hors de portée. Début 2026, des modèles plus performants changent la donne : en mars, lors d'un hackathon, l'équipe repart de zéro avec une application de bureau écrite par des agents dans Claude Code ; une version fonctionnelle existe en fin de semaine et devient la nouvelle base de code quelques jours plus tard. Cinq semaines après, le dépôt compte 1 021 commits, majoritairement d'agents. En mai, le projet passe sur GitHub Copilot avec des modèles d'Anthropic et d'OpenAI, en gardant l'infrastructure de données existante. L'équipe construit une base de connaissances pour les agents, des skills réutilisables et un outil de mesure des performances sur 47 000 photos locales ; un système d'agents, lui-même écrit par des agents, traite des centaines de tâches. Depuis juin, les agents prennent les tâches validées, planifient, codent, testent, répondent aux commentaires et soumettent à une validation humaine finale. Les difficultés sont réelles : vignettes qui ne chargent plus au défilement, ralentissement, fonctions retirées, bugs réintroduits. Microsoft conclut que la limite du code d'agent est la vitesse de vérification. Le journaliste parle d'un gain de temps appréciable, rappelle l'année passée à outiller le contrôle et cite Epic Games, qui confie aussi son lanceur à des agents.

## 4. Citations et noms
**Citations** :
- « La limite du code écrit par des agents, c'est la vitesse à laquelle on peut le vérifier » (Microsoft, post-mortem cité par Next)
- « Nous n'avions pas à choisir entre davantage de fonctionnalités et une application plus agréable à utiliser » (Microsoft)
- « À la fois magique et limité » (Microsoft, sur l'expérience des développeurs en 2024)

**Noms cités** :
- *Microsoft, application Photos de Windows 11* : produit reconstruit avec des agents, auteur du post-mortem.
- *GitHub Copilot, Visual Studio Code* : outils des premiers prototypes (2024) puis de la phase de production (mai 2026).
- *Claude Code (Anthropic)* : outil du hackathon de mars 2026 qui a produit la nouvelle base de code.
- *OpenAI* : fournisseur de modèles utilisés via Copilot.
- *Epic Games* : autre éditeur qui laisse des agents développer son lanceur de jeux.

## 5. Mots-clés
agents de code, vérification, harnais agentique, retour d'expérience, prototypage

## Lecture CPO
- **Implications** :
  - Quand l'écriture du code n'est plus le goulot, l'arbitrage « fonctionnalités contre qualité » se déplace : la capacité de vérification (tests, télémétrie, mesure de performance) devient la ressource à planifier dans la roadmap.
  - Prévoir dans le plan produit un temps d'outillage du contrôle et une baisse temporaire de qualité ou de périmètre lors d'une bascule vers des agents.
  - Formaliser la base de connaissances des agents et les règles de priorité (ici la performance) : c'est un artefact produit à part entière, que le PM doit relire.
  - Le flux « tâche validée, puis agent, puis revue humaine » redonne de l'importance à la qualité des tickets en amont.
- **Fiabilité** : récit de Microsoft sur son propre produit, éditeur de Copilot et intéressé à montrer son efficacité ; chiffres non vérifiables (1 021 commits) ; le journaliste reste mesuré et met en avant les difficultés.
- **Maturité** : Tendance émergente : des retours d'expérience d'éditeurs se multiplient, mais le flux complet par agents reste rare sur un produit grand public.
- **Réutilisation** : article OCTO sur le goulot de vérification et le rôle du PM quand le code ne coûte plus rien ; présentation client sur le harnais (base de connaissances, skills, mesure) ; exemple daté pour une table ronde sur les agents de code.
