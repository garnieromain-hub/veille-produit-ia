# School of Product 2026 : Parcoursup, CAF, France Travail... quand les algorithmes décident pour nous

**Référence** : Marion Chatelin, Blog OCTO, 3 décembre 2026, article (compte rendu de l'intervention de Soizic Pénicaud, cofondatrice de l'Observatoire des algorithmes publics, avec Dan Geiselhart de Climax, à la School of Product 2026), https://blog.octo.com/octo-article-de-blog-27

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Les algorithmes publics, souvent anciens et statistiquement simples, ne sont jamais neutres : leur optimisation technique traduit des objectifs politiques rarement explicités, comme le scoring de la CAF qui cible les trop-perçus plutôt que les sommes dues. Pour mieux décider, il faut remettre de la friction : expliciter les objectifs et les critères, se demander si l'algorithme est la bonne réponse, et donner aux humains une marge réelle pour le contredire.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Thoughtworks Radar vol. 35](2026-11-19-thoughtworks-radar-vol35.md) (le « théâtre » de l'humain dans la boucle), la fiche [Benachour sur la responsabilité des agents](2026-11-23-itsocial-benachour-responsabilite-agents-ia.md) (voir, contester, interrompre), la fiche [OCTO sur La Suite numérique](2026-12-01-octo-school-of-product-suite-numerique-etat.md) (le mode produit dans l'État) et le discours dominant, qui présente l'automatisation de la décision publique comme un gain d'efficacité.
- **L'objectif caché comme objet d'audit** : le cas CAF montre un écart entre le discours (détecter le maximum d'erreurs) et l'entraînement du modèle (les trop-perçus). La question n'est plus seulement « l'algorithme est-il fiable ? » mais « qu'optimise-t-il vraiment ? ».
- **Le coût asymétrique du désaccord** : suivre la recommandation ne coûte rien, la contester demande du temps (exemple indien : justifier par écrit un désaccord). Thoughtworks et Benachour parlaient de capacité à juger et de droits ; ici, ce sont les conditions de travail qui rendent le contrôle humain illusoire.
- **Éviter plutôt que détecter** : simplifier les démarches ou clarifier la règle peut réduire les erreurs sans algorithme. Un rappel que l'automatisation est une option de conception parmi d'autres.
- **Une donnée d'usage contre le chatbot permanent** : selon une enquête Data Publica (juillet 2024), une majorité préfère un guichet humain aux heures de bureau à un chatbot disponible en permanence.

## 3. Résumé
Le compte rendu part d'un constat : on associe les algorithmes aux recommandations commerciales, alors qu'ils orientent des étudiants, attribuent des aides et sélectionnent des dossiers à contrôler ; il cite l'enquête des Décodeurs du Monde (décembre 2023) sur leur opacité. Soizic Pénicaud rappelle que l'automatisation administrative précède l'IA générative (impôts informatisés dès les années 1970) et repose souvent sur des statistiques classiques : Parcoursup classe les candidatures, la CAF score depuis 2011 les dossiers à contrôler. Derrière l'optimisation se cache un choix politique : le score de la CAF cible davantage les précaires, dont les situations complexes produisent plus d'erreurs, et vise les trop-perçus plutôt que les sommes dues. Alternative : éviter les erreurs (simplifier, clarifier la loi, mieux informer, accompagner) plutôt que les détecter. L'humain dans la boucle ne suffit pas si contester coûte du temps et suivre ne coûte rien. La transparence n'est pas l'accessibilité : l'ODAP, cofondé en 2024, documente concepteurs, coûts, objectifs, place dans la décision et évaluations ; Parcoursup publie ses critères, mais y accéder reste complexe. Elle propose de réintroduire de la friction (ralentir, expliciter les critères, ménager du temps de réflexion), rappelle que les usagers préfèrent un guichet humain, et demande d'évaluer les effets indirects de l'innovation (données, surveillance, cybersécurité, détournements), avec l'exemple de la vidéosurveillance algorithmique des JO de Paris, dont la pérennisation était envisagée avant le rapport d'évaluation. L'IA générative, via des modèles propriétaires, complique la transparence sans changer les questions de fond : qui déploie, dans quel but, à quelle place, avec quelles évaluations. L'autrice retient l'idée de « remettre de la friction » dans la conception des services numériques.

## 4. Citations et noms
**Citations** :
- « Tout l'enjeu c'est de mettre en lumière les objectifs qui ne sont pas explicités. », Soizic Pénicaud
- « Il y a transparence et transparence. », Soizic Pénicaud
- « Remettre de la friction dans ce qu'on fait, c'est poser plein de questions. », Soizic Pénicaud

**Noms cités** :
- *Soizic Pénicaud* : cofondatrice de l'Observatoire des algorithmes publics, intervenante.
- *Observatoire des algorithmes publics (ODAP)* : cofondé en 2024, recense les systèmes utilisés par les administrations.
- *Dan Geiselhart (Climax)* : co-intervenant.
- *Marion Chatelin* : autrice du compte rendu (OCTO).
- *Parcoursup, CAF, France Travail* : administrations dont les algorithmes servent d'exemples ; la CAF score les contrôles depuis 2011.
- *Les Décodeurs (Le Monde)* : enquête de décembre 2023 sur l'opacité des algorithmes publics.
- *Data Publica* : enquête de juillet 2024 sur la préférence pour un guichet humain.
- *Vidéosurveillance algorithmique des JO de Paris* : exemple d'innovation pérennisée avant évaluation.
- *School of Product 2026* : conférence produit d'OCTO.

## 5. Mots-clés
secteur public, gouvernance IA, humain dans la boucle, transparence, contrepoint, conception de produits IA

## Lecture CPO
- **Implications** :
  - Dans tout produit qui score ou recommande, écrire noir sur blanc ce que le modèle optimise et le confronter au discours officiel : c'est un livrable de discovery, pas de conformité.
  - Mesurer le coût du désaccord pour l'humain qui valide (temps, justification exigée) : s'il est élevé, la validation humaine est de façade.
  - Inclure « éviter le problème » (simplifier le parcours, clarifier la règle) dans les options avant d'automatiser la détection.
  - Ne pas présumer qu'un chatbot permanent améliore l'expérience : tester contre un canal humain.
- **Fiabilité** : compte rendu OCTO d'une intervention militante et documentée (ODAP, association de vigilance). Plusieurs sources externes citées (Le Monde, Data Publica) mais chiffres non détaillés ; les analyses du score CAF sont rapportées sans référence précise dans l'article.
- **Maturité** : Pratique établie côté critique (les travaux sur Parcoursup et le score CAF sont connus), Signal faible côté produit : peu d'équipes en tirent des pratiques de conception.
- **Réutilisation** : encadré contrepoint d'un article OCTO sur les agents (« remettre de la friction ») ; présentation client secteur public sur la gouvernance des algorithmes ; table ronde sur l'humain dans la boucle, avec Thoughtworks et Benachour.
