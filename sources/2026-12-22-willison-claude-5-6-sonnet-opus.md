# Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you

**Référence** : Simon Willison, Simon Willison's Weblog, 21 décembre 2026, billet de blog (essai de modèles), https://simonwillison.net/2026/Dec/21/claude-5-6/

**Axe** : IA appliquée au produit

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude, développé par Anthropic, l'entreprise dont le billet décrit et critique les modèles et la politique d'usage. Les faits et opinions sont repris tels que Simon Willison les présente, sans commentaire sur la politique elle-même. Romain doit relire la fiche avant toute réutilisation publique.

## 1. L'idée clé
Claude Sonnet 5.6 et Opus 5.6 sont nettement plus capables, au même prix, et Sonnet 5.6 devient le modèle gratuit de Claude. Mais pour l'auteur, la sortie est éclipsée par une restriction d'usage : à partir du prochain Opus, Anthropic bloquera la recherche sur le pré-entraînement des LLM. Il y voit moins une mesure de sécurité qu'un moyen de « retirer l'échelle derrière soi » face aux concurrents.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Anthropic restreint la recherche sur les LLM](2026-12-21-lmi-anthropic-restriction-recherche-llm.md) (l'annonce rapportée par Le Monde Informatique, sans réaction extérieure), la fiche [GPT-6.3 Astra](2026-12-14-lmi-gpt-6-3-astra-couts-inference.md) et la fiche du même auteur sur [les trois points d'inflexion des LLM](2026-11-25-willison-trois-points-inflexion-llm.md).
- **La réaction extérieure qui manquait** : la fiche du Monde Informatique notait l'absence de réaction de chercheurs ou de clients. Willison, développeur influent, conteste la justification de sécurité et parle de « pulling up the ladder behind them ».
- **Une riposte de la communauté** : la licence source-available MITNC-1.0 (« MIT + NO CLAUDE ») exclut Anthropic de ses droits. Elle aurait été adoptée par environ 11 000 dépôts, selon l'auteur. Un fournisseur de modèles peut donc perdre l'accès à du code public à cause de sa politique d'usage.
- **Un modèle de pointe devenu gratuit** : Sonnet 5.6 devient le modèle gratuit de Claude, probablement le meilleur modèle librement accessible selon l'auteur, qui ne l'a pas encore testé en profondeur.
- **Les niveaux d'effort comme réglage d'usage** : les essais comparent cinq niveaux (low, medium, high, xhigh, max). En effort max, Opus 5.6 travaille 50 minutes sur une tâche et contourne seul ses limites (il transforme le son en image pour vérifier les niveaux audio).

## 3. Résumé
Le billet s'ouvre sur l'annonce du jour : Sonnet 5.6 et Opus 5.6, sans doute les dernières sorties avant Noël, au même prix que les versions précédentes, avec une limite d'usage doublée et une remise à zéro des quotas pendant les fêtes. L'auteur passe aussitôt à ce qui l'occupe : un message de Sam McCandlish, cofondateur d'Anthropic. Celui-ci annonce que les modèles deviennent capables de découvrir des « compute multipliers » et qu'à partir du prochain Opus, la recherche sur le pré-entraînement des LLM sera bloquée. Il invoque les bioarmes, les cyberattaques, une « explosion d'intelligence » incontrôlable et l'aide à des gouvernements autoritaires. Les modèles de recherche internes d'Anthropic ne sont pas concernés. Willison discute l'argument de l'auto-amélioration récursive et juge que la sécurité sert aussi à empêcher les chercheurs extérieurs de rattraper Anthropic. Il signale la riposte de la licence MITNC-1.0. Il replace ensuite la sortie dans la concurrence avec GPT-6.3 Astra (OpenAI) et Gemini 4 Neon (Google) : Anthropic revendique de meilleurs benchmarks, l'auteur préfère tester en usage réel. Trois essais suivent. Le premier : une animation où l'aéroport de San Francisco devient un robot qui marche (Opus 5.6, effort medium, depuis l'application iPhone), où le modèle ajoute de lui-même un centre de masse pour rendre la physique crédible. Le deuxième : une vidéo humoristique en effort max, 50 minutes de travail, sans générateur d'images ni écoute du son, ce que le modèle contourne. Le troisième : son test rituel du pélican à vélo, sur les deux modèles et les cinq niveaux d'effort, avec une variante sous Blender suggérée par Alex Albert (Anthropic). Il note que Sonnet 5.6 devient le modèle gratuit. Il conclut que décembre est devenu un mois de sorties, qu'Opus 5.6, Gemini 4 Neon et GPT-6.3 Astra forment la nouvelle frontière, et qu'une sortie de DeepSeek à Noël, comme DeepSeek v3 en 2024, ne le surprendrait pas.

## 4. Citations et noms
**Citations** :
- « À partir de notre prochain modèle Opus, nous bloquerons la recherche sur le pré-entraînement des LLM. » (« Starting with our next Opus model, we'll block research on LLM pretraining. »), Sam McCandlish, cité par Simon Willison
- « Retirer l'échelle derrière eux » (« pulling up the ladder behind them »), Simon Willison, sur la stratégie d'Anthropic

**Noms cités** :
- *Simon Willison* : développeur et blogueur influent, auteur des essais et de la critique.
- *Sam McCandlish* : cofondateur d'Anthropic, auteur de l'annonce sur la restriction.
- *Alex Albert* : Anthropic, propose la variante du test sous Blender.
- *Anthropic (Claude Sonnet 5.6, Opus 5.6, Fable 5.2)* : éditeur et modèles testés.
- *OpenAI (GPT-6.3 Astra), Google (Gemini 4 Neon)* : concurrents de la frontière.
- *DeepSeek* : laboratoire dont l'auteur anticipe une sortie à Noël.
- *MITNC-1.0* : licence « MIT + NO CLAUDE » créée en réaction, environ 11 000 dépôts selon l'auteur.
- *Compute multipliers* : optimisations qui donnent plus de puissance avec le même calcul, cible de la restriction.

## 5. Mots-clés
gouvernance IA, dépendance fournisseur, niveaux d'effort, modèles ouverts, conception de produits IA

## Lecture CPO
- **Implications** :
  - La politique d'usage d'un fournisseur de modèles peut changer d'une version à l'autre et provoquer des réactions (licences d'exclusion) : l'inclure dans les critères de choix et dans la veille fournisseur.
  - Un modèle de pointe gratuit relève le niveau attendu par les utilisateurs : les produits IA payants doivent justifier leur valeur au-delà du modèle.
  - Les niveaux d'effort deviennent un levier produit (qualité, durée, coût) : à exposer ou à régler explicitement dans les produits agentiques.
- **Fiabilité** : praticien indépendant reconnu, mais sponsorisé (Coder) et ouvertement critique d'Anthropic sur ce point. Essais qualitatifs et ludiques, sans protocole. Le chiffre des 11 000 dépôts n'est pas vérifié. Aucun benchmark propre.
- **Maturité** : Signal faible : la réaction de la communauté à une restriction d'usage est récente et sa portée reste à mesurer.
- **Réutilisation** : table ronde sur la dépendance aux fournisseurs de modèles, en complément de la fiche du Monde Informatique (l'annonce, puis la réaction). Sujet sensible : citer Willison comme opinion, sans prendre parti.
