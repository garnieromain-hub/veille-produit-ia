# Qui délivrera les cartes d'identité des agents IA ?

**Référence** : Thierry Derouet, InformatiqueNews, 28 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 23 sur 63), https://www.informatiquenews.fr/agents-ia-microsoft-identite-mandat-307894

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
En 2026, les éditeurs ont commencé à délivrer des « cartes d'identité » aux agents IA, mais cela ne suffit pas : il faut savoir qui a confié un mandat à l'agent, pour quelle opération et pour combien de temps, et que ce mandat ne grossisse pas quand un agent en appelle un autre. L'identité relève des informaticiens ; la procuration concerne aussi les métiers.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Harnais pour gouverner les agents](2026-12-15-informatiquenews-harnais-gouverner-agents.md) (même média, qui citait déjà l'enquête Gravitee : 17 % d'identités propres, 6 % de révocation en moins d'une heure), la fiche [Know Your Agent](2026-12-11-maddyness-sayag-know-your-agent.md) (le pouvoir de représentation en B2B), la fiche [Filev, permissions des agents](2026-12-11-cio-filev-permissions-agents.md) et la fiche [Palo Alto, agents et accès cloud](2026-11-30-lmi-palo-alto-agents-ia-acces-cloud.md).
Récapitulatif d'année ; les chiffres Gravitee sont déjà fichés. Apports :
- **Une chronologie des offres d'identité d'agents** : Microsoft Entra Agent ID (juin), Snowflake Cortex AI Gateway (juillet), Okta Agent SSO (24 août, étendu en novembre aux fournisseurs d'identité tiers), Saviynt Agent Identity Authority (7 décembre). Les fiches précédentes traitaient chaque annonce isolément.
- **Les travaux de normalisation** : dix principes de conception du NIST (27 octobre), dont les mandats signés et les autorisations temporaires, et un projet IETF (2 novembre) pour adapter OAuth aux chaînes de délégation, pas encore une norme.
- **La non-escalade des droits entre agents** : un agent sollicité par un autre ne doit pas obtenir plus de droits que le premier. La fiche Know Your Agent parlait de la chaîne de pouvoirs vers l'extérieur ; ici, c'est la chaîne d'agents à l'intérieur du SI.
- **Le test de 2027 pour les DSI** : pouvoir désactiver un agent sans bloquer le salarié qui l'utilise, et faire respecter la révocation auprès des applications et des autres agents.

## 3. Résumé
L'article ouvre sur le premier trimestre 2026 : Microsoft veut administrer les agents comme une nouvelle population d'actifs informatiques, le NIST lance une initiative de normalisation où l'identité et les autorisations sont un chantier clé, et Xavier Mathis (Okta) alerte sur la prolifération de comptes techniques, de clés et d'accès hors contrôle. De juin à novembre arrivent les offres : Entra Agent ID donne à chaque instance d'agent sa propre identité, son historique de connexion et un responsable métier distinct de l'administrateur technique ; Snowflake contrôle l'accès aux données et outils ; Okta centralise l'autorisation des connexions. Vient le tournant : identifier l'agent ne suffit pas. Exemple : un salarié habilité à valider des commandes de 50 000 euros ne doit déléguer à son agent que leur préparation, et un second agent appelé par le premier ne doit pas avoir plus de droits. D'octobre à décembre, les travaux portent sur le mandat : Souleymane Kabbaj rappelle que les identités non humaines restent difficiles à recenser, le NIST publie dix principes (mandats signés, autorisations temporaires), l'IETF étudie OAuth pour les chaînes de délégation, Saviynt veut préserver l'origine des autorisations entre agents, Eric Bohec (Nomios) défend une identité dédiée aux agents dans les processus métiers. L'enquête Gravitee donne la mesure du retard : 17 % des organisations attribuent une identité propre à chaque agent, 6 % peuvent retirer tous ses accès en moins d'une heure. Conclusion : en 2027, les DSI devront révoquer un agent sans couper son utilisateur humain.

## 4. Citations et noms
**Citations** :
- « Délivrer une carte d'identité à une machine ne suffit pas. », Thierry Derouet
- « La carte d'identité est l'affaire des informaticiens. La procuration, elle, est aussi celle des métiers. », Thierry Derouet

**Noms cités** :
- *Thierry Derouet* : auteur, journaliste d'InformatiqueNews.
- *Microsoft, Entra Agent ID* : identité par instance d'agent, avec responsable métier distinct de l'administrateur.
- *Okta, Agent SSO* : autorisation centralisée des connexions d'agents ; *Xavier Mathis* (Okta) alerte sur la prolifération des accès.
- *Snowflake, Cortex AI Gateway* : contrôle des accès aux données et aux outils.
- *Saviynt, Agent Identity Authority* : traçabilité de l'origine des autorisations entre agents.
- *NIST* : initiative de normalisation des agents et dix principes de conception.
- *IETF, OAuth* : projet d'adaptation d'OAuth aux chaînes de délégation.
- *Souleymane Kabbaj* : cité sur la difficulté à recenser les identités non humaines.
- *Eric Bohec (Nomios)* : défend une identité dédiée aux agents dans les processus métiers.
- *Gravitee* : éditeur de gouvernance d'API, auteur de l'enquête (17 %, 6 %).

## 5. Mots-clés
identité des agents, délégation, gouvernance des agents, sécurité, normalisation

## Lecture CPO
- **Implications** :
  - Pour tout produit qui embarque un agent : concevoir le mandat (qui délègue, quel périmètre, quelle durée, comment révoquer) comme une fonctionnalité à part entière, pas comme un réglage de sécurité.
  - Interdire par conception qu'un agent appelé par un autre hérite de plus de droits que son appelant : c'est un critère d'architecture des systèmes multi-agents.
  - Associer les métiers à la définition des délégations : ce sont eux qui savent ce qu'un salarié peut confier à son agent.
  - Tester la révocation d'un agent sans couper l'utilisateur avant toute mise en production.
- **Fiabilité** : journaliste, synthèse de fin d'année qui renvoie à des articles déjà publiés par le média ; dates et annonces vérifiables ; seul chiffre, l'enquête Gravitee, venant d'un éditeur intéressé. Article court (deux minutes de lecture), sans profondeur technique sur les standards.
- **Maturité** : Tendance émergente : les offres d'identité d'agents sont disponibles chez les grands éditeurs, mais le mandat et la délégation en chaîne restent au stade des principes (NIST) et des projets (IETF).
- **Réutilisation** : article OCTO « l'agent comme produit » (le mandat comme attribut produit, avec la fiche Know Your Agent) ; post LinkedIn « la carte d'identité ne suffit pas, il faut la procuration » ; présentation client DSI sur la chronologie 2026 des offres d'identité d'agents.
