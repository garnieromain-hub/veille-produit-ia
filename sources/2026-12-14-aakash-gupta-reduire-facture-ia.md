# The Ultimate Guide to Cutting Your AI Bill

**Référence** : Aakash Gupta, newsletter Product Growth (Substack), 12 décembre 2026, guide pratique sponsorisé par Google Antigravity (sponsor qui a rendu l'article gratuit ; les kits téléchargeables restent réservés aux abonnés payants), https://www.news.aakashg.com/p/how-to-cut-your-ai-bill

**Axe** : IA appliquée au produit (Investissement tech)

## 1. L'idée clé
Pour réduire sa facture d'IA sans perdre en qualité, il faut d'abord établir une base de qualité avec des evals, puis seulement baisser les coûts (« AI Hike »). Les deux leviers qui rapportent le plus sont le choix délibéré du modèle et de l'effort de raisonnement, et le fait d'éviter les sessions dont le cache a expiré ; les astuces à la mode (méthode Shunt de Spotify) pèsent beaucoup moins.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [OCTO, modèle et effort de raisonnement](2026-11-20-octo-boucard-effort-raisonnement-agents.md), la fiche [Uber et le budget IA des agents de code](2026-11-20-uber-budget-ia-reglages-agents-code.md) (réduction du contexte et du raisonnement), la fiche [Polge, quel modèle Claude pour quel usage](2026-11-27-jdn-polge-quel-modele-claude-usage.md) et la fiche [IT for Business sur l'étude des tokens agentiques](2026-12-14-itforbusiness-agents-ia-facture-tokens-etude.md) (le cache domine la facture).
- **Une mesure à l'échelle d'un individu PM** : sur 30 jours, environ 5 900 $ au tarif API pour un abonnement à 200 $, dont 87 % en écriture et lecture de cache et 13 % en sortie. Confirme, sur un usage réel de PM, le constat de l'étude arXiv.
- **Un chiffrage de l'effort maximal** : passer de l'effort medium à max apporte +0,41 point de qualité pour un prix 18 fois supérieur ; à qualité proche, GPT-6.1 Terra coûte environ 84 % de moins qu'Opus 5.5 sur ses tâches PM. Prolonge Boucard avec des ordres de grandeur.
- **Le coût caché des serveurs MCP et du chargement initial** : une médiane de 20 000 tokens d'outils MCP relus à chaque appel ; les désactiver baisse le coût de 38 à 50 % sans perte notable, et alléger CLAUDE.md, mémoire et skills réduit de 34 % les tokens chargés (8 à 26 % de coût en moins).
- **La session froide** : après une heure d'inactivité, le cache expire et le token relu passe de 0,20 $ à 8 $ par million, soit 40 fois plus.
- **Un démontage partiel de la méthode Shunt** : Spotify annonce -90 % de tokens, mais sur le travail PM de l'auteur elle ne toucherait que 4 % de la facture, et sur un des dépôts de code le hook a ajouté 35 % de coût.

## 3. Résumé
Gupta distingue l'usage personnel et celui d'une entreprise qui a un budget IA, puis décompose la facture en quatre postes (entrée, écriture de cache, lecture de cache, sortie) à partir de ses propres journaux : 87 % de cache, 13 % de sortie. Il pose sa méthode « AI Hike » : grimper d'abord l'échelle de qualité avec des evals, puis réduire les coûts à qualité constante, testée sur huit tâches PM. Il explique comment établir une base (analyse des logs, tableau des travaux récents, juge LLM calibré). Viennent six leviers. Un : choisir modèle et effort, testé sur neuf modèles (Sonnet, Haiku et Luna autour de 6 sur le jugement, Flash-Lite à 2,5 et 4,5, Opus 5.5 et GPT-6.1 Terra proches pour 0,048 $ contre 0,0076 $ par tâche), avec un exemple de règles de routage dans CLAUDE.md. Deux : éviter les sessions froides (lancer /compact avant une pause, régler la durée du cache). Trois : retirer les serveurs MCP jamais appelés. Quatre : alléger ce qui est chargé à chaque tour en déplaçant le contenu rare dans des fichiers ou skills chargés à la demande. Cinq : la méthode Shunt de Spotify (sous-agents Haiku qui lisent les fichiers et renvoient des extraits), utile sur du code (53 à 76 % d'économie sur deux dépôts), marginale pour un PM. Six : exploiter la subvention des abonnements (selon SemiAnalysis, un forfait à 200 $ donne 11 726 $ d'usage Opus 5.5 contre 2 460 $ avec Fable 5.2) ; l'auteur garde son harnais dans un dépôt pour le rendre portable. Il conclut que choix du modèle et sessions froides dominent, Shunt valant environ un dixième du choix de modèle. En commentaire, Matt McDonagh propose de suivre le coût par résultat accepté, revue humaine comprise.

## 4. Citations et noms
**Citations** :
- Grimper d'abord l'échelle de qualité avec des evals, puis couper les coûts (« hill climb up the quality ladder »), Aakash Gupta

**Noms cités** :
- *Aakash Gupta* : auteur de la newsletter Product Growth, qui mesure ses propres usages.
- *Google Antigravity* : sponsor de l'article.
- *AI Hike* : méthode de l'auteur, qualité d'abord, coûts ensuite.
- *Claude Opus 5.5, Sonnet, Haiku, Fable 5.2, GPT-6.1 Terra, Luna, Flash-Lite* : modèles comparés.
- *Spotify (méthode Shunt)* : délégation de la lecture de fichiers à de petits sous-agents, -90 % de tokens annoncés par Spotify.
- *SemiAnalysis* : source du calcul de subvention des abonnements.
- *MCP (claude-in-chrome, Gmail, Slack, Google Calendar, Figma…)* : serveurs mesurés, des plus utilisés aux jamais appelés.
- *Matt McDonagh* : commentateur, propose le coût par résultat accepté.

## 5. Mots-clés
coûts des tokens, routage de modèles, evals, harnais agentique, finops, coût par tâche

## Lecture CPO
- **Implications** :
  - Pour les équipes produit outillées en agents (Claude Code, Codex, etc.) : un audit simple des serveurs MCP et des fichiers chargés au démarrage peut couper un tiers à la moitié du coût, sans changer de modèle.
  - Instaurer la règle « evals d'abord » avant tout changement de modèle ou d'effort, y compris pour l'usage interne des PM.
  - Pour un CPO qui budgète l'IA de son équipe : les abonnements forfaitaires sont aujourd'hui très subventionnés par rapport à l'API ; un avantage temporaire, à ne pas intégrer comme hypothèse durable dans un business case.
- **Fiabilité** : contenu sponsorisé par Google Antigravity, éditeur d'un outil concurrent de ceux testés (Claude Code notamment) ; auteur qui vend abonnements payants et kits. Mesures sur son propre usage, huit tâches et quelques dépôts : instructif mais non généralisable, avec un juge LLM calibré par l'auteur lui-même. Chiffres de Spotify et SemiAnalysis repris sans vérification.
- **Maturité** : Tendance émergente : l'optimisation fine de la facture des agents de code devient une compétence de praticien, avec des méthodes encore artisanales.
- **Réutilisation** : atelier ou fiche pratique pour équipes produit « réduire sa facture d'agent en six leviers » ; post LinkedIn « Votre facture IA, c'est surtout du cache » (avec l'étude arXiv) ; présentation client FinOps de l'IA, volet usage individuel.
