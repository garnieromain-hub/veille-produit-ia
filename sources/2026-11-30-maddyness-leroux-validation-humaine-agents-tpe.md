# Agents IA dans les TPE : où placer la validation humaine ?

**Référence** : Sébastien Leroux (créateur de KIWI, chez nammu), Maddyness, 27 novembre 2026, tribune, https://www.maddyness.com/2026/11/27/agents-ia-tpe-validation-humaine/

**Axe** : IA appliquée au produit

## 1. L'idée clé
Dans une petite entreprise, la validation humaine des agents IA ne doit ni tout couvrir ni se réduire à une case « Autorisez-vous cette action ? » : elle doit porter sur les actions qui engagent l'entreprise ou sont difficiles à défaire, présenter les éléments précis de la décision et être imposée par le logiciel, pas par une consigne au modèle. L'autonomie utile se mesure à la capacité de comprendre, d'arrêter et de reprendre la main.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Haentjens](2026-11-27-itsocial-haentjens-hyperpersonnalisation-logiciel.md) (niveaux consulter, préparer, exécuter), la fiche [Camus](2026-11-13-octo-camus-agent-ou-comite.md) (validation explicite des envois clients et suppressions), la fiche [Thoughtworks Radar](2026-11-19-thoughtworks-radar-vol35.md) (« human-in-the-loop theater ») et la fiche [MTP sur les quatre niveaux d'autonomie](2026-11-19-mtp-quatre-niveaux-autonomie-ia.md).
Redite largement de ces fiches (préparer n'est pas exécuter, valider les actions irréversibles, refuser la validation de façade). Apports propres :
- **Le point de vue de l'utilisateur sans équipe** : un indépendant n'a personne pour surveiller ses automatisations, donc le temps de contrôle doit être compté dans le coût de l'outil. C'est un argument de TCO que les fiches précédentes, centrées sur les grandes organisations, ne posent pas.
- **Un test d'achat simple** : observer ce qui bloque un envoi et ce que l'utilisateur peut refuser ; une démonstration de refus renseigne autant qu'une démonstration réussie. Critère utile pour évaluer un produit agentique.
- **Le contenu externe ne commande pas** : une instruction trouvée dans un email ou une page web ne doit pas déclencher d'action, ce qui traduit en langage de TPE la protection contre l'injection de prompt.

## 3. Résumé
L'auteur part d'un constat : les agents IA peuvent automatiser beaucoup de tâches dans une TPE (rédiger une réponse client, préparer un devis, mettre à jour une fiche dans l'outil commercial), mais certaines actions doivent rester sous contrôle humain. Il distingue d'abord la préparation d'une action de son exécution : un brouillon n'engage rien, un envoi ou un devis transmis engagent l'entreprise. Demander une confirmation pour tout viderait la validation de son sens ; il faut réserver l'examen strict aux envois externes, aux engagements commerciaux et aux suppressions importantes. Ensuite, la validation doit être éclairée : l'utilisateur doit voir le destinataire, le contenu, les montants ou la portée d'une modification, pas une simple fenêtre d'autorisation. Troisième point : la sécurité doit être appliquée par le programme et non confiée à une consigne donnée à l'IA, et les instructions contenues dans un email ou une page web ne doivent pas déclencher d'action. Pour juger un produit, il propose de regarder ce qui bloque un envoi et ce que l'on peut refuser. Enfin, la supervision continue : l'historique doit montrer ce qui a été proposé, validé, exécuté ou a échoué, et permettre de corriger. Il conseille de commencer par un processus limité et d'élargir la délégation selon les corrections nécessaires et le temps de contrôle, qui fait partie du coût. Conclusion : pour une petite entreprise, l'autonomie utile se mesure à la capacité de comprendre, d'arrêter et de reprendre la main. Aucun chiffre dans la tribune.

## 4. Citations et noms
**Citations** :
- « Un indépendant n'a pas une équipe dédiée pour surveiller ses automatisations. », Sébastien Leroux
- « Le temps de surveillance fait partie du coût de l'outil. », Sébastien Leroux
- « Une démonstration de ce refus renseigne autant sur le produit qu'une démonstration réussie. », Sébastien Leroux

**Noms cités** :
- *Sébastien Leroux* : auteur, créateur de KIWI.
- *KIWI, nammu* : produit de l'auteur et structure qui le porte ; l'article ne les décrit pas, mais évoque des agents qui rédigent des emails, préparent des devis et gèrent des fiches commerciales.

## 5. Mots-clés
autonomie des agents, conception de produits IA, agents IA, sécurité, traçabilité, coût total de possession

## Lecture CPO
- **Implications** :
  - Pour un produit agentique destiné aux petites structures, concevoir l'écran de validation comme un récapitulatif décisionnel (destinataire, contenu, montant, portée), pas comme une confirmation générique.
  - Faire appliquer les garde-fous par le code (blocages, listes d'actions sensibles), pas par le prompt, et traiter tout contenu entrant comme non fiable.
  - Exposer un historique proposé, validé, exécuté, échoué, avec possibilité d'annuler : c'est une fonctionnalité produit, pas un journal technique.
  - En démonstration commerciale ou en évaluation d'outil, montrer et tester les refus.
- **Fiabilité** : tribune d'un éditeur qui vend un outil à agents pour TPE ; argumentation de bon sens, sans retour d'usage ni chiffre. Pas de conflit d'intérêts flagrant, mais le propos valorise implicitement les choix de son produit.
- **Maturité** : Pratique établie : les principes (préparer avant d'exécuter, validation sur les actions irréversibles, traçabilité) font désormais consensus chez les praticiens.
- **Réutilisation** : post LinkedIn sur « le temps de surveillance fait partie du coût de l'outil » ; grille d'évaluation d'un produit agentique en présentation client ; à citer en complément de Haentjens et Thoughtworks dans un article OCTO sur la validation humaine.
