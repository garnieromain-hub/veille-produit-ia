# RPG MO : on a reconstruit un wiki entier sans écrire une ligne de code (l'IA, si)

**Référence** : Guillaume Marcq, blog OCTO Talks, 18 décembre 2026, article (retour d'expérience), https://blog.octo.com/rpg-mo--on-a-reconstruit-un-wiki-entier-sans-ecrire-une-ligne-de-code-(lia-si)

**Axe** : IA appliquée au produit

## 1. L'idée clé
Avec une consigne volontairement vague, une IA a écrit seule les scripts qui ont récupéré un wiki communautaire, extrait les données d'un jeu et produit un wiki complet en cinq langues. L'humain s'est contenté de relire et d'ajuster la consigne. Compiler ou cacher du code ne le rend pas secret : l'IA réduit fortement le coût de l'analyse, et la sécurité par l'obscurité devient « un pari de plus en plus perdant ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Rubin sur les tests du code IA dans les systèmes anciens](2026-12-10-cio-rubin-tests-code-ia-systemes-anciens.md) et le discours dominant sur le « vibe coding », centré sur la création d'applications à partir d'une idée. L'auteur renvoie aussi à un précédent article OCTO sur Age of Empires, sur le même thème.
- **L'IA qui corrige sa propre erreur de lecture des données** : un premier script ne trouvait aucun ingrédient, car il lisait la mauvaise structure. L'IA a repéré seule ce champ vide anormal et trouvé la vraie source. Les recettes avec ingrédients sont passées de 0 à 833, le total de 3 065 à 3 306. C'est un exemple concret de vérification que l'on attend d'habitude d'un humain.
- **La traduction, poste de coût principal** : la traduction en cinq langues a absorbé l'essentiel du budget tokens, davantage que l'extraction et le code. C'est un repère utile pour chiffrer un projet de contenu multilingue.
- **L'angle sécurité** : l'article rapproche ce cas de la reconstitution de clés HDCP par un chercheur aidé de Claude. Ce qui était protégé par le coût de l'analyse ne l'est plus.
- Apport limité par ailleurs : ni le modèle utilisé, ni le temps passé, ni le coût ne sont donnés, et le cas reste un projet amateur de petite taille.

## 3. Résumé
L'article s'ouvre sur un avertissement : la démarche est pédagogique, aucune protection n'a été contournée, le but est de compléter un wiki communautaire, et les développeurs du jeu peuvent demander le retrait. L'auteur attaque ensuite le « mythe de la boîte noire » : compiler du code le rend plus fastidieux à lire, pas illisible. Il présente RPG MO, un MMORPG jouable dans le navigateur, dont le wiki Fandom est peu à jour. Premier round : l'IA écrit le script qui récupère environ 1 500 pages du wiki par l'API MediaWiki, les convertit en Markdown, puis les traduit en anglais, français, espagnol, polonais et coréen, ce qui consomme le plus de tokens. Second round : l'IA extrait les données du jeu depuis data.mo.ee. Un premier script ne trouve aucun ingrédient ; l'IA repère l'anomalie, identifie la bonne structure, et les recettes avec ingrédients passent de 0 à 833. Le résultat : 5 587 objets, 904 monstres sur 46 zones, 495 familiers et 3 306 recettes, publiés sur GitHub Pages en cinq langues. L'humain n'a écrit ni script ni spécification : il a relu, validé et reformulé. La conclusion élargit au cas HDCP et soutient que, face à l'IA, la sécurité par l'obscurité est un pari de plus en plus perdant.

## 4. Citations et noms
**Citations** :
- « Compiler du code ne le rend pas secret », Guillaume Marcq
- La sécurité par l'obscurité devient « un pari de plus en plus perdant », Guillaume Marcq

**Noms cités** :
- *RPG MO* : MMORPG jouable dans le navigateur, objet de l'expérience.
- *Fandom, API MediaWiki* : wiki communautaire d'origine et interface utilisée pour le récupérer.
- *data.mo.ee* : source des données du jeu.
- *GitHub Pages* : hébergement du wiki produit.
- *HDCP et Claude* : cas d'un chercheur qui a reconstitué des clés de protection avec l'aide de l'IA, cité en conclusion.
- *Article OCTO sur Age of Empires* : précédent du même blog sur la lecture du code compilé.

## 5. Mots-clés
vibe coding, code généré par l'ia, sécurité, rétro-ingénierie, retour d'expérience

## Lecture CPO
- **Implications** :
  - Revoir les hypothèses de protection des produits : ce qui reposait sur la difficulté de lire un binaire, une API non documentée ou un format propriétaire doit être réévalué, car l'IA abaisse ce coût.
  - Pour les projets de reprise de contenu ou de données (migration, refonte de base documentaire), une consigne d'objectif et une relecture humaine peuvent suffire. Le contrôle doit porter sur les anomalies des données (champs vides, volumes incohérents).
  - Dans un projet multilingue, budgéter la traduction comme premier poste de tokens.
- **Fiabilité** : retour d'expérience d'un consultant OCTO sur un projet personnel et ludique. Les volumes sont précis, mais le modèle, le temps et le coût ne sont pas donnés, et rien n'est mesuré au-delà du résultat final. Le cas HDCP est rapporté sans source détaillée dans l'article.
- **Maturité** : Tendance émergente : la délégation de scripts d'extraction à l'IA se banalise, et l'effet sur la sécurité par l'obscurité commence à être documenté.
- **Réutilisation** : post LinkedIn (« compiler du code ne le rend pas secret ») ; présentation client RSSI ou DSI sur la sécurité par l'obscurité à l'ère des agents ; exemple léger en table ronde sur ce qu'un non-développeur peut produire avec une IA.
