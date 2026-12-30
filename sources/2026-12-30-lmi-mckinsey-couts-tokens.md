# Tokens IA : comment McKinsey tente de maîtriser ses coûts

**Référence** : La Rédaction, Le Monde Informatique, 29 décembre 2026, article (synthèse d'une enquête du Financial Times, de propos rapportés par Business Insider, de publications de McKinsey et d'une étude arXiv), https://www.lemondeinformatique.fr/donnees-ia/tokens-ia-comment-mckinsey-tente-de-maitriser-ses-couts

**Axe** : Investissement tech (Transformation des entreprises)

## 1. L'idée clé
McKinsey a multiplié par 30 sa consommation de tokens et par 6 sa dépense en neuf mois, et refuse pourtant de plafonner l'usage, de peur de freiner l'adoption. Il préfère agir sur trois leviers : les contrats (passage à l'usage mutualisé), le routage entre modèles et la réduction des données envoyées aux modèles. La bonne mesure n'est pas le coût du token mais le coût complet d'une tâche achevée, où la supervision humaine pèse bien plus que les tokens.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Snowflake, plafonds de tokens et pionniers](2026-11-25-venturebeat-snowflake-plafonds-tokens-pionniers.md) (garder le plafond et apprendre de ceux qui le dépassent), la fiche [HPE dépasse son budget IA en un mois](2026-12-05-lmi-hpe-budget-tokens.md), la fiche [Uber et ses réglages d'agents de code](2026-11-20-uber-budget-ia-reglages-agents-code.md) et la fiche [Bain, coûts des agents IA](2026-12-23-lmi-costa-bain-couts-agents-ia.md) (le coût ne se résume pas aux tokens).
- **Le choix explicite de ne pas plafonner** : là où Snowflake garde un budget par salarié et où HPE et Uber ont serré la vis après un dépassement, McKinsey assume une dépense qui doublera encore sur douze mois. Le contrôle passe par la direction financière et la direction technologique, qui contactent elles-mêmes le 1 % d'utilisateurs les plus consommateurs.
- **Une concentration de l'usage chiffrée** : environ 5 000 milliards de tokens par mois en mai 2026, et 10 % des utilisateurs font près de 65 % des volumes, surtout des ingénieurs logiciels et des consultants. C'est un ordre de grandeur rare pour un grand groupe de services.
- **Des leviers techniques chiffrés par l'entreprise elle-même** : l'outil qui limite les données lues réduit les coûts de 50 à 60 % là où il est déployé, et des instructions plus concises pourraient réduire la consommation de 30 à 40 %. S'y ajoutent une passerelle IA interne qui route entre fournisseurs, et un enchaînement « grand modèle qui pose l'hypothèse, petit modèle qui affine ».
- **La part des tokens dans le coût d'un agent** : sur un agent bancaire décrit par McKinsey, les tokens font 20 à 25 % des coûts variables, la supervision humaine 70 à 75 %. La fiche Bain le disait qualitativement ; voici une répartition chiffrée.
- **La variabilité selon le modèle et le framework** : selon une étude arXiv (Longju Bai et coauteurs, jusqu'à douze LLM), une même tâche consomme souvent du simple au double selon le modèle, sans lien garanti avec la précision, et jusqu'à environ cinq fois plus selon le framework d'agents.

## 3. Résumé
L'article part des chiffres du Financial Times (23 décembre) : entre janvier et septembre 2026, la consommation de tokens de McKinsey a été multipliée par environ 30, la dépense par 6. Le directeur financier Yuval Atsmon et la responsable mondiale des technologies Kate Smaje contactent eux-mêmes le 1 % d'utilisateurs les plus consommateurs. Pas de plafond pour autant : le cabinet craint de freiner l'adoption et prévoit un doublement de la dépense sur douze mois. La facture monte parce que la hausse des volumes dépasse la baisse du coût unitaire, que la rédaction estime à environ 80 % par token. Le retour d'expérience publié par McKinsey le 13 juillet donne l'échelle : environ 5 000 milliards de tokens par mois en mai, 10 % des utilisateurs pour près de 65 % des volumes, aucune restriction au départ pour accélérer la montée en compétences. Trois leviers suivent. Les contrats : passage de la licence à une facturation à l'usage mutualisée à l'échelle de l'entreprise, avec un tableau de bord de consommation pour chaque collaborateur. Le routage : une passerelle interne répartit les requêtes entre fournisseurs, et un modèle de pointe pose une hypothèse qu'un modèle plus petit affine ; la sélection automatique du modèle était encore à l'étude en juillet. Le volume de données : un outil limite ce que les modèles lisent (-50 à 60 % de coûts là où il est utilisé) et des instructions plus concises pourraient faire gagner 30 à 40 %. Pour les agents, l'historique retransmis à chaque appel pèse lourd, d'où l'intérêt du cache de préfixes. L'article cite ensuite une étude arXiv sur la variabilité de consommation entre modèles et frameworks, puis conclut côté FinOps : mesurer le coût complet d'une tâche achevée. Sur un agent bancaire décrit par McKinsey en août, les tokens ne font que 20 à 25 % des coûts variables, contre 70 à 75 % pour la supervision humaine.

## 4. Citations et noms
**Citations** :
- « Nous voulons que la consommation continue d'augmenter, et elle continuera d'augmenter », Kate Smaje, McKinsey (citée par Business Insider, traduction du média)

**Noms cités** :
- *McKinsey* : cabinet de conseil dont la consommation de tokens sert de cas d'étude.
- *Yuval Atsmon* : directeur financier de McKinsey, qui suit les plus gros consommateurs.
- *Kate Smaje* : responsable mondiale des technologies de McKinsey, défend l'absence de plafond.
- *Financial Times* : enquête du 23 décembre à l'origine des chiffres ×30 et ×6.
- *Business Insider* : source de la citation de Kate Smaje.
- *Longju Bai et coauteurs (arXiv)* : étude sur la variabilité de consommation de tokens entre modèles et frameworks.
- *Anthropic* : sa documentation tarifaire est citée pour le cache de préfixes (prompt caching).
- *Cache de préfixes* : technique qui évite de refacturer plein tarif l'historique renvoyé à chaque appel d'un agent.

## 5. Mots-clés
coûts des tokens, FinOps, routage de modèles, retour d'expérience, agents IA, mesure du ROI

## Lecture CPO
- **Implications** :
  - Pour une direction qui hésite à plafonner : le cas McKinsey montre une autre voie, l'usage libre mais suivi (tableau de bord individuel, dialogue avec les gros consommateurs), à condition d'accepter une dépense qui double.
  - Négocier les contrats IA à l'usage mutualisé plutôt qu'à la licence par siège, et mettre une passerelle de routage avant de chercher le modèle le moins cher.
  - Dans un business case d'agent, chiffrer le coût par tâche achevée, supervision humaine comprise : c'est elle, plus que les tokens, qui fait le coût (70 à 75 % dans l'exemple bancaire).
  - Pour les équipes produit qui conçoivent des agents : la taille du contexte et le choix du framework pèsent autant que le choix du modèle.
- **Fiabilité** : article de rédaction qui assemble des sources secondaires (Financial Times, Business Insider) et des publications de McKinsey, cabinet qui vend du conseil en IA et a intérêt à se montrer en avance. Les gains de 50 à 60 % et de 30 à 40 % sont déclarés par McKinsey, sans méthode publiée. La baisse de 80 % du coût par token est une estimation de la rédaction, qu'elle nuance elle-même.
- **Maturité** : Tendance émergente : la maîtrise de la facture de tokens par les contrats, le routage et le contexte se retrouve d'un grand groupe à l'autre (Uber, HPE, Snowflake, McKinsey), mais les choix restent très différents (plafond ou non).
- **Réutilisation** : post LinkedIn « McKinsey : ×30 de tokens, ×6 de facture, et pas de plafond » ; présentation comex sur la gouvernance de la dépense IA (plafond ou suivi, les trois leviers) ; article OCTO sur le coût par tâche achevée, avec la répartition tokens et supervision humaine.
