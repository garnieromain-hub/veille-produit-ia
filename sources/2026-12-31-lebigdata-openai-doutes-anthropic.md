# OpenAI peut-elle profiter des doutes autour d'Anthropic pour convaincre les entreprises ?

**Référence** : Mariano R., LeBigData.fr, 30 décembre 2026, article (s'appuie sur le Doha Forum, le dossier S-1 d'Anthropic, le Financial Times et The Information), https://www.lebigdata.fr/openai-profite-doutes-anthropic-entreprises

**Axe** : Portefeuille numérique (Investissement tech)

**Avertissement** : cette fiche a été rédigée par un modèle d'IA développé par Anthropic, l'une des deux entreprises comparées dans l'article. Les chiffres sont repris de LeBigData.fr, sans interprétation ajoutée ; Romain doit les relire avant toute réutilisation publique.

## 1. L'idée clé
Les doutes sur la maîtrise des données chez Anthropic ne profitent pas mécaniquement à OpenAI : les deux fournisseurs exposent les données internes des entreprises au même risque de dépendance. Changer de prestataire ne supprime pas la dépendance technique ; seule une architecture réversible (orchestration multi-fournisseurs, modèles ouverts quand c'est pertinent) la réduit.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [OpenAI ralentit au T4 2026](2026-12-29-lebigdata-openai-ralentissement-ipo.md) (même autrice, même média : ralentissement d'OpenAI et conseil de tester un second fournisseur), la fiche [Dépendance aux fournisseurs d'IA : le modèle n'est pas la bonne couche](2026-12-25-cio-brero-dependance-fournisseurs-ia.md) et la fiche [Crunchbase sur l'IPO d'Anthropic](2026-11-19-crunchbase-anthropic-ipo-chiffres-cles.md).
En grande partie une redite de la fiche du 29 décembre (mêmes chiffres OpenAI, même conseil de réversibilité) ; apports :
- **Le second fournisseur n'est pas une protection en soi** : la fiche précédente conseillait de tester un second fournisseur ; celle-ci précise que passer d'Anthropic à OpenAI déplace la dépendance sans la supprimer.
- **La critique de Kai-Fu Lee** (01.AI, Doha Forum, 5 et 6 décembre 2026) contre la remise de données propriétaires aux applications d'Anthropic et d'OpenAI, présentée comme une critique de la maîtrise des données et non de la qualité des modèles.
- **Un tableau comparatif avec niveau de vérification** : Anthropic (documents SEC : 81 Md$ de rythme annualisé non audité au 31 octobre, 33,2 Md$ facturés sur neuf mois, 567 M$ de perte d'exploitation au troisième trimestre) contre OpenAI (presse non auditée : environ 50 Md$ annualisés, 13,5 Md$ de perte au troisième trimestre actions incluses, environ 35 Md$ de chiffre d'affaires 2026 estimé).
- **Le coût total de l'option « modèle ouvert en interne »** : cartes graphiques, hébergement, intégration, supervision et sécurité sur plusieurs trimestres ; un modèle gratuit à la licence peut revenir cher.

## 3. Résumé
L'article part de deux faits : l'intervention de Kai-Fu Lee au Doha Forum, qui critique la remise de données propriétaires aux applications d'Anthropic et d'OpenAI, et le ralentissement commercial d'OpenAI rapporté par le Financial Times le 28 décembre. Il décrit ensuite un Anthropic fragilisé sur la confiance malgré son entrée au Nasdaq le 19 novembre 2026 : l'autrice souligne que Claude Code accède directement aux dépôts de code et que chaque requête passe par une infrastructure externe, tout en rappelant la traction du dossier S-1 (plus de 11 900 grands clients, 81 Md$ de rythme annualisé non audité). Elle explique pourquoi OpenAI peine à capter ces clients : le problème de maîtrise des flux internes est le même chez lui, même si ChatGPT Enterprise a des atouts (gestion centralisée des droits, habitudes des salariés, connecteurs natifs) ; il faudrait des preuves auditées en production. Troisième temps, l'architecture : héberger des modèles ouverts garde les données dans le périmètre et nourrit ses propres évaluations, mais exige ingénieurs, gouvernance et maintenance, et ne couvre pas tous les besoins (cybersécurité, recherche avancée) ; une couche d'orchestration qui route les requêtes entre OpenAI, Anthropic et des moteurs ouverts protège les budgets et le pouvoir de négociation. Enfin, un tableau compare la rentabilité des deux acteurs, avec une mise en garde sur les chiffres non audités ; un post relaie que la SEC a posé de nombreuses questions à Anthropic sur ses accords de calcul. Conclusion : tester chaque modèle sur ses propres données, mesurer le coût réel par requête, vérifier les clauses de conservation, prévoir la réversibilité, et se demander si l'infrastructure peut changer de fournisseur en quelques jours.

## 4. Citations et noms
**Citations** :
- « Changer simplement de prestataire ne supprime donc pas votre dépendance technique », LeBigData.fr
- « Aucun rythme annualisé ne remplace des comptes trimestriels audités », LeBigData.fr

**Noms cités** :
- *Anthropic, Claude Code* : fournisseur au centre des doutes sur l'accès aux données (voir avertissement).
- *OpenAI, ChatGPT Enterprise* : concurrent qui pourrait capter les clients, sans résoudre le même problème.
- *Kai-Fu Lee (01.AI)* : critique de la remise de données propriétaires aux laboratoires, au Doha Forum (transcription publiée par le CCG).
- *Financial Times* : source du ralentissement et des pertes d'OpenAI.
- *The Information, Liquid (post X)* : source relayée sur les questions de la SEC à Anthropic.
- *SEC (dossier S-1)* : source des chiffres d'Anthropic.

## 5. Mots-clés
dépendance fournisseur, réversibilité, gouvernance des données, modèles ouverts, routage de modèles, introduction en bourse

## Lecture CPO
- **Implications** :
  - Pour une DSI qui arbitre entre fournisseurs de modèles : évaluer le risque sur les flux de données internes et la réversibilité, pas seulement sur la santé financière du fournisseur.
  - Dans le portefeuille : financer une couche d'orchestration multi-modèles comme actif transverse plutôt qu'un contrat unique par fournisseur.
  - Chiffrer l'option modèle ouvert en coût total sur plusieurs trimestres avant de la présenter comme une économie.
- **Fiabilité** : média de vulgarisation qui compile des sources de seconde main ; l'article distingue honnêtement chiffres audités et non audités. Le titre parle de « doutes » sans les étayer au-delà de la critique de Kai-Fu Lee et d'un post sur les questions de la SEC. Conflit d'intérêts de la rédaction de la fiche signalé en tête.
- **Maturité** : Tendance émergente : la réversibilité entre fournisseurs de modèles devient un conseil récurrent, mais peu d'entreprises documentent une bascule réelle.
- **Réutilisation** : présentation client DSI sur la stratégie multi-fournisseurs (avec la fiche Brero) ; table ronde investissement tech sur la comparaison des deux laboratoires après l'IPO d'Anthropic.
