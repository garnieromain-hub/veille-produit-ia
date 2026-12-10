# L'IA n'automatise pas des métiers, elle automatise des étapes

**Référence** : Sacha Benhamou (diagonall), Journal du Net, 9 décembre 2026, chronique, https://www.journaldunet.com/intelligence-artificielle/1560039-l-ia-n-automatise-pas-des-metiers-elle-automatise-des-etapes/

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Demander « quel outil d'IA acheter » ou « l'IA peut-elle faire le travail du service commercial » revient à traiter un métier comme un bloc. L'IA prend des étapes : il faut cartographier chaque processus avec ceux qui le font, classer chaque étape en « machine, validation ou humain », puis redessiner le processus plutôt que greffer l'IA sur l'ancien.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Miro, full-stack builder](2026-10-16-miro-cohen-full-stack-builder-organisation.md) (cartographier les tâches et repérer les sous-étapes de passation), la fiche [Thoughtworks Radar vol. 35](2026-11-19-thoughtworks-radar-vol35.md) et le discours dominant « l'IA remplace des emplois ».
Rien de neuf sur le fond (la décomposition en tâches est un classique) ; apports pratiques :
- **Un atelier d'une heure et une grille à trois issues** : entrées, qui fait quoi, livrable, déclencheur de l'étape suivante, raisonnement des personnes ; puis « automatisable, à valider, humain » pour chaque étape. Une méthode directement réutilisable.
- **Les exceptions font le cahier des charges** : l'exemple de la rupture de stock (contacter le client, proposer un substitut, un délai) montre que les cas hors chemin simple définissent le besoin au lieu de bloquer l'automatisation.
- **Une règle de faisabilité simple** : si l'information nécessaire à l'étape suivante existe quelque part (e-mail, ERP, tableur), l'IA peut aider ; si elle n'est que dans une tête, il faut d'abord l'écrire.
- **Garder l'humain par choix de valeur** : appels clients, idéation et une partie de la création restent humains parce qu'ils portent la relation que le client paie, pas parce que l'IA en est incapable.

## 3. Résumé
L'auteur part des questions qu'il entend chez les dirigeants (« quel outil acheter ? », « l'IA peut-elle faire le travail du commercial ? ») et y voit une erreur de cadrage : un métier est une suite d'étapes. Il cite le rapport du MIT « The GenAI Divide » (août 2025) : 95 % des entreprises étudiées ne tirent aucun retour de leurs projets d'IA générative, faute d'adapter les outils à la façon dont le travail se fait réellement.

Première étape, cartographier : chez diagonall, un atelier d'une heure avec ceux qui font le travail, avant d'écrire une ligne de code, pour documenter entrées, acteurs, livrables, déclencheurs et raisonnements. Il insiste sur les exceptions, avec l'exemple d'un directeur commercial dont beaucoup de commandes sortent du chemin simple, et pose la règle « information écrite ou dans une tête ». Deuxième étape, marquer chaque étape : automatisable, à valider ou humaine. La part automatisable varie selon les processus (13 étapes sur 15, soit 70 à 80 % du travail, ou 100 %, ou 50 %). Il garde humains les appels clients, l'idéation et une partie de la création, et donne l'exemple de ses propres e-mails, rédigés par l'IA et validés un par un. Troisième étape, redessiner : « demande, recherche, rédaction, envoi » devient « l'IA cherche, l'IA rédige, un humain relit et envoie ». À l'appui, l'enquête McKinsey State of AI (août 2026, 1 719 répondants) : près des trois quarts d'un groupe d'organisations ont refondu en profondeur leurs processus à cause de l'IA, « contre un quart seulement des autres » (l'article ne précise pas comment ce groupe est défini). Il conclut : commencer par un seul processus, le plus chronophage ou le plus sujet aux erreurs, et produire deux listes, ce qu'on automatise et ce qu'on garde, la seconde comptant autant que la première.

## 4. Citations et noms
**Citations** :
- « L'IA ne remplace pas ce bloc. Elle prend des étapes. » (Sacha Benhamou)

**Noms cités** :
- *Sacha Benhamou* : chroniqueur, rattaché à diagonall, qui mène ce type d'ateliers avant de développer.
- *MIT, « The GenAI Divide »* : rapport d'août 2025 (95 % sans retour), utilisé pour justifier l'approche par processus.
- *McKinsey, State of AI* : enquête d'août 2026 (1 719 répondants) sur la refonte des processus.

## 5. Mots-clés
automatisation, processus métier, cartographie des tâches, humain dans la boucle, conduite du changement

## Lecture CPO
- **Implications** :
  - Pour un cas d'usage IA, partir de la cartographie du processus (avec ses exceptions) plutôt que du choix d'outil : c'est une discovery classique appliquée au travail interne.
  - La grille « machine, validation, humain » donne un format de backlog de transformation et un support d'arbitrage pour le comex.
  - Documenter le savoir tacite est un prérequis : le chantier de connaissance précède celui de l'automatisation.
  - Mesurer l'apport sur le processus redessiné, pas sur l'outil ajouté.
- **Fiabilité** : chronique d'un prestataire (diagonall vend l'accompagnement et le développement qu'il décrit) : conflit d'intérêts à garder en tête. Exemples anecdotiques, non chiffrés hors MIT et McKinsey ; le chiffre McKinsey est cité sans définir les groupes comparés, et les 95 % du MIT sont largement repris et discutés.
- **Maturité** : Pratique établie : la décomposition en tâches et la refonte des processus sont un discours dominant des cabinets ; l'article en donne une version opérationnelle.
- **Réutilisation** : atelier client « machine, validation, humain » ; post LinkedIn « l'IA n'automatise pas des métiers mais des étapes » ; présentation client sur la refonte de processus avant l'achat d'outils.
