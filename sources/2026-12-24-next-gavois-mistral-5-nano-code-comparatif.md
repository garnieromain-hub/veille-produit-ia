# Mistral 5 Nano pour coder : notre comparatif maison face à Opus 5.5 et GPT-6.1 Terra

**Référence** : Sébastien Gavois, Next, 23 décembre 2026, test comparatif, https://next.ink/275296/mistral-5-nano-pour-coder-notre-comparatif-maison-face-a-opus-5-5-et-gpt-6-1-terra/

**Axe** : IA appliquée au produit (Investissement tech)

> **Fiche partielle** : l'article est réservé aux abonnés à partir d'environ la moitié (« Il reste 54 % de l'article à découvrir »). La fiche porte sur la partie gratuite : présentation, protocole, matériel et résultats aux benchmarks publics. Les tests maison (Rust piégé, assembleur, VPS, recherche et scripts) et la conclusion n'ont pas été lus ; seuls leurs intertitres sont visibles.

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude ; Claude Opus 5.5 fait partie des modèles comparés. Les chiffres sont repris tels que publiés par Next.

## 1. L'idée clé
Mistral 5 Nano, modèle à poids ouverts qu'on peut faire tourner sur un seul GPU loué, « n'a pas à rougir » face à Claude Opus 5.5 et GPT-6.1 Terra pour coder : sur les benchmarks publics du protocole de Next, il fait quasiment jeu égal avec eux.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [protocole de test de Next](2026-12-09-next-gavois-protocole-test-ia-code.md) (même auteur, méthode sans résultats) et la fiche [Mistral 5 chez IT for Business](2026-12-21-itforbusiness-mistral-5-nano-flash.md) (chiffres fournis par Mistral et par Artificial Analysis).
- **Une première mesure indépendante de Nano en local** : HumanEval 98,17 % (autant que GPT-6.1 Terra, contre 99,39 % pour Opus 5.5), HumanEval+ 93,9 % (94,51 % et 95,12 %), MultiPL-E Rust 95,51 % (98,08 % et 93,59 %). Moyenne : 95,86 % pour Nano, 96,03 % pour Opus 5.5, 96,92 % pour GPT-6.1 Terra. La fiche IT for Business reprenait les chiffres de l'éditeur ; ici, c'est un média qui mesure lui-même.
- **Le coût d'un déploiement local devient concret** : poids de plus de 60 Go en MXFP4, une RTX Pro 6000 Blackwell de 96 Go louée sur Vast.ai (environ 1,3 à 1,5 dollar de l'heure selon l'auteur en commentaire), environ 80 tokens par seconde. Un ordre de grandeur utile pour comparer avec une API.
- **Premier résultat du protocole Next** : le protocole annoncé le 8 décembre sert ici pour la première fois. Seul ce que les benchmarks publics mesurent est en accès libre, alors que ces jeux sont exposés à la contamination, comme l'auteur le rappelait lui-même.
- Limite : la partie qui ferait la différence (les tests maison, dont le Rust piégé, où Nano « identifie la contradiction » mais voit « son extension échoue[r] de peu ») est réservée aux abonnés.

## 3. Résumé
L'article rappelle l'annonce par Mistral de deux modèles à poids ouverts de cinquième génération : Flash (422 milliards de paramètres, mixture of experts avec 24 milliards actifs) et Nano (95 milliards, 7 milliards actifs). Next choisit Nano et lui applique son protocole de test du code en local. Côté installation, les poids en MXFP4 dépassent 60 Go ; l'auteur loue une NVIDIA RTX Pro 6000 Blackwell de 96 Go sur Vast.ai et utilise vLLM dans une version récente, avec la configuration recommandée par Mistral. Viennent les benchmarks publics, présentés comme un « jeu égal » avec Opus 5.5 et GPT-6.1 Terra : quelques dixièmes à un point d'écart sur HumanEval et HumanEval+, et Nano devant Opus 5.5 sur Rust (MultiPL-E). La partie gratuite s'arrête sur le premier test maison : Nano repère la contradiction volontaire de l'exercice Rust, mais échoue de peu sur l'extension. La suite (assembleur et mini-OS bootables, installation d'un VPS, recherche et scripts, conclusion) est réservée aux abonnés. En commentaire, l'auteur ajoute environ 80 tokens par seconde sur la carte louée et des tarifs d'API Mistral d'environ 0,105 dollar par million de tokens en entrée et 0,3 dollar en sortie.

## 4. Citations et noms
**Citations** :
- Mistral 5 Nano « n'a pas à rougir de ses concurrents », Sébastien Gavois
- « Mistral 5 Nano identifie la contradiction sur Rust, son extension échoue de peu », intertitre de l'article

**Noms cités** :
- *Mistral AI (Mistral 5 Nano, Mistral 5 Flash)* : éditeur des modèles à poids ouverts testés.
- *Claude Opus 5.5 (Anthropic), GPT-6.1 Terra (OpenAI)* : modèles fermés de comparaison.
- *HumanEval, HumanEval+, MultiPL-E* : benchmarks publics de génération de code utilisés dans le protocole.
- *NVIDIA RTX Pro 6000 Blackwell, Vast.ai, vLLM* : carte, plateforme de location de GPU et moteur d'inférence utilisés pour le test local.

## 5. Mots-clés
evals, benchmark, modèles ouverts, agents de code, coûts des tokens, souveraineté

## Lecture CPO
- **Implications** :
  - Pour les équipes qui codent avec l'IA, un modèle ouvert hébergé sur un seul GPU loué devient une option crédible face aux modèles fermés, au moins sur les tâches couvertes par les benchmarks publics : à intégrer dans l'arbitrage coût, confidentialité et dépendance fournisseur.
  - Ne pas décider sur HumanEval seul : l'écart entre modèles se joue sur les tâches réalistes (les tests maison de Next), qui ne sont pas en accès libre ici. Une équipe doit construire ses propres evals sur ses cas.
  - Le coût horaire d'un GPU loué (1,3 à 1,5 dollar) et le débit (80 tokens par seconde) permettent d'esquisser un business case entre hébergement interne et API.
- **Fiabilité** : média indépendant, protocole publié à l'avance, mesures faites par la rédaction. Mais les benchmarks présentés sont publics et sujets à contamination, la partie la plus discriminante est payante, et les chiffres de débit et de prix viennent des commentaires de l'auteur, pas de l'article.
- **Maturité** : Tendance émergente : un modèle ouvert sur un seul GPU rivalise avec les modèles fermés sur les benchmarks publics, mais ni les tests réalistes ni la production ne le confirment encore dans la partie lue.
- **Réutilisation** : table ronde sur le choix fermé ou ouvert pour le code (à croiser avec la fiche IT for Business) ; post LinkedIn sur « le jeu égal aux benchmarks ne dit pas tout, construisez vos evals ». Lire la partie abonnés avant toute citation des tests maison.
