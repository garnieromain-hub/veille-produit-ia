# Salesforce : « Le monde physique reste un terrain vierge pour l'IA agentique »

**Référence** : Thierry Derouet, InformatiqueNews, 18 décembre 2026, analyse (à partir d'une démonstration de Salesforce le 17 décembre et des travaux de Salesforce AI Research), https://www.informatiquenews.fr/world-models-salesforce-glimpse-sharkninja-304183

**Axe** : IA appliquée au produit

## 1. L'idée clé
Salesforce et SharkNinja testent Glimpse, un assistant vidéo qui guide l'utilisateur d'une machine à café par la caméra de son smartphone : l'IA agentique sort de l'écran pour accompagner des gestes physiques. L'ambition est légitime, mais Glimpse n'est pas un World Model, ses effets sur le SAV ne sont pas établis, et il reste à prouver qu'il sait passer la main à un humain.

## 2. Ce qui est nouveau
**Par rapport à** : le discours dominant sur les agents, centré sur l'écran (navigateur, poste de travail, logiciels), et à la fiche [Relation client : et si l'on envoyait son IA discuter avec celle de son assureur ?](2026-12-18-informatiquenews-muse-agents-relation-client.md) du même auteur, qui traitait le service client par des agents conversationnels.
- **L'assistance visuelle en temps réel comme produit de service client** : l'assistant vérifie l'installation d'une pièce, montre un bouton, attend qu'un numéro de série soit dans le champ pour le lire ; testé chez des acheteurs américains de machines AutoBarista depuis le 14 décembre.
- **Une architecture pensée pour le coût** : les travaux BLIP-Live-Jev (16 décembre) confient l'observation continue à un modèle compact et ne sollicitent le raisonnement coûteux que lorsque la situation le justifie.
- **Une démystification** : l'auteur refuse l'étiquette World Model (ces modèles anticipent l'évolution d'un environnement, Glimpse reconnaît des composants) et rappelle que l'assistance visuelle existe déjà (TechSee, Google).
- **Des chiffres à double lecture** : 84 % d'utilité jugée par des testeurs internes sur près de 4 000 conversations, mais aucun effet démontré sur les appels au SAV ni sur les retours ; et 53,4 % de tâches réussies pour le meilleur assistant visuel dans un autre benchmark simulé de Salesforce (qui ne porte pas sur Glimpse).

## 3. Résumé
Salesforce teste avec SharkNinja l'IA agentique dans le monde physique. Lors de la conférence du 17 décembre, Glimpse guide un utilisateur qui prépare un cappuccino : il repère le fouet, vérifie son installation, montre le bouton de démarrage et lit le numéro de série quand il devient visible. L'assistant repose sur Gemini et une orchestration vidéo maison ; Salesforce ne revendique pas l'invention de l'assistance visuelle. L'auteur rappelle l'expérience en vision par ordinateur de Silvio Savarese, directeur scientifique, et BLIP-2 présenté en 2023, puis précise que Glimpse n'est pas un World Model au sens des travaux d'AMI Labs (Yann LeCun), de Meta ou de Google DeepMind. L'enjeu technique est de rendre la vision continue pertinente et peu coûteuse, d'où la séparation observation compacte / raisonnement à la demande de BLIP-Live-Jev. Le principe pourrait servir des techniciens de maintenance, voire des opérateurs à lunettes connectées, à condition que l'IA ne fasse pas exécuter un mauvais geste. Résultats : 84 % d'utilité sur près de 4 000 conversations de novembre, mais ni la baisse des appels au SAV ni celle des retours n'est établie ; un autre benchmark simulé plafonne à 53,4 % de réussite. Conclusion : l'ambition est légitime, il reste à démontrer que ces assistants savent reconnaître quand passer la main.

## 4. Citations et noms
**Citations** :
- « Le monde physique reste un terrain vierge pour l'IA agentique », propos attribué à Salesforce (titre de l'article)
- « Ni la réduction des appels au SAV ni celle des retours de produits ne sont encore établies. », Thierry Derouet

**Noms cités** :
- *Glimpse* : assistant vidéo de Salesforce, fondé sur Gemini, en test.
- *SharkNinja, AutoBarista* : fabricant partenaire et machine à café du test.
- *Silvio Savarese* : directeur scientifique de Salesforce, ancien professeur à Stanford.
- *Salesforce AI Research, BLIP-2, BLIP-Live-Jev* : travaux de recherche en vision ; le dernier sépare observation et raisonnement pour réduire les coûts.
- *Gemini (Google)* : modèle sous-jacent ; Google cité aussi pour son assistance multimodale.
- *TechSee* : acteur spécialisé de l'assistance visuelle, antériorité du concept.
- *World Models, AMI Labs (Yann LeCun), Meta, Google DeepMind* : approche dont l'auteur distingue Glimpse.

## 5. Mots-clés
agents IA, conception de produits IA, relation client, evals, coûts d'inférence, supervision humaine

## Lecture CPO
- **Implications** :
  - Pour les produits physiques (électroménager, équipements, maintenance), l'assistance vidéo devient une option de parcours de SAV à évaluer, avec un critère de succès métier (appels évités, retours) et pas seulement une note d'utilité.
  - Concevoir le passage de main à l'humain comme une fonctionnalité à part entière : c'est le point non démontré.
  - Le coût de la vision continue impose des choix d'architecture (modèle léger en veille, modèle lourd à la demande) qui relèvent de la conception produit.
- **Fiabilité** : analyse journalistique critique d'une démonstration d'éditeur ; chiffres fournis par Salesforce (testeurs internes, méthodologie non publique), que l'auteur met lui-même en perspective.
- **Maturité** : Signal faible : test limité aux États-Unis, sans résultat métier établi.
- **Réutilisation** : post LinkedIn « 84 % d'utilité, 0 preuve sur le SAV » (sur l'écart entre métrique d'usage et métrique métier) ; table ronde sur les agents hors écran ; thème « l'agent comme produit » (le passage de main comme exigence de conception).
