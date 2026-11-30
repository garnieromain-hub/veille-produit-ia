# Inférences des IA : faut-il croire aux garanties de confidentialité des sous-traitants ? (spoiler : non)

**Référence** : Reynald Fléchaux, IT for Business, 29 novembre 2026, article d'analyse (d'après l'enquête de Dragos publiée le 19 novembre, Reuters, et les communications de MiniMax, OpenRouter, Atlas Cloud et Notion), https://www.itforbusiness.fr/inference-ia-confidentialite-sous-traitants-zdr-110457

**Axe** : IA appliquée au produit (Portefeuille numérique)

## 1. L'idée clé
Un engagement contractuel de confidentialité, zéro rétention (ZDR) compris, ne vaut pas preuve : choisir un hébergeur américain pour un modèle chinois ne garantit ni que les données restent aux États-Unis, ni qu'elles ne sont pas extraites. Les entreprises doivent dissocier le choix du modèle de celui de son environnement d'exécution, vérifier techniquement le circuit de leurs requêtes, et, pour les usages sensibles, réinternaliser l'inférence.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Solutions Numériques sur OpenRouter et les vols de conversations](2026-11-24-solutions-numeriques-openrouter-vols-conversations.md), qui couvrait déjà l'enquête Dragos (deux millions de requêtes leurres, 125 points d'accès privés de ZDR, lien ouvert 24 jours plus tard sur Feishu), et la fiche [JDN, comparatif des inférenceurs souverains](2026-11-20-jdn-comparatif-inferenceurs-souverains.md). Largement une redite de la première ; apports :
- **MiniMax nommé et sa réponse** : plus de la moitié des URL de test consultées ensuite, environ deux tiers sous engagement de non-conservation ; le 24 novembre, MiniMax reconnaît que son système de surveillance de sécurité extrayait et ouvrait les URL des requêtes, par défaut, y compris sous ZDR. La fiche précédente ne nommait pas le laboratoire chinois : ici, la fuite vient d'un mécanisme de sécurité du concepteur, pas d'un pirate.
- **La chaîne de sous-traitance cartographiée** : MiniMax confirme avoir reçu des requêtes via Novita, StreamLake et Atlas Cloud ; Dragos a reconstitué environ 2 000 circuits, dont plusieurs centaines passent par des systèmes non identifiés, et certaines données sont allées chez des entreprises absentes du circuit annoncé.
- **La clause qui dit tout** : l'article 2.4 de l'accord de traitement d'OpenRouter (mis à jour le 26 août) précise que la qualification ZDR ne constitue pas une garantie sur le respect des engagements par le fournisseur. La garantie repose sur la déclaration du fournisseur.
- **Un second cas indépendant, Notion** : début novembre, compromission de son sous-traitant d'IA Fireworks AI, transcriptions exposées pour moins de 1 % des espaces de travail, fonctionnalité désactivée. Le risque touche aussi un éditeur SaaS grand public, pas seulement les routeurs.
- **La réinternalisation comme réponse** : Atlas Cloud cesse de passer par l'API officielle de MiniMax et héberge lui-même, en se faisant tester quatre fois par jour ; l'auteur y voit l'accélération d'un mouvement des grandes organisations motivé par la confidentialité, pas seulement le coût.

## 3. Résumé
L'article pose d'emblée le constat : passer par un prestataire américain pour exploiter un modèle chinois ne garantit pas que les données restent aux États-Unis, et la ZDR ne garantit pas l'absence de stockage d'éléments extraits des prompts. Il raconte l'expérimentation de HD Moore, directeur de la recherche de Dragos : de juillet à novembre, près de deux millions de requêtes contenant des marqueurs uniques (URL, identifiants AWS), dont toute réutilisation prouve une consultation. Les résultats, publiés le 19 novembre, visent MiniMax : plus de la moitié des URL consultées, environ deux tiers sous engagement de non-conservation, et, selon Reuters, une URL réapparue 24 jours après dans Feishu (ByteDance), ouverte par six terminaux à Pékin et Shanghai en deux minutes. L'auteur décrit ensuite la chaîne : une partie des requêtes passe par OpenRouter, qui choisit les fournisseurs selon le prix, la performance ou les garanties ; certains fournisseurs ne font pas tourner le modèle et retransmettent à d'autres, voire au concepteur ; MiniMax confirme trois intermédiaires ; Dragos cartographie environ 2 000 circuits. Il ajoute le cas Notion et Fireworks AI. MiniMax répond le 24 novembre (mécanisme désactivé, URL supprimées, pas de preuve de divulgation de conversations complètes). OpenRouter, dont le contrat exclut toute garantie, retire trois fournisseurs, suspend 125 points d'accès ZDR et promet des vérifications techniques régulières ; Atlas Cloud réinternalise. Conclusion : un contrat ne vaut pas preuve, il faut séparer modèle et environnement d'exécution, vérifier les circuits, et la réinternalisation de l'inférence sensible pourrait s'accélérer.

## 4. Citations et noms
**Citations** :
- Clause 2.4 de l'accord de traitement des données d'OpenRouter, citée par l'article : la qualification ZDR « ne constitue pas une garantie d'OpenRouter quant au respect de ces engagements par le fournisseur du modèle ».

**Noms cités** :
- *Dragos* : société américaine de cybersécurité, auteure de l'enquête par requêtes leurres.
- *HD Moore* : directeur de la recherche de Dragos, qui a mené l'expérimentation.
- *MiniMax* : start-up chinoise d'IA générative (modèles en poids ouverts), dont le système de sécurité ouvrait les URL des requêtes.
- *OpenRouter* : routeur américain d'accès à des centaines de modèles, dont le contrat exclut la garantie du ZDR.
- *Novita, StreamLake, Atlas Cloud* : intermédiaires par lesquels MiniMax a reçu des requêtes ; Atlas Cloud réinternalise ensuite l'hébergement.
- *Reuters* : a relevé l'URL réapparue dans Feishu.
- *ByteDance, Feishu* : maison mère de TikTok et son logiciel collaboratif, où une URL test a été ouverte.
- *Notion, Fireworks AI* : éditeur collaboratif et son sous-traitant d'IA compromis début novembre.
- *Zero Data Retention (ZDR)* : engagement de non-conservation, mis en défaut.
- *Canary tokens* : marqueurs uniques dont la réutilisation prouve la consultation.

## 5. Mots-clés
sécurité, confidentialité des données, dépendance fournisseur, chaîne d'approvisionnement logicielle, infrastructure IA

## Lecture CPO
- **Implications** :
  - Dans le portefeuille des fournisseurs d'IA, inventorier qui exécute réellement chaque modèle (pas seulement qui le vend) et exiger de pouvoir fixer l'hébergeur final.
  - Ajouter aux audits fournisseurs des tests techniques par leurres, plutôt que de se fier aux attestations contractuelles.
  - Classer les cas d'usage par sensibilité : l'inférence sensible justifie un hébergement interne ou dédié, même plus cher.
  - Vérifier aussi les sous-traitants d'IA des éditeurs SaaS utilisés (cas Notion), pas seulement les API appelées directement.
- **Fiabilité** : article d'un journaliste IT qui relaie l'enquête de Dragos (société de sécurité, intéressée à montrer des menaces, mais méthode par leurres vérifiable), Reuters et les communiqués des acteurs. Chiffres attribués ; l'enquête d'origine n'a pas été lue pour cette fiche.
- **Maturité** : Signal faible : premier cas documenté à cette échelle, mais il touche une pratique répandue (routeurs, revendeurs et sous-traitants d'inférence) et provoque déjà des changements chez OpenRouter et Atlas Cloud.
- **Réutilisation** : post LinkedIn « La ZDR est une déclaration, pas une garantie » avec la clause 2.4 ; présentation client DSI ou RSSI sur la chaîne d'inférence comme chaîne de sous-traitance, en croisant avec la fiche Solutions Numériques ; article OCTO sur la réinternalisation de l'inférence sensible.
