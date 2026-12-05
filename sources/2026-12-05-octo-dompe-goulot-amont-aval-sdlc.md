# Quand le code n'est plus le goulot d'étranglement : l'amont et l'aval du SDLC sous pression

**Référence** : Juliette Dompé, OCTO Talks (blog OCTO), 4 décembre 2026, article d'analyse, https://blog.octo.com/quand-le-code-nest-plus-le-goulot-detranglement--lamont-et-laval-du-sdlc-sous-pression

**Axe** : Product management (IA appliquée au produit)

## 1. L'idée clé
Quand des agents écrivent le code, le goulot se déplace vers l'amont (formuler l'intention produit de façon vérifiable) et vers l'aval (revue, intégration, validation). La réponse n'est ni plus de contrôles ni des pipelines plus rapides, mais une validation continue en deux boucles : contrôler chaque changement selon son risque, et surveiller la cohérence du système entier.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [LeadDev sur la revue de code par les agents](2026-11-25-venturebeat-leaddev-revue-code-agents.md) (la revue devient le goulot, enquête sponsorisée), la fiche [Decathlon à la School of Product](2026-12-02-octo-school-of-product-decathlon-ia-agentique-pm.md) (le goulot passe à la relecture) et la fiche [Pizza team au régime](2026-11-30-itforbusiness-pizza-team-regime.md).
- **Le goulot côté produit, nommé explicitement** : les développeurs augmentés consomment les user stories plus vite que le produit et le métier ne les préparent. Les fiches précédentes parlaient surtout de revue de code ; ici, la formalisation de l'intention (règles métier, critères de succès vérifiables, contrats, tests d'acceptation) devient le travail critique du PO.
- **Des ordres de grandeur d'infrastructure** : chez Anthropic, de 2 500 à plus de 30 000 changements fusionnés par jour entre mai et septembre 2026, et des jobs de CI multipliés par 25 en six mois. Ces chiffres montrent que l'intégration casse avant le code.
- **Intégrer n'est pas déployer** : déplacer une partie des validations après l'intégration et avant le déploiement, avec détection rapide des régressions et capacité de révocation. C'est une rupture avec la merge queue séquentielle.
- **Une deuxième boucle de cohérence** : des changements valides un à un peuvent produire un système incohérent (exemple fictif d'un double débit). Les fitness functions d'architecture et un agent de supervision sont proposés comme pistes, pas comme pratiques déployées.

## 3. Résumé
L'autrice part d'un constat : l'IA accélère la production de code, mais le reste du cycle de vie ne suit pas, et « les goulots d'étranglement se déplacent ». En amont, sans problème bien défini, les agents produisent du code plausible mais pas forcément juste : il faut convertir le savoir implicite en spécifications, contrats d'API, tests d'acceptation et règles de sécurité exécutables, et c'est désormais la préparation des user stories qui limite le débit. En aval, la chaîne branche, merge request, revue, tests, fusion repose sur des hypothèses humaines (rythme humain, relecture de chaque changement) qui tombent avec des dizaines d'agents en parallèle : la merge request devient « une immense file d'attente organisationnelle ». La revue change de finalité : on ne demande plus si le code est bien écrit, mais pourquoi le changement existe et quelles sont ses conséquences. Le retour d'expérience d'Anthropic illustre la pression : monorepo de près de 100 Go, 25 millions de checkouts de CI par jour, outil interne Scion, abandon partiel de la file de fusion globale. L'autrice propose deux boucles : des contrôles rapides et bloquants à l'intégration (secrets, permissions, règles critiques, contrats), puis une surveillance de la cohérence du système (fitness functions, agent de supervision qui alerte l'architecte). Elle prévient que multiplier les agents ne garantit rien si producteurs et relecteurs partagent les mêmes hypothèses. Côté organisation, la performance se mesure au flux (délais, attentes, coût des validations, stabilité), pas au volume de code, et le niveau de contrôle doit dépendre de la criticité. Conclusion : la CI/CD n'est pas morte, elle devient une validation continue proportionnée au risque.

## 4. Citations et noms
**Citations** :
- « Les goulots d'étranglement se déplacent. » (Juliette Dompé)
- « Ce n'est donc pas nécessairement la fin de la revue de code, mais une transformation de sa finalité » (Juliette Dompé)

**Noms cités** :
- *Anthropic* : retour d'expérience chiffré sur l'intégration continue à l'échelle des agents (Scion, CI distribuée, merge queue).
- *Jez Humble et David Farley* : auteurs de *Continuous Delivery* ; conférence de Jez Humble « The Continuous Thunderdome ».
- *Neal Ford, Rebecca Parsons, Patrick Kua* : *Building Evolutionary Architectures*, source des fitness functions.
- *DORA* : l'IA amplifie les forces et les faiblesses existantes.
- *Pact, ArchUnit, Open Policy Agent, ADR* : outils et pratiques pour rendre les règles exécutables.

## 5. Mots-clés
goulot d'étranglement, vérification, revue de code, spécification, agents IA, mesure du flux

## Lecture CPO
- **Implications** :
  - Le PO devient le goulot : investir dans des critères d'acceptation vérifiables et des contrats plutôt que dans des user stories narratives.
  - Mesurer les équipes au flux (délai, attente de validation, stabilité), pas au nombre de changements livrés.
  - Proportionner les contrôles à la criticité du système : un même processus de revue pour tout devient intenable.
- **Fiabilité** : article d'une consultante OCTO (employeur de Romain), argumenté et sourcé sur des références reconnues. Les chiffres viennent du retour d'expérience publié par Anthropic, entreprise qui vend les agents de code concernés ; ils ne sont pas transposables tels quels (l'autrice le dit). Les deux boucles sont présentées comme des pistes prospectives. Cette fiche est rédigée par un modèle d'Anthropic : relire les passages qui citent Anthropic.
- **Maturité** : Tendance émergente : le déplacement du goulot est largement observé, les réponses (validation après intégration, supervision architecturale) restent expérimentales.
- **Réutilisation** : présentation client sur « ce que les agents changent au rôle du PO » ; schéma des deux boucles de validation pour une table ronde produit et tech.
