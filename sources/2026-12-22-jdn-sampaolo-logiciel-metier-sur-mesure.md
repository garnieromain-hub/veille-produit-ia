# Logiciel métier sur mesure : l'IA a fait chuter le coût, pas l'exigence

**Référence** : Didier Sampaolo (LVLUP), Journal du Net, 21 décembre 2026, tribune (chronique), https://www.journaldunet.com/intelligence-artificielle/1560747-logiciel-metier-sur-mesure-l-ia-a-fait-chuter-le-cout-pas-l-exigence/

**Axe** : Portefeuille numérique (IA appliquée au produit)

## 1. L'idée clé
L'IA générative a effondré le coût d'écriture du code, ce qui rend le logiciel métier sur mesure accessible à bien plus d'entreprises ; mais le coût de la réflexion (comprendre le travail réel, impliquer les utilisateurs, vérifier, maintenir) demeure. Le sur mesure vaut le coup s'il part des pratiques réelles des équipes plutôt que des processus figés par les anciens outils, et s'il avance par petites étapes.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [Colisto, build versus buy](2026-11-23-cio-colisto-build-versus-buy-ia.md) (l'IA réduit le coût de création, pas celui de possession), [Medjaoui, acheter ou développer](2026-11-25-itforbusiness-medjaoui-acheter-ou-developper.md) (trois familles de logiciels) et [Bakhtiary, louez l'IA, possédez les décisions](2026-12-21-cio-bakhtiary-louer-ia-posseder-decisions.md) (arbitrage couche par couche).
Redite largement de la thèse « la création ne coûte plus rien, la possession si » ; apports propres :
- **Les « chemins de désir » comme méthode de discovery** : emprunté à l'urbanisme, le concept désigne les contournements que les équipes ont créés autour des outils (tableurs, doubles saisies) ; ce sont eux qu'il faut outiller, pas le processus officiel. Les fiches précédentes raisonnaient en portefeuille, celle-ci en besoin utilisateur.
- **Une hygiène de vérification pour le code généré** : contrôles automatiques, tests de mutation et relecture humaine, parce que si le code ne coûte plus cher, l'erreur, elle, coûte toujours.
- **Le sur mesure branché sur le SI et les assistants** : source unique de vérité, API, contrôle d'accès par rôle, et exposition aux assistants IA via MCP, pour éviter un outil « connecté mais cloisonné ».
- **Trois pièges nommés** : tout refaire d'un coup, remplacer une dépendance à un éditeur par une autre (à un modèle ou un prestataire), oublier la maintenance.

## 3. Résumé
L'auteur part des trois options habituelles d'une entreprise face à un besoin métier : le tableur, le logiciel du marché, le développement sur mesure, longtemps réservé aux grands comptes. Avec l'IA générative, le code ne coûte plus cher, mais l'erreur si : il faut des contrôles automatiques, des tests de mutation et une relecture humaine. Il cite le rapport DORA 2025 de Google (près de 5 000 professionnels interrogés, 90 % utilisent l'IA au travail). Le coût qui reste est celui de la compréhension du travail réel et de l'implication des utilisateurs. Il décrit ensuite comment les anciens logiciels ont figé les processus, et propose de repérer les « chemins de désir » des équipes et de construire autour d'une source unique de vérité. Il met en garde contre l'outil connecté mais cloisonné (API, centralisation, contrôle d'accès par rôle, RGPD), puis montre comment brancher les assistants IA (Claude, ChatGPT, Gemini, Copilot) sur le SI via MCP, protocole créé par Anthropic fin 2024 et confié en décembre 2025 à une fondation hébergée par la Linux Foundation. Il termine sur trois pièges (tout refaire, changer de dépendance, négliger la maintenance) et une question pour les dirigeants : quelle partie de notre façon de travailler mérite un outil à sa mesure ?

## 4. Citations et noms
**Citations** :
- « Le coût de la frappe s'effondre ; celui de la réflexion demeure. », Didier Sampaolo
- « quelle partie de notre façon de travailler mérite un outil à sa mesure ? », Didier Sampaolo, question de conclusion

**Noms cités** :
- *Rapport DORA 2025 (Google)* : enquête sur près de 5 000 professionnels, 90 % utilisent l'IA au travail.
- *MCP (Anthropic, Linux Foundation)* : protocole pour brancher les assistants IA sur le SI, donné à une fondation en décembre 2025.
- *Claude, ChatGPT, Gemini, Microsoft Copilot* : assistants cités comme clients possibles du SI via MCP.
- *Chemins de désir* : concept d'urbanisme (sentiers tracés par l'usage), appliqué aux contournements des outils.
- *SSOT, RBAC, tests de mutation* : pratiques techniques recommandées pour un sur mesure maintenable.

## 5. Mots-clés
build vs buy, outils internes, coût total de possession, vérification, discovery, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - En revue de portefeuille, rouvrir les besoins aujourd'hui couverts par des tableurs ou des contournements : ce sont les meilleurs candidats au sur mesure assisté par l'IA.
  - Le goulot n'est plus le développement mais la discovery : prévoir du temps d'observation du travail réel avant de lancer un outil interne.
  - Exiger dès le départ tests automatisés, source unique de vérité et exposition par API ou MCP, sinon le sur mesure devient la dette de demain.
  - Chiffrer la maintenance dans la décision, comme pour un produit.
- **Fiabilité** : chronique d'un prestataire (LVLUP) qui vend vraisemblablement du développement sur mesure ; un seul chiffre sourcé (DORA), aucun retour d'expérience client. Propos prudent et raisonnable, mais intéressé.
- **Maturité** : Tendance émergente : le retour du sur mesure pour les besoins métiers est largement discuté, encore peu documenté par des retours chiffrés.
- **Réutilisation** : article OCTO sur la discovery des outils internes (« chemins de désir ») ; présentation client sur le build vs buy à l'ère de l'IA ; citation pour un post LinkedIn.
