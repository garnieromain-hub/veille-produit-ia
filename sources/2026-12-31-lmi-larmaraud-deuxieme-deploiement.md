# Qui finance le deuxième déploiement d'un logiciel ?

**Référence** : Paul Larmaraud, Le Monde Informatique, 30 décembre 2026, article d'analyse (rubrique IT & Direction, cas fictif chiffré), https://www.lemondeinformatique.fr/it-direction/qui-finance-le-deuxieme-deploiement-d-un-logiciel

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
Un pilote d'IA peut être rentable avec son premier client et pourtant assécher la trésorerie de l'éditeur : c'est le deuxième déploiement, qui oblige à rendre les fonctions réutilisables, qui demande du capital. La DSI peut en porter une partie dès le premier contrat, en distinguant ce qu'elle paie pour son adaptation de ce que l'éditeur réutilisera ailleurs.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [FrenchWeb, qui financera le passage à l'échelle de la tech européenne](2026-11-20-frenchweb-financement-scaleup-europe.md) (même chiffre BEI, vu à l'échelle macro des scale-up), la fiche [Grison, l'Asset-Based Consulting](2026-12-23-maddyness-grison-asset-based-consulting-esn.md) (transformer le savoir-faire en actifs réutilisables, vu côté ESN) et la fiche [Larmaraud, le socle de données précède le modèle](2026-12-15-lmi-larmaraud-palantir-socle-donnees.md) (même auteur).
- **Le trou de financement chiffré au niveau d'un seul produit** : premier client à 30 000 € pour 25 000 € de coût (5 000 € de marge), puis 80 000 € de travaux réutilisables exigés par le deuxième client, soit 75 000 € à trouver sans avance. FrenchWeb parlait d'écart de capital entre continents ; ici, on voit où il naît dans un compte d'éditeur.
- **Ce qui rend un logiciel réutilisable est concret et peu visible** : reprise d'une commande après incident sans doublon, traçabilité de la version du modèle qui a proposé une valeur, journal des corrections humaines, tests rejouables. C'est la différence entre un pilote et un produit.
- **La DSI acheteuse comme cofinanceur conscient** : le contrat peut séparer une ligne d'adaptation à son ERP et une ligne de fonctions réutilisables (avec ce que le premier client en retire, par exemple un test de reprise commun à toutes les versions), et cadrer droits sur le code et non-réutilisation des données. Grison décrivait l'actif réutilisable côté vendeur ; l'article donne la clause côté acheteur.
- **Deux questions de diligence pour l'investisseur** : combien de jours a pris le deuxième connecteur, et le test exigé par le deuxième client protège-t-il aussi le premier ?

## 3. Résumé
L'article part d'un cas fictif : un logiciel d'IA qui lit les bons de commande reçus par courriel et prépare leur saisie dans un ERP. Le premier client paie 30 000 €, la prestation coûte 25 000 € à l'éditeur : le pilote est rentable. Le deuxième client a un autre ERP et des exigences nouvelles : rejouer une commande après incident sans créer de doublon, savoir quelle version du modèle a proposé chaque quantité, savoir qui a corrigé une valeur. Construire un mécanisme de reprise, un journal des corrections et des tests réutilisables coûte 80 000 € ; sans avance du client, il manque 75 000 €. L'auteur élargit au financement européen : selon l'échantillon de la Banque européenne d'investissement, les jeunes entreprises européennes en forte croissance ont levé 50 % de capitaux de moins en dix ans que leurs homologues de San Francisco ; les cofondateurs de Dataiku situent leur tournant en 2016, avec l'ouverture de bureaux à l'étranger pour vendre aux grands comptes américains. Il revient ensuite à la DSI : dès le premier contrat, elle peut exiger une ligne pour l'adaptation à son ERP et une autre qui précise ce que l'éditeur pourra réutiliser chez d'autres clients et ce qu'elle en retire, fixer les droits sur le code et exclure la réutilisation de ses données. Conclusion pour l'investisseur : le client finance un service qu'il peut contrôler, le capital de l'éditeur absorbe le risque de ventes tardives ; il lui reste à vérifier le délai du deuxième connecteur et l'effet du test de reprise sur le premier client.

## 4. Citations et noms
**Citations** : rien de notable (article court, sans citation d'intervenant reprise mot pour mot).

**Noms cités** :
- *Paul Larmaraud* : auteur, déjà auteur au Monde Informatique de l'analyse sur le socle de données.
- *Banque européenne d'investissement* : source du chiffre sur l'écart de financement (50 % de capitaux en moins sur dix ans par rapport à San Francisco).
- *Dataiku* : exemple d'éditeur européen dont les cofondateurs datent de 2016 le tournant vers les grands comptes américains.

## 5. Mots-clés
financement par produit, éditeurs logiciels, achats IT, industrialisation, capital-risque

## Lecture CPO
- **Implications** :
  - Pour une DSI qui lance un pilote IA avec une jeune pousse : séparer dans le contrat le spécifique (adaptation à son SI) et le réutilisable, et négocier ce qu'elle retire du second (tests de reprise, traçabilité).
  - Pour un CPO d'éditeur : budgéter le passage du premier au deuxième client comme un investissement produit distinct, pas comme une prolongation du pilote.
  - Les exigences du deuxième client (reprise, traçabilité du modèle, journal des corrections) sont une bonne liste de contrôle pour juger si un pilote IA est industrialisable.
  - En revue de portefeuille, un pilote « rentable » ne dit rien de la capacité du fournisseur à durer.
- **Fiabilité** : article d'analyse de journaliste, sans intérêt commercial apparent. Le cas est fictif et ses chiffres sont illustratifs ; seuls le chiffre BEI et l'exemple Dataiku sont des faits sourcés.
- **Maturité** : Tendance émergente : la difficulté du passage du pilote au produit est connue, mais sa traduction en clauses de contrat côté acheteur reste peu pratiquée.
- **Réutilisation** : post LinkedIn (« Le pilote est rentable, le deuxième client coûte 80 000 € ») ; présentation client DSI sur les achats IA auprès de jeunes pousses ; article OCTO sur le passage du pilote au produit, avec la fiche Grison.
