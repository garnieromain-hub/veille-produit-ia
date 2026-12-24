# OpenAI Best Practices for Persistent Mode, Skydive and Dots

**Référence** : Richard MacManus, Latent Space, 23 décembre 2026, article (entretien avec un responsable d'OpenAI et bonnes pratiques), https://latent.space/p/openai-agentic-modes/

**Axe** : IA appliquée au produit

> **Source éditeur** : l'essentiel du contenu vient de Vaibhav Srivastav, responsable de l'expérience développeur et de la communauté EMEA chez OpenAI, qui décrit les produits de son employeur. L'article contient aussi un encart sponsorisé (Union.ai). Par ailleurs, cette fiche a été rédigée par un modèle Claude ; Claude Duet (Anthropic) est cité comme concurrent.

## 1. L'idée clé
OpenAI a ajouté en décembre trois façons de travailler avec des agents : le mode persistant pour les tâches de plusieurs heures, Skydive pour piloter l'ordinateur à la voix en temps réel, et les dots comme assistants personnels. Le mode persistant sera l'une des grandes tendances d'ingénierie de 2027, à condition de définir avant de lancer la tâche ce qu'est un bon résultat.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [GPT-6.3 Astra et les coûts d'inférence](2026-12-14-lmi-gpt-6-3-astra-couts-inference.md) (l'annonce du modèle), la fiche [Skydive chez IT for Business](2026-12-16-itforbusiness-openai-skydive-computer-use.md) (l'annonce de Skydive), la fiche [Muse contre Dots](2026-12-15-jdn-polge-muse-vs-dots-match-agents.md) (test grand public des dots) et la fiche [Mollick, machines construites en dormant](2026-12-23-mollick-machines-construites-en-dormant.md) (projets complets menés en une nuit).
- **Le mode persistant remplace le « goal mode »** : selon Srivastav, le goal mode était un pis-aller qui perdait le contexte entre les tours ; le mode persistant fait de toute la tâche un seul long tour, disponible aussi dans la Responses API. Les fiches précédentes décrivaient les modèles, pas ce mode d'exécution.
- **Définir le bon résultat avant de lancer** : pour les tâches longues (migrations, montées de version, audits de sécurité), il faut des critères précis fixés à l'avance (par exemple les secondes gagnées au démarrage), des consignes dans un fichier AGENTS.md et un accès aux discussions Slack, GitHub et Linear. C'est une discipline d'evals appliquée à l'exécution, pas seulement au choix du modèle.
- **Un cas interne chiffré** : le mode persistant a supprimé 20 000 à 30 000 lignes d'abstractions dans la documentation développeur d'OpenAI en réutilisant des composants.
- **Les dots dans le quotidien d'un ingénieur** : appel vocal de cinq minutes chaque matin sur les 12 à 24 dernières heures (PR fusionnées, Slack, e-mails), brouillons de réponses, créneaux de 15 minutes bloqués dans l'agenda, surveillance de la CI avec correction automatique. Le test du JDN portait sur des tâches grand public ; ici, c'est un usage professionnel continu.
- **Skydive mieux cadré** : surtout utile pour orchestrer des workflows et faire de la recette sur plusieurs versions d'une application, ou tester un design selon plusieurs profils d'utilisateurs ; freins nommés : confidentialité (flux du bureau en direct) et coût (très gourmand en tokens). L'auteur le juge le moins mûr des trois.

## 3. Résumé
L'article situe le mois de décembre : sortie de GPT-6.3 Astra avec le mode persistant, arrivée de Skydive, diffusion des dots. Après un encart sponsorisé, il détaille le mode persistant : une seule tâche exécutée pendant des heures, le modèle raisonnant sur ses progrès. Srivastav l'oppose au goal mode, qui perdait le contexte entre les tours, et le recommande pour les travaux routiniers (migration de code, montée de version, audit de sécurité), avec l'exemple des 20 000 à 30 000 lignes supprimées dans la documentation d'OpenAI. Pour tester une tâche longue, il faut définir le bon résultat avant de commencer : facile pour une tâche visuelle, beaucoup moins pour un refactoring, qui exige des métriques précises ; s'y ajoutent un fichier AGENTS.md de consignes et de garde-fous et l'accès au contexte (Slack, GitHub, Linear). Skydive est ensuite présenté comme une version dix fois plus rapide de Computer Use, pensée pour la voix, sur le modèle GPT-6.1 Terra, avec une disponibilité plus limitée au Royaume-Uni et en Europe ; les ingénieurs s'en servent pour orchestrer et tester, avec deux limites, confidentialité et coût. Vient la partie sur les dots, présentée dans la tendance 2026 des agents personnels (Claude Duet, Grok Bot, dots) : Srivastav décrit sa routine avec « Max », de l'appel matinal à la surveillance de la CI. La conclusion récapitule les trois modes : le mode persistant est la tendance probable de 2027, Skydive le moins mûr, et la voix associée au pilotage rapide de l'ordinateur pourrait banaliser le travail synchrone avec un agent, si le coût baisse et que les craintes sur la confidentialité s'apaisent.

## 4. Citations et noms
**Citations** : rien de notable (pas de phrase courte et réutilisable mise en avant ; les propos de Srivastav sont surtout paraphrasés par l'auteur).

**Noms cités** :
- *Richard MacManus* : auteur, éditorialiste à Latent Space.
- *Vaibhav « VB » Srivastav* : responsable de l'expérience développeur et de la communauté EMEA chez OpenAI, source principale des bonnes pratiques.
- *OpenAI (GPT-6.3 Astra, GPT-6.1 Terra, Responses API, Skydive, dots)* : éditeur des trois modes décrits.
- *Sam Altman* : PDG d'OpenAI, cité via un message intégré sur X.
- *AGENTS.md* : fichier de consignes et de garde-fous pour les agents, recommandé pour les tâches longues.
- *Slack, GitHub, Linear* : outils dont les discussions doivent être accessibles à l'agent.
- *Claude Duet (Anthropic), Grok Bot (SpaceXAI)* : agents personnels concurrents des dots.
- *Union.ai* : sponsor de l'article (infrastructure IA souveraine).

## 5. Mots-clés
agents IA, agents de code, evals, harnais agentique, autonomie des agents, confidentialité

## Lecture CPO
- **Implications** :
  - Avant de confier une tâche de plusieurs heures à un agent (migration, montée de version, audit), écrire les critères d'acceptation chiffrés : c'est le travail du PM ou du tech lead, et la condition pour que le mode persistant serve à quelque chose.
  - Outiller le contexte : un fichier AGENTS.md maintenu par l'équipe et un accès maîtrisé aux discussions (Slack, GitHub, Linear) deviennent des actifs de l'équipe, à gouverner comme du code.
  - Skydive pour la recette multi-profils est une piste de prototypage et de test pour les équipes produit, mais à cadrer côté confidentialité (flux d'écran) et budget (consommation de tokens).
  - Les dots en assistant d'ingénieur posent la question de la délégation : quelles réponses un agent peut-il préparer, et lesquelles envoyer sans relecture.
- **Fiabilité** : source éditeur, présentée par un média spécialisé mais avec un encart sponsorisé ; les bonnes pratiques viennent d'un employé d'OpenAI qui décrit son propre usage. Le seul chiffre (20 000 à 30 000 lignes supprimées) est un cas interne non vérifiable. Pas de mesure de coût ni de taux d'échec.
- **Maturité** : Tendance émergente : les agents qui tiennent une tâche de plusieurs heures sortent de la démonstration chez les éditeurs, mais les retours viennent encore de l'éditeur lui-même.
- **Réutilisation** : thème « l'agent comme produit » (critères d'acceptation et contexte comme conditions de la délégation longue) ; article OCTO sur le rôle du PM face aux agents de longue durée ; post LinkedIn « définir le bon résultat avant de lancer l'agent ».
