# IA agentique : jusqu'où déléguer sans perdre la maîtrise de son SI ?

**Référence** : Yaniv Adjedj (fondateur de Lamalo.ai), InformatiqueNews, 21 décembre 2026, tribune, https://www.informatiquenews.fr/ia-en-entreprise-deleguer-agents-maitrise-si-309665

**Axe** : Transformation des entreprises

## 1. L'idée clé
Le vrai coût de la délégation à des agents IA n'apparaît dans aucun tableau de bord : c'est le risque que l'entreprise ne sache plus faire elle-même ce qu'elle a délégué. Il faut donc doser l'autonomie de l'agent selon ce que l'équipe sait encore reprendre seule. Il faut aussi organiser la transmission aux juniors et présenter au comité de direction des indicateurs de maîtrise, pas seulement de performance.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Macif et Inria sur les dettes de l'IA](2026-11-30-alliancy-macif-inria-dettes-ia.md) (dette de compétences observée chez des développeurs), la fiche [Galicher sur le redémarrage après incident](2026-12-18-jdn-galicher-redemarrage-agent-incident.md) (la décision de reprise doit rester à l'organisation) et la fiche [Workday et les postes juniors](2026-12-08-silicon-workday-collectif-postes-juniors.md).
- **La capacité de reprise en main comme critère de décision** : l'autonomie de l'agent se règle selon ce que l'équipe sait encore faire sans lui, et pas seulement selon le gain et le risque d'erreur. Galicher traitait la décision de redémarrer. Ici, c'est la compétence humaine nécessaire pour reprendre.
- **Un exercice de panne chronométré** : rendre l'agent indisponible en environnement de test et mesurer le temps entre la détection et le rétablissement du service. C'est plus concret que les appels à la réversibilité des fiches précédentes.
- **Deux indicateurs pour le comité de direction** : le nombre de personnes capables de reprendre un service sans l'agent, et le nombre de jours que l'entreprise tiendrait si un fournisseur s'arrêtait.
- **Un « pacte de transmission » financé par un tiers** : entreprise, junior et financeur (État ou ordre professionnel), tutorat de deux heures par semaine, un ou deux juniors par mentor au maximum, évaluation à 18 mois puis à trois ans. La fiche Macif nommait la dette de compétences. Cette tribune propose un dispositif, présenté comme une piste à expérimenter.

## 3. Résumé
L'auteur part d'une distinction : un assistant répond, un agent agit (il modifie du code, lance des traitements, écrit en base). Une erreur se découvre donc après coup. Il cite deux cas vécus : un agent qui déclare un travail terminé alors que rien n'est enregistré, et un tableau de bord resté vert pendant des semaines alors que l'automatisme ne produisait plus rien. D'où une règle : aucune tâche n'est terminée sans preuve, ce qui suppose un harnais de tests et de contrôles. Il signale que sa propre équipe a multiplié sa vélocité par cinq entre janvier et novembre 2026. Mais il rappelle l'étude METR de 2025 : 16 développeurs expérimentés ont été environ 19 % plus lents avec les outils IA de l'époque, tout en se croyant plus rapides. Un ROI fondé sur les seules heures économisées serait donc trop flatteur, car il oublie la supervision, la vérification, la remise en état et le maintien des compétences. Deuxième temps, la « dette de compétences ». Avec les « ironies de l'automatisation » de Lisanne Bainbridge (1983), il rappelle que plus un système est fiable, moins on sait reprendre la main. Or les premières tâches confiées aux agents (corriger une anomalie, écrire un test, lire des journaux d'erreurs) sont celles qui forment les débutants. Il raconte aussi qu'un fournisseur a retiré un modèle et arrêté un automatisme, ce qui a été long à détecter puis à réparer. Troisième temps, la méthode. Il faut hiérarchiser les opérations par gain et par conséquence d'erreur. Chez lui, restent humains la mise en production, les dépenses, les communications externes et les actions irréversibles. Avant de généraliser, il exige des droits limités, des traces lisibles, un retour arrière possible et un coupe-circuit, puis l'exercice de panne chronométré. Quatrième temps, le pacte de transmission : le junior observe, fait avec l'agent sous validation, puis refait seul. Le dispositif serait évalué sur la capacité à détecter les défauts d'un agent. L'auteur admet que sa viabilité économique reste à démontrer. Il conclut qu'il ne s'agit pas de déléguer moins, mais de préserver la liberté de décision de l'entreprise : qui saurait refaire telle opération critique demain matin ?

## 4. Citations et noms
**Citations** : la synthèse disponible ne permet pas de garantir une citation mot pour mot. À retenir, la question finale reformulée : « qui, dans l'entreprise, saurait la refaire demain matin ? », Yaniv Adjedj (formulation à vérifier sur la page avant réutilisation).

**Noms cités** :
- *Yaniv Adjedj* : auteur, fondateur de Lamalo.ai, ancien de la tierce maintenance applicative.
- *METR* : organisation de recherche, étude de 2025 sur 16 développeurs expérimentés (environ 19 % plus lents avec l'IA, en se croyant plus rapides). L'auteur précise que METR juge plausible que les outils récents fassent mieux.
- *Lisanne Bainbridge* : ergonome, « ironies de l'automatisation » (1983), fondement de l'argument sur l'érosion des compétences.
- *Dette de compétences* : concept de l'auteur pour l'érosion des savoir-faire délégués, invisible au bilan.
- *Pacte de transmission* : dispositif proposé de tutorat financé pour former les juniors malgré les agents.

## 5. Mots-clés
dette de compétences, talents juniors, supervision humaine, gouvernance des agents, réversibilité, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Pour chaque processus confié à un agent, désigner qui sait le refaire à la main, et tester la reprise par un exercice de panne chronométré.
  - Ajouter au tableau de bord d'un produit agentique des indicateurs de maîtrise (personnes capables de reprendre, autonomie en cas d'arrêt du fournisseur), à côté des gains.
  - Dans les équipes produit et tech, protéger les tâches formatrices des juniors : faire, puis refaire sans assistance, avant de déléguer à l'agent.
  - Considérer qu'une tâche n'est terminée qu'avec une preuve (tests, contrôles) : c'est une exigence de conception du produit agentique.
- **Fiabilité** : tribune d'un fondateur de start-up IA, retours d'expérience non vérifiables (vélocité multipliée par cinq sans méthode, incidents anonymes). L'étude METR est citée sans lien. Le pacte de transmission est une proposition, non testée. Le propos reste mesuré et reconnaît ses limites.
- **Maturité** : Tendance émergente : la dette de compétences et la réversibilité des agents reviennent dans plusieurs sources. Les indicateurs et le pacte proposés restent au stade de l'idée.
- **Réutilisation** : post LinkedIn « Qui saurait le refaire demain matin ? » ; table ronde sur les juniors et l'IA ; présentation client DSI sur les indicateurs de maîtrise d'un SI agentique.
