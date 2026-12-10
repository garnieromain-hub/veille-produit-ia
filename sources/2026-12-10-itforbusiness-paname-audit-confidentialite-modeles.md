# PANAME, ou comment auditer la confidentialité des modèles d'IA

**Référence** : Guillaume Perissat, IT for Business, 9 décembre 2026, article (actualité outillage), https://www.itforbusiness.fr/paname-cnil-anssi-audit-confidentialite-modeles-ia-110951

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
La CNIL, Inria, le PEReN et l'ANSSI publient la première version de PANAME, une bibliothèque open source qui teste si un modèle d'IA a mémorisé des données personnelles et si on peut les en extraire. L'objectif est de standardiser ces audits et d'outiller la conformité RGPD des modèles, sans prétendre qu'un audit négatif garantit l'absence de fuite.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [LeMagIT, IA et sécurité, des risques transnationaux](2026-12-09-lemagit-securite-ia-frontiere-evaluation.md), qui ne faisait que mentionner Paname en fin d'article, et le discours dominant qui traite la conformité RGPD des modèles comme une question juridique et documentaire.
- **Le détail technique de l'outil** : audit en cinq étapes modulaires (connexion au modèle, jeux de données, méthode d'extraction, métriques de risque, rapport), là où la fiche LeMagIT ne donnait que le nom et l'objet.
- **Un périmètre d'attaques explicite** : inférence d'appartenance (un échantillon était-il dans les données d'entraînement ?) et reconstruction (retrouver des échantillons d'entraînement) ; l'inférence d'attributs, annoncée dans le communiqué, n'est pas encore prise en charge.
- **Une compatibilité large avec les modes de déploiement réels** : modèles Transformers, API compatibles OpenAI, GGUF via llama.cpp, vLLM, ONNX, sur CPU ou GPU. L'audit vise donc aussi les modèles consommés par API, pas seulement ceux qu'on entraîne.
- **Le lien réglementaire rendu opérationnel** : l'avis 28/2024 du CEPD dit qu'un modèle entraîné sur des données personnelles ne peut pas être présumé anonyme ; PANAME fournit les tests d'extraction que cette analyse documentée suppose souvent.

## 3. Résumé
L'article annonce la sortie publique de la première version de PANAME, portée par la CNIL, Inria, le PEReN et l'ANSSI : une bibliothèque qui évalue si un modèle a mémorisé des données personnelles et si elles peuvent être extraites, pour standardiser les audits et soutenir la conformité RGPD. Le projet, lancé en 2025 et développé à partir de l'automne 2025, a été testé par une trentaine d'industriels volontaires avant d'être ouvert. L'auteur décrit ensuite l'architecture : un audit se déroule en cinq étapes modulaires, de la connexion au modèle jusqu'à la génération d'un rapport, en passant par la constitution des jeux de données, l'exécution d'une méthode d'extraction et le calcul de métriques de risque. Deux familles d'attaques sont couvertes, l'inférence d'appartenance et la reconstruction ; l'inférence d'attributs, citée dans le communiqué, viendra peut-être plus tard. Des adaptateurs couvrent les principaux formats et moteurs d'exécution (Transformers, API compatibles OpenAI, GGUF, vLLM, ONNX). L'outil est sous licence MIT, s'installe par pip et s'accompagne de carnets d'exemples : audit de GPT-2, comparaison de moteurs d'exécution, modèles fantômes pour l'inférence d'appartenance, reconstruction d'images mémorisées par un modèle de diffusion. L'article rappelle le cadre : selon l'avis 28/2024 du CEPD, un modèle entraîné sur des données personnelles n'est pas anonyme par défaut, et le développeur doit documenter son analyse, souvent avec des tests d'extraction. Il se termine sur les limites posées par les partenaires eux-mêmes : un résultat négatif n'exclut pas un risque de fuite, car les techniques d'extraction évoluent, et un défi scientifique accompagne la sortie pour susciter des contributions.

## 4. Citations et noms
**Citations** : rien de notable (l'article est descriptif, sans citation directe réutilisable). Idée à reprendre, formulée par les partenaires : un audit négatif n'exclut pas le risque de fuite.

**Noms cités** :
- *PANAME* : bibliothèque open source d'audit de la confidentialité des modèles, objet de l'article.
- *CNIL, Inria, PEReN, ANSSI* : partenaires publics qui développent et publient l'outil.
- *CEPD, avis 28/2024* : position européenne selon laquelle un modèle entraîné sur des données personnelles ne peut être présumé anonyme.
- *RGPD* : cadre de conformité que l'outil doit outiller.
- *Inférence d'appartenance, reconstruction, inférence d'attributs* : familles d'attaques, les deux premières couvertes, la troisième à venir.
- *Transformers, llama.cpp (GGUF), vLLM, ONNX, API compatibles OpenAI* : formats et moteurs pris en charge.
- *GPT-2* : modèle utilisé dans un carnet d'exemple.

## 5. Mots-clés
données personnelles, conformité, open source, sécurité, gouvernance IA, evals

## Lecture CPO
- **Implications** :
  - Pour une équipe qui affine ou entraîne un modèle sur des données clients, ajouter un audit de mémorisation à la checklist de mise en production, au même titre que les evals de qualité.
  - Côté achats, demander aux fournisseurs de modèles affinés les résultats de ce type de test : l'outil fonctionne aussi sur des API compatibles OpenAI.
  - Ne pas présenter un audit négatif comme une garantie dans la documentation de conformité : les partenaires eux-mêmes l'excluent.
- **Fiabilité** : article factuel fondé sur le communiqué et la documentation de l'outil ; acteurs publics sans intérêt commercial, mais l'efficacité réelle de l'outil n'est pas mesurée dans l'article (seule la LeMagIT rapportait des mémorisations trouvées en production).
- **Maturité** : Signal faible : première version d'un outil public, testée par une trentaine d'industriels, sans retour d'usage publié.
- **Réutilisation** : présentation client sur la conformité des produits IA (« l'audit de mémorisation devient outillable ») ; post LinkedIn court sur un outil public français et gratuit ; table ronde gouvernance IA, en regard de l'avis du CEPD.
