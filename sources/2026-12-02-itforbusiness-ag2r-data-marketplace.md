# La data chez AG2R La Mondiale : « Toute l'intelligence se fait en amont »

**Référence** : Laurent Delattre, IT for Business, 1er décembre 2026, article (entretien recueilli au Tech Show Paris 2026), https://www.itforbusiness.fr/ag2r-la-mondiale-data-marketplace-110624

**Axe** : Portefeuille numérique (Transformation des entreprises)

## 1. L'idée clé
AG2R La Mondiale a ouvert une data marketplace pour que chaque collaborateur trouve les données, tableaux de bord et indicateurs produits par tous les métiers. L'IA y sert de moteur de recherche, mais elle ne répond bien que si les produits de données ont été documentés en amont : la valeur vient du travail de description, pas de l'outil.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [T-Mobile, contexte des agents](2026-11-23-venturebeat-t-mobile-contexte-agents.md) (un contexte précis et filtré vaut mieux qu'un contexte abondant) et le discours dominant selon lequel l'IA permettra d'interroger directement les données de l'entreprise sans préparation.
- **Un retour d'expérience français de data mesh** : un data hub central, des produits de données construits par chaque métier, et une marketplace qui expose leurs métadonnées à tous les domaines. Les fiches précédentes parlaient de contexte pour les agents, pas d'organisation des données par produit.
- **Une répartition claire du travail de documentation** : les développeurs décrivent colonnes, produits et lignage ; les data owners et data stewards ajoutent les définitions liées aux glossaires et objets métiers. C'est le même constat que pour les agents, appliqué à la recherche humaine.
- **Le portail comme porte d'entrée unique** : prochaine étape, demander des droits d'accès depuis le portail et l'intégrer dans Teams.
Article court, sans chiffre d'usage ni de coût : l'apport est un cas concret plus qu'une démonstration.

## 3. Résumé
L'article part d'une question banale chez un assureur : où sont les données sur les contrats ? AG2R La Mondiale y répond avec une data marketplace adossée à son data hub, qui centralise et structure les données. Chaque métier y construit ses propres produits de données, selon un modèle de data mesh, et la marketplace en affiche les métadonnées : un collaborateur voit ce que les autres domaines ont construit, pas seulement son périmètre. Elle répond « en un seul clic » en listant les ressources disponibles (tableau de bord, jeu de données, indicateur). L'IA sert de moteur de recherche, mais elle ne fonctionne que si les données ont été décrites au préalable, d'où le titre. Le catalogue joue le rôle de dictionnaire : les développeurs ajoutent les métadonnées techniques, les data owners et data stewards les définitions métier. Les prochaines étapes sont l'intégration dans Teams et la demande de droits d'accès depuis le portail, avec la gestion des droits associée. L'ambition est d'en faire le portail d'entrée de toute la donnée. L'article conclut que la première version est récente et que le vrai test sera l'adoption : le portail raccourcit-il le délai entre une question métier et l'usage de la donnée ?

## 4. Citations et noms
**Citations** :
- « Toute l'intelligence se fait en amont », AG2R La Mondiale (titre de l'article)
- « La marketplace peut répondre en un seul clic en précisant l'ensemble des ressources disponibles », AG2R La Mondiale
- « Nous voulons qu'elle devienne le portail d'entrée de toute la data dans l'entreprise », AG2R La Mondiale

**Noms cités** :
- *AG2R La Mondiale* : groupe de protection sociale et d'assurance, auteur du dispositif.
- *Frédéric Doré* : responsable du data hub.
- *Yann Bungou* : responsable du socle data hub.
- *Data mesh* : modèle dans lequel chaque domaine métier construit et possède ses produits de données.
- *Tech Show Paris 2026* : salon où l'entretien a été recueilli.

## 5. Mots-clés
produits de données, gouvernance des données, données, retour d'expérience, ingénierie du contexte

## Lecture CPO
- **Implications** :
  - Traiter les données comme un portefeuille de produits, avec un propriétaire métier et une documentation, avant de promettre une recherche ou des agents IA dessus.
  - Budgéter le travail de documentation (métadonnées, glossaires, lignage) comme une partie du produit, pas comme une tâche annexe.
  - Mesurer la marketplace à l'usage : délai entre la question métier et l'exploitation de la donnée, plutôt que nombre de produits publiés.
- **Fiabilité** : entretien avec les responsables du projet lors d'un salon, discours déclaratif ; aucun chiffre d'usage, de coût ni de volume de produits de données.
- **Maturité** : Pratique établie : le data mesh et les catalogues de données sont répandus ; l'ajout de l'IA comme moteur de recherche est plus récent mais confirme l'importance de la documentation.
- **Réutilisation** : présentation client sur le lien entre data products et IA (« toute l'intelligence se fait en amont ») ; post LinkedIn sur la documentation comme condition de l'IA.
