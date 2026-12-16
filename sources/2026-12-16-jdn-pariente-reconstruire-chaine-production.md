# L'IA écrit déjà le code : reconstruisons tout le reste

**Référence** : Chloé Pariente, Journal du Net, 15 décembre 2026, chronique (rubrique « AI Sisters »), https://www.journaldunet.com/intelligence-artificielle/1560399-l-ia-ecrit-deja-le-code-reconstruisons-tout-le-reste/

**Axe** : IA appliquée au produit

## 1. L'idée clé
Ce qui freine désormais les agents de code, ce ne sont ni les modèles ni les langages, mais les outils et les processus bâtis pour un rythme humain (Git, relecture ligne à ligne, intégration continue). Le chantier de 2027 est de reconstruire la chaîne de production : la suite de tests devient la spécification, la relecture humaine est dosée selon le risque, l'infrastructure est dimensionnée pour dix fois plus de changements.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Dompé, le goulot en amont et en aval du SDLC](2026-12-05-octo-dompe-goulot-amont-aval-sdlc.md) (contrôle selon le risque, validation continue), la fiche [Lesse, comment Anthropic construit du logiciel](2026-11-26-pragmatic-engineer-anthropic-lesse.md) et, le même jour, la fiche [Ducher, coder plus vite sans livrer plus vite](2026-12-16-jdn-ducher-coder-vite-livrer-vite.md). Sur le fond (le goulot n'est plus l'écriture), c'est une redite ; les apports sont ailleurs.
- **Un ordre de grandeur chez Anthropic** : de 2 500 modifications de code par jour en mai 2026 à plus de 30 000 en septembre. Les fiches précédentes parlaient du goulot sans chiffrer le volume.
- **Anthropic a remplacé sa gestion de versions** : sept ingénieurs pendant cinq mois pour un système maison, première relecture confiée à des agents, relecture humaine réservée aux changements à risque. C'est le premier cas cité où l'outil lui-même (et pas seulement le processus) est jugé obsolète.
- **Le langage n'est pas le levier** : les langages conçus pour l'IA (Zero de Vercel, NanoLang) resteront marginaux ; ce qui compte, ce sont des langages qui signalent les erreurs précisément, comme Rust (Bun réécrit en Rust en onze jours).
- **Le test comme « langage » de l'IA** : la suite de tests définit la condition de fin que l'agent doit prouver. C'est une prise de position plus tranchée que la « validation continue » de Dompé.

## 3. Résumé
L'autrice part d'un chiffre : chez Anthropic, les modifications de code quotidiennes passent d'environ 2 500 en mai 2026 à plus de 30 000 en septembre, et Git ressemble à un péage à une seule barrière. Dans « Le langage ne sera pas la révolution », elle écarte l'idée d'un langage conçu pour les agents : Zero (Vercel) et NanoLang (publié par un cofondateur de FreeBSD) resteront des curiosités. Le code de demain s'écrira en Python ou TypeScript, que les modèles connaissent bien, ou dans des langages qui signalent précisément les erreurs, comme Rust : Bun, racheté par Anthropic, a été réécrit en Rust en onze jours. Le « véritable langage » de l'IA est la suite de tests. Dans « Nos outils ont été conçus pour des humains, ils sont devenus le goulot d'étranglement », elle montre que Git, la relecture humaine de chaque ligne et l'intégration continue sont dimensionnés pour quelques modifications par jour. Anthropic a mobilisé sept ingénieurs pendant cinq mois pour bâtir son propre système de gestion de versions, confié la première relecture à des agents et réservé la relecture humaine aux changements à risque. Dans « Le chantier de 2027 se joue dans la chaîne de production », elle formule trois priorités : faire du test la spécification, doser la relecture humaine selon le risque, dimensionner le stockage, l'intégration continue et les règles de fusion pour absorber dix fois plus de changements. Elle conclut que les entreprises qui reconstruiront leur chaîne de vérification prendront de l'avance, et que ces organisations deviendront la norme d'ici deux ans.

## 4. Citations et noms
**Citations** :
- « Ce qui freine désormais l'IA, ce sont les outils et les process construits pour le rythme d'un humain. » (Chloé Pariente)
- « Le véritable langage de l'IA, c'est la suite de tests. » (Chloé Pariente)
- « Git a été conçu pour des équipes humaines qui livrent quelques modifications par jour. » (Chloé Pariente)

**Noms cités** :
- *Chloé Pariente* : autrice de la chronique « AI Sisters » du JDN (fonction non précisée dans l'article).
- *Anthropic* : cas central (volume de modifications, gestion de versions maison, rachat de Bun).
- *Git* : gestion de versions utilisée depuis vingt ans, jugée inadaptée au volume des agents.
- *Bun* : environnement d'exécution JavaScript racheté par Anthropic, réécrit en Rust en onze jours.
- *Rust* : langage cité pour la précision de ses messages d'erreur, utiles aux agents.
- *Zero (Vercel), NanoLang* : langages expérimentaux conçus pour l'IA, jugés marginaux.
- *Python, TypeScript* : langages que les modèles maîtrisent le mieux.

## 5. Mots-clés
goulot d'étranglement, vérification, agents IA, harnais agentique, qualité, productivité IA

## Lecture CPO
- **Implications** :
  - Faire des tests (critères d'acceptation exécutables) le livrable de spécification : le travail du PM et du PO se rapproche de l'écriture de la condition de fin que l'agent doit prouver.
  - Définir une politique de relecture selon le risque (quels changements exigent un humain), plutôt qu'une relecture systématique.
  - Inscrire au portefeuille un chantier d'outillage (intégration continue, stockage, règles de fusion) dimensionné pour un volume de changements multiplié par dix.
- **Fiabilité** : chronique d'opinion, autrice dont la fonction n'est pas précisée ; les chiffres d'Anthropic sont repris sans source explicite dans le résumé disponible, et un seul cas (une entreprise d'IA à la pointe) sert de base. La prédiction à deux ans est une opinion.
- **Maturité** : Tendance émergente : le déplacement du goulot vers la vérification est admis ; reconstruire l'outillage lui-même n'est fait que par des pionniers comme Anthropic.
- **Réutilisation** : post LinkedIn « Le véritable langage de l'IA, c'est la suite de tests » ; article OCTO sur le rôle du PO quand la spécification devient le test ; présentation client DSI sur le dimensionnement de la chaîne CI pour les agents.
