# Fred Plais (Upsun) : « Le code va très vite, mais la livraison de logiciels pas forcément »

**Référence** : Laurent Delattre, IT for Business, 25 décembre 2026, article tiré d'une interview filmée (plateau d'IT for Business au FOST 2026, début décembre), https://www.itforbusiness.fr/fred-plais-upsun-software-factory-ia-111485

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
L'IA accélère le codage de cinq à dix fois, mais la livraison ne suit pas, car le logiciel reste un sport d'équipe dont le rythme est celui de l'étape la plus lente. Il faut une « software factory » qui met de l'IA à chaque étape du cycle de développement, y compris la revue, et réserve aux humains l'intention, le jugement et la validation finale, à un niveau proportionné à la criticité.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [2026, l'année où les développeurs ont commencé à déléguer le code](2026-12-24-informatiquenews-derouet-developpeurs-deleguer-code.md) (écrire plus de code ne fait pas livrer plus), la fiche [OCTO, goulot amont et aval du SDLC](2026-12-05-octo-dompe-goulot-amont-aval-sdlc.md) (le goulot passe à la spécification et à la validation) et la fiche [Le vibe coding ne tue pas le cahier des charges](2026-12-25-jdn-tzamanis-vibe-coding-cahier-des-charges.md).
Redite largement de la thèse du goulot déplacé ; seuls apports :
- **Ne pas remettre l'humain dans la boucle trop tôt** : après la génération, une revue « antagoniste » par un autre modèle, puis des revues de sécurité et de performance par des IA, et seulement ensuite l'humain. Les fiches précédentes plaçaient la vérification humaine juste après le code.
- **Une dose d'humain proportionnée à la criticité** : peu d'humains pour une application simple sans données sensibles, davantage pour les applications critiques ou très contraintes en conformité. Une règle de calibrage plutôt qu'un principe uniforme.
- **Le goulot aussi en amont, dans l'intention** : générer plus de code que les équipes n'en absorbent aggrave le problème ; le développeur se recentre sur quoi construire et pourquoi, ce qui rapproche son rôle de celui du produit.

## 3. Résumé
Interview menée au FOST 2026. Fred Plais commence par écarter le vibe coding (« un prompt et un résultat ») comme modèle industriel : bon pour les maquettes et outils personnels, il atteint vite ses limites. Il lui oppose une approche qui suit les étapes du cycle de développement avec de l'IA à chacune, les humains validant, coordonnant le plan et portant l'intention. Dans les grandes organisations, surtout avec des données sensibles ou des transactions, on ne peut livrer du code sans savoir ce qu'il contient (bugs, sécurité, performance). Il propose donc une séquence : revue de code antagoniste par un autre modèle, revues de sécurité et de performance par des IA, puis l'humain ; c'est ce que la software factory orchestre. La part d'humain dépend de la criticité de l'application et des contraintes de conformité. Retournement : l'IA accélère le codage « cinq ou dix fois », mais le temps de déploiement reste presque le même, avec des goulets en aval et parfois en amont, dans la définition de l'intention ; design, vision produit, architecture, développement, QA et opérations doivent accélérer ensemble. À mesure que les agents prennent l'opérationnel, le développeur se recentre sur le quoi et le pourquoi ; Plais dit l'observer sans savoir si ce modèle est durable. Conclusion de l'article : pour les DSI, l'enjeu n'est plus d'équiper chaque développeur d'un assistant, mais de repenser toute la chaîne de conception et de livraison.

## 4. Citations et noms
**Citations** :
- « Le code va très vite, mais la livraison de logiciels pas forcément. » (Fred Plais)
- « Le jugement, le goût, la validation sont les éléments essentiels. » (Fred Plais)

**Noms cités** :
- *Fred Plais* : cofondateur et directeur général d'Upsun, l'interviewé.
- *Upsun (ex-Platform.sh)* : éditeur de plateforme de déploiement applicatif, qui défend l'approche software factory.
- *FOST 2026 (Future of Software Technologies)* : événement où l'interview a été tournée.
- *Laurent Delattre* : journaliste d'IT for Business, auteur.

## 5. Mots-clés
vibe coding, goulot d'étranglement, vérification, humain dans la boucle, productivité IA

## Lecture CPO
- **Implications** :
  - Cartographier toute la chaîne de valeur (discovery, design, architecture, QA, ops) et mesurer où le flux s'arrête, plutôt que de mesurer l'accélération du codage.
  - Définir une politique de vérification par niveau de criticité des produits : quelles revues sont confiées à des IA, à quel moment l'humain intervient.
  - Investir dans la formulation de l'intention (spécification, critères d'acceptation), qui devient le goulot amont et la compétence partagée entre PM et développeurs.
- **Fiabilité** : dirigeant d'un éditeur qui vend une plateforme de livraison, donc intéressé à dire que le goulot est dans la livraison ; le chiffre « cinq ou dix fois » n'est pas sourcé ; aucun cas client cité.
- **Maturité** : Tendance émergente : le constat du goulot déplacé est largement partagé, mais la revue en cascade par des IA reste une pratique proposée plus qu'observée.
- **Réutilisation** : citation d'accroche pour un article OCTO ou un post LinkedIn sur le goulot déplacé ; la séquence « IA puis humain » et le calibrage par criticité pour une présentation client sur l'industrialisation du développement assisté.
