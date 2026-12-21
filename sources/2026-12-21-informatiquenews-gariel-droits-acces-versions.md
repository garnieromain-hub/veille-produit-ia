# IA et documents : avoir les bons droits d'accès ne garantit pas d'utiliser la bonne information

**Référence** : Charles-Etienne Gariel (CRO de Voltn, anciennement NetExplorer), InformatiqueNews, 18 décembre 2026, tribune libre, https://www.informatiquenews.fr/agent-ia-entreprise-droits-acces-versions-304157

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Un agent IA correctement autorisé peut quand même produire une réponse fausse s'il s'appuie sur une version périmée d'un document. Avant de confier des documents à un agent, l'entreprise doit savoir elle-même distinguer brouillons, versions validées et obsolètes, et imposer ces règles techniquement, au niveau de la plateforme documentaire.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Why your AI agent permission model might fail](2026-12-11-cio-filev-permissions-agents.md) (le risque n'est pas l'accès mais le partage) et la fiche [IT leaders: Skip the AI context layer at your peril](2026-12-11-cio-gross-couche-contexte-ia.md) (la « dette de contexte » qui produit de mauvaises actions).
- **Le droit d'accès ne dit rien de la validité** : là où Filev déplaçait le débat de la lecture vers le partage, Gariel le déplace vers la fraîcheur et le statut du document ; exemple du commercial dont l'offre reprend un catalogue tarifaire vieux de six mois.
- **La « bonne » version n'est pas toujours la plus récente** : selon la tâche, il faut un document validé plutôt qu'un brouillon plus récent ; d'où des documents de référence figés en lecture seule et l'archivage des anciennes versions.
- **La gouvernance documentaire au niveau de la plateforme, pas de l'agent** : pour pouvoir changer d'agent sans tout reconstruire, un argument de réversibilité appliqué aux documents.
- **L'erreur qui devient référence** : une synthèse produite par l'IA et validée sans contrôle peut à son tour alimenter d'autres utilisateurs ou agents. Sinon, c'est une redite de la couche de contexte et de la supervision humaine.

## 3. Résumé
Le chapeau pose le problème : une IA autorisée à consulter un document peut produire une réponse fausse à partir d'une information périmée, comme ce commercial dont l'assistant reprend les prix d'un ancien catalogue alors qu'une version à jour existe.
1. **Quelle version doit faire référence ?** Distinguer brouillons, documents validés et obsolètes, définir l'usage de chacun ; marquer les documents de référence comme validés et en lecture seule, archiver les anciennes versions. Une entreprise qui peine déjà à les distinguer ne pourra pas demander à l'IA de le faire.
2. **Ce qu'un agent peut consulter et modifier.** Définir ce qu'il peut lire, modifier ou publier, et sous quelle identité il agit (celle de l'utilisateur ou un compte dédié). Une restriction doit être imposée techniquement : une consigne dans la requête ne suffit pas. Les règles vivent dans la plateforme qui héberge les fichiers, pour pouvoir changer d'agent.
3. **Quand une erreur devient une référence.** Les documents générés deviennent des sources ; la validation humaine reste indispensable pour les documents engageants (contrats). Les journaux retracent les opérations mais ne garantissent ni l'exactitude des sources ni celle du résultat.
4. **Un changement d'échelle.** L'IA ne crée pas ces problèmes documentaires, elle les amplifie : un agent parcourt des milliers de fichiers en quelques instants et propage l'erreur.

## 4. Citations et noms
**Citations** :
- « Si elle peine déjà à les distinguer, elle aura bien du mal à demander à une IA de le faire à sa place », Charles-Etienne Gariel (à propos de l'entreprise et de ses versions de documents)
- « Une information périmée peut donc se retrouver exploitée dans de nombreux documents générés automatiquement », Charles-Etienne Gariel
- « Une consigne écrite dans la demande de l'utilisateur ne suffit pas. », Charles-Etienne Gariel

**Noms cités** :
- *Charles-Etienne Gariel* : auteur, CRO de Voltn.
- *Voltn (ex-NetExplorer)* : éditeur français de partage et stockage de fichiers ; cité seulement dans la notice d'auteur, l'offre n'est pas mise en avant dans le texte.

## 5. Mots-clés
agents IA, gouvernance des données, identité des agents, supervision humaine, réversibilité

## Lecture CPO
- **Implications** :
  - Pour tout agent branché sur une base documentaire, ajouter au cadrage la question « quelle version fait foi ? » : statut des documents (brouillon, validé, obsolète) comme prérequis, au même rang que les droits.
  - Mettre les garde-fous dans la plateforme (lecture seule, archivage, droits de publication), pas dans le prompt : critère de revue d'architecture.
  - Prévoir une validation humaine pour les productions engageantes et éviter que les sorties d'agents ne rejoignent les sources de référence sans contrôle.
  - Argument pour les DSI : la gouvernance documentaire est un chantier à mener avant l'agent, et elle protège la réversibilité entre fournisseurs d'agents.
- **Fiabilité** : tribune d'un dirigeant commercial d'un éditeur de gestion documentaire, qui a intérêt à placer la gouvernance au niveau de la plateforme de fichiers ; aucun chiffre ni cas client, mais un raisonnement simple et vérifiable.
- **Maturité** : Tendance émergente : la qualité du contexte des agents est un sujet installé ; la gestion des versions comme risque spécifique commence seulement à être formulée.
- **Réutilisation** : post LinkedIn « avoir le droit de lire ne veut pas dire lire la bonne version » (en diptyque avec Filev, « lire n'est pas partager ») ; présentation client sur les prérequis documentaires d'un agent ; thème « l'agent comme produit ».
