# 7 agentic AI pitfalls hiding behind successful pilots

**Référence** : Pat Brans (professeur affilié à Grenoble École de Management), CIO.com, 2 décembre 2026, article de fond (témoignages), https://www.cio.com/article/4254556/7-agentic-ai-pitfalls-hiding-behind-successful-pilots.html

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Un pilote d'agent réussi peut cacher des hypothèses fausses, des coûts mal comptés et un engagement de maintenance long : un agent qui tourne sans erreur peut faire du travail inutile, masquer ses coûts ou orienter les décisions humaines à leur insu.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Count the tickets that come back](2026-12-01-cio-service-desk-ia-tickets-rouverts.md) (mesurer les problèmes durablement résolus), la fiche [Mykhaylyuk sur le biais du pilote](2026-12-02-cio-mykhaylyuk-paradoxe-cout-ia.md) et la fiche [Koboude, RPA ou agent](2026-12-02-lemagit-koboude-rpa-ou-agent-ia.md).
- **Des chiffres de praticiens** : chez Samsara, 30 % de plans de diagnostic justes au premier essai, plus de 90 % en quelques mois grâce aux evals et aux traces d'exécution ; un agent de facturation reconstruit avec routage de modèles coûte environ 80 % de moins. Une résolution n'est comptée que si le client confirme.
- **Le coût complet d'un agent** : outils, plateforme, runtime, appels aux systèmes, infrastructure d'évaluation ; le coût humain par transaction n'est pas encore inclus, de l'aveu du DSI.
- **L'humain dans la boucle qui ne juge plus** : chez Sedgwick, des clients ont demandé si les gestionnaires choisissaient toujours le haut de la fourchette recommandée par l'agent ; un agent de contrôle qualité signale désormais ces choix répétés. Un biais d'ancrage mesuré, au-delà du principe.
- **Mémoire minimale par défaut** : limiter la mémoire d'un agent à une exécution, sauf besoin métier défini, pour éviter les biais et un nouveau stock de données à sécuriser.

## 3. Résumé
L'auteur déroule sept pièges. 1) Confondre activité et résultat : Samsara est passée de 30 % à plus de 90 % de plans justes en instrumentant evals et traces, et ne compte une résolution que si le client la confirme. 2) Compter les tokens au lieu du coût complet : Samsara additionne désormais outils, plateforme, runtime, appels et evals ; une refonte avec routage a réduit un coût d'environ 80 %. 3) Donner aux agents le mauvais travail : selon Martin Bufi (Info-Tech), dans un prototype de service desk de 5 000 tickets par mois, des demandes relevaient de règles fixes et l'agent relançait les utilisateurs au lieu de rejeter les tickets incomplets. 4) Sous-estimer la vie après le déploiement : modèles qui changent, demandes métier, entrées inhabituelles ; il faut des équipes dédiées pour maintenir et retirer les agents. 5) Garder une mémoire inutile. 6) Un humain dans la boucle sans jugement préservé : le cas Sedgwick et son agent de contrôle qualité. 7) Supposer que les gens veulent le changement : chez Sedgwick, adoption lente d'un outil de synthèse en 2023 par peur de l'IA, et un temps gagné qui ne réduit pas mécaniquement le compte de résultat. Conclusion : un pilote montre du temps gagné ; la valeur dépend de ce que les gens en font et de la confiance des salariés et des clients.

## 4. Citations et noms
**Citations** :
- « But maintenance down the road is very hard. » (Martin Bufi, Info-Tech) (mais la maintenance dans la durée est très difficile)

**Noms cités** :
- *Stephen Franchetti* : SVP et DSI de Samsara, sur les evals et le coût complet.
- *Martin Bufi* : directeur de recherche IA chez Info-Tech Research Group, sur la conception du travail et la maintenance.
- *Jason Landrum* : DSI monde de Sedgwick (gestion de sinistres), sur l'humain dans la boucle et l'adoption.

## 5. Mots-clés
agents IA, mise en production, evals, mesure du ROI, humain dans la boucle, maintenance

## Lecture CPO
- **Implications** :
  - Définir la résolution du point de vue du client avant tout pilote d'agent.
  - Budgéter la maintenance et le retrait des agents dès le business case.
  - Mesurer l'ancrage des décisions humaines sur les recommandations de l'agent (distribution des choix).
- **Fiabilité** : article d'un enseignant-journaliste qui croise trois praticiens nommés ; chiffres déclaratifs des entreprises, sans méthode détaillée ; Info-Tech vend du conseil.
- **Maturité** : Tendance émergente : les retours post-pilote commencent à documenter les coûts cachés.
- **Réutilisation** : checklist des sept pièges pour un comité de passage à l'échelle ; le cas Sedgwick pour un post sur l'humain dans la boucle.
