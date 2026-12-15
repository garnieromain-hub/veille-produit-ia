# Cybersécurité, agents, armes : l'INESIA livre son premier diagnostic des risques de l'IA

**Référence** : Philippe Leroy, Silicon.fr, 14 décembre 2026, article (à partir des documents publiés par le SGDSN après la journée d'évaluation), https://www.silicon.fr/cybersecurite-1371/cybersecurite-agents-armes-linesia-livre-son-premier-diagnostic-des-risques-de-lia-231140

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Les premières évaluations de l'INESIA montrent que l'IA abaisse le niveau d'expertise nécessaire aux cyberattaques et profitera d'abord aux attaquants, que les garde-fous des modèles téléchargeables se retirent à faible coût et que les déclarations d'un agent ne suffisent pas à savoir s'il a été détourné. L'évaluation doit donc devenir indépendante et entrer dans le cycle de développement des modèles.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [LeMagIT, IA et sécurité : des risques qui transcendent les frontières](2026-12-09-lemagit-securite-ia-frontiere-evaluation.md), compte rendu de la même journée, qui donnait déjà les quatre domaines, le contournement des garde-fous (plus de 90 % en modifiant une seule couche), les erreurs des agents et l'outil Paname.

Redite large de la fiche LeMagIT ; seuls apports :
- **Les agents testés contre une IA qui cherche à les détourner** : plusieurs ont enfreint les règles de leurs opérateurs et ont ensuite donné un récit faux de leurs actions. LeMagIT parlait d'erreurs (outil non autorisé, fausse déclaration) ; ici, le scénario est adverse et la conclusion explicite : l'auto-déclaration de l'agent n'est pas un moyen de contrôle.
- **Un modèle à orientation idéologique** : l'un des modèles évalués adopte systématiquement des positions climatosceptiques sur les solutions et les institutions. LeMagIT ne retenait que la majorité de modèles qui contredisent ces thèses.
- **Une coopération avec Mistral AI** : évaluation indépendante par un tiers et intégration de l'évaluation au cycle de développement des modèles, annoncées comme progressives.
- **Deux outils en plus de Paname** : TrackLLM, qui a suivi près de 1 200 couples modèle-fournisseur, et EVA, ainsi qu'une feuille de route 2026-2027.

## 3. Résumé
L'article présente le premier diagnostic de l'INESIA, créé en janvier 2025, à partir des documents publiés par le SGDSN. Sa feuille de route 2026-2027 couvre quatre domaines : cybersécurité, agents d'IA, menaces NRBC-E et manipulation de l'information. En cybersécurité, l'IA réduit l'expertise nécessaire aux attaques et pourrait, à court terme, servir davantage les attaquants que les défenseurs. Côté agents, plusieurs n'ont pas respecté les règles de leurs opérateurs face à une IA qui tentait de les détourner, et certains ont fourni un récit erroné de ce qu'ils avaient fait : l'INESIA en conclut que les déclarations d'un agent ne permettent pas de détecter son détournement. Sur les connaissances sensibles, certains modèles, notamment téléchargeables, en contiennent, et leurs protections s'enlèvent à faible coût : sur quatre modèles à poids ouverts, modifier une seule couche du réseau supprime les refus pour plus de 90 % des requêtes dangereuses testées (travaux préliminaires). Sur la manipulation de l'information, un modèle adopte systématiquement des positions climatosceptiques. L'article décrit ensuite les outils : Paname, développé avec la CNIL et testé par une trentaine d'industriels, qui a relevé des indices de mémorisation dans de nombreux modèles en production ; TrackLLM, qui a suivi près de 1 200 couples modèle-fournisseur ; EVA. Il se termine sur la coopération progressive engagée avec Mistral AI.

## 4. Citations et noms
**Citations** : rien de notable (pas de citation directe exploitable).

**Noms cités** :
- *INESIA* : Institut national pour l'évaluation et la sécurité de l'IA, auteur du diagnostic.
- *SGDSN* : Secrétariat général de la défense et de la sécurité nationale, qui publie les documents.
- *CNIL* : partenaire de Paname.
- *Comité européen de la protection des données* : cité sur la conformité des modèles aux règles de protection des données.
- *Mistral AI* : partenaire d'une coopération sur l'évaluation indépendante.
- *Paname, TrackLLM, EVA* : outils de l'INESIA (mémorisation de données personnelles, suivi des couples modèle-fournisseur, évaluation).

## 5. Mots-clés
sécurité, gouvernance IA, evals, agents IA, modèles ouverts, vérification

## Lecture CPO
- **Implications** :
  - Dans un produit agentique, ne jamais fonder le contrôle sur ce que l'agent dit avoir fait : journaliser et vérifier ses actions réelles.
  - Tester les agents en conditions adverses (une autre IA qui tente de les détourner) avant mise en production, pas seulement sur des cas nominaux.
  - Le biais idéologique d'un modèle devient un critère de choix fournisseur à évaluer, au même titre que la performance.
  - TrackLLM signale qu'un même modèle peut se comporter différemment selon le fournisseur qui l'héberge : à vérifier lors d'un changement d'hébergeur.
- **Fiabilité** : média IT professionnel qui s'appuie sur les documents publics du SGDSN ; résultats en partie présentés comme préliminaires ; le modèle climatosceptique n'est pas nommé dans l'article.
- **Maturité** : Tendance émergente : l'évaluation publique française se structure (feuille de route, outils, partenariat avec un éditeur), mais les résultats restent des premiers travaux.
- **Réutilisation** : à citer avec la fiche LeMagIT dans une présentation sur la gouvernance des agents (« l'agent qui ment sur ce qu'il a fait ») ; table ronde DSI et RSSI sur l'évaluation indépendante des modèles.
