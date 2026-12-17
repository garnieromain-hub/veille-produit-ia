# La Clause de Souveraineté Ultime : un bon mécanisme contractuel, une promesse à tester

**Référence** : Iona George, Blog OCTO (OCTO Talks !), 16 décembre 2026, article d'analyse, https://blog.octo.com/la-clause-de-souverainete-ultime--un-bon-mecanisme-contractuel-une-promesse-a-tester

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
La Clause de Souveraineté Ultime de Clever Cloud traite un risque que les critères habituels ignorent : ce que devient un fournisseur souverain après son rachat par un acteur non européen. Elle oblige le fournisseur à écrire, avant la crise, ce qu'il fera le jour où elle survient. C'est un bon mécanisme, mais il n'a jamais été activé, donc il faut le tester.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Galicher, réversibilité](2026-12-14-alliancy-galicher-reversibilite-secteur-public.md) (« une clause de réversibilité est une promesse ; un exercice de sortie réussi en est la preuve »), la fiche [CNAF, Linux, Oracle et VMware](2026-12-09-itforbusiness-cnaf-linux-oracle-vmware.md) (risque de « kill switch » pondéré à 15 % dans les achats) et le discours dominant qui juge la souveraineté sur une photo du fournisseur (hébergement, siège, capital).
- **Distinguer réversibilité et continuité** : la réversibilité couvre une sortie voulue, dont le client choisit le calendrier. La continuité couvre une rupture subie, décidée ailleurs, par exemple lors d'un rachat. Les autres fiches parlaient surtout de réversibilité.
- **Ajouter le temps aux critères de souveraineté** : SecNumCloud et les critères de l'ANSSI répondent à la question « qui est ce fournisseur aujourd'hui ? », pas à son évolution. La clause vise ce trou.
- **Une dépendance qui tient à l'exploitation, pas seulement aux données** : la clause transfère des composants logiciels, des scripts de déploiement et des procédures d'exploitation à un bénéficiaire public désigné, sans open source du code ni remise des secrets de production.
- **Le coût pour le fournisseur comme gage de crédibilité** : en acceptant la clause, le fournisseur renonce en partie à faciliter une future revente, ce qui rend le signal crédible. C'est une lecture économique du contrat, rare dans les fiches souveraineté.
- **Trois questions ouvertes** : l'opposabilité face à un acquéreur étranger, le rapport de force procédural et les moyens réels du bénéficiaire désigné pour agir dans l'urgence.

## 3. Résumé
L'article part d'un cas : en 2023, un éditeur français de gestion de données, présent depuis plus de quinze ans, est racheté par un fonds américain, et ses clients découvrent que leur contrat ne protégeait pas leur souveraineté dans la durée. En juin 2026, Clever Cloud annonce une clause, présentée à VivaTech : en cas de changement de contrôle au profit d'une entité non européenne, des droits de continuité définis à l'avance deviennent exerçables automatiquement, « sans formalité ni approbation externe ». Ils bénéficient à un bénéficiaire public désigné (administration, collectivité, établissement ou opérateur public européen), qui peut mandater un opérateur européen habilité. L'autrice détaille ensuite ce qui est couvert (composants, scripts, procédures) et ce qui ne l'est pas (code open source, clés, secrets de production). Pour elle, la vraie dépendance tient à la capacité d'exploiter la plateforme. Elle distingue la réversibilité (sortie voulue) de la continuité (rupture subie) et rappelle que les critères de l'ANSSI et SecNumCloud ne disent rien de l'avenir du fournisseur. Vient la tension : la clause n'a jamais été activée, et le précédent de 2023 concerne un autre acteur, antérieur à la clause ; son opposabilité, les délais procéduraux et les moyens du bénéficiaire restent incertains. L'article la juge malgré tout utile comme engagement de moyens et note que son coût pour le fournisseur la rend crédible. Il recommande aux clients d'exiger une information sur les changements d'actionnariat, la localisation des data centers, des centres d'exploitation et des accès distants, et de suivre ces clauses dans la durée. Il conclut qu'il reste à éprouver la robustesse de la réponse contractuelle.

## 4. Citations et noms
**Citations** :
- « La clause oblige le fournisseur à écrire, avant la crise, ce qu'il fera le jour où elle survient » (Iona George)
- La clause « se déclenche automatiquement, sans formalité ni approbation externe » (Iona George)
- « Reste encore à se poser la question de la robustesse de la réponse contractuelle » (Iona George)

**Noms cités** :
- *Iona George* : autrice, OCTO.
- *Clever Cloud* : hébergeur français, auteur de la Clause de Souveraineté Ultime annoncée en juin 2026.
- *VivaTech 2026* : salon où la clause a été présentée.
- *ANSSI* : agence dont les critères d'évaluation de la souveraineté sont couramment repris.
- *SecNumCloud* : qualification qui porte sur l'hébergement en Europe, le siège décisionnel et le contrôle du capital, mais pas sur l'évolution future du fournisseur.
- *Éditeur racheté en 2023* (non nommé) : cas d'origine, qui sert d'illustration mais pas de précédent d'activation.

## 5. Mots-clés
souveraineté, réversibilité, dépendance fournisseur, achats IT, continuité d'activité

## Lecture CPO
- **Implications** :
  - Ajouter dans les grilles d'achat cloud un critère de continuité en cas de changement de contrôle, distinct de la réversibilité.
  - Exiger contractuellement une information sur l'actionnariat et sur la localisation des data centers, des centres d'exploitation et des accès distants, et nommer quelqu'un pour la suivre.
  - Pour un produit critique, vérifier que la capacité d'exploitation (scripts, procédures) est récupérable, pas seulement les données.
- **Fiabilité** : analyse d'un cabinet de conseil (OCTO, maison de Romain) sur l'offre d'un tiers. L'article est prudent et signale lui-même que la clause n'a jamais été testée. Aucun chiffre ; l'analyse est juridique et stratégique.
- **Maturité** : Signal faible. La clause est unique sur le marché et n'a jamais été activée.
- **Réutilisation** : présentation client achats et DSI sur la différence entre réversibilité et continuité ; table ronde souveraineté avec les fiches Galicher et CNAF ; post LinkedIn « SecNumCloud dit qui est ton fournisseur aujourd'hui, pas qui il sera demain ».
