# Monétisation des agents IA et des serveurs MCP : Salesforce serre la vis

**Référence** : Gaétan Raoul, LeMagIT, 3 décembre 2026, article d'actualité, https://www.lemagit.fr/actualites/366655642/Monetisation-des-agents-IA-et-des-serveurs-MCP-Salesforce-serre-la-vis

**Axe** : Investissement tech (IA appliquée au produit)

## 1. L'idée clé
Salesforce facture désormais chaque lecture ou écriture qu'un agent autonome fait sur sa plateforme via son serveur MCP, à un prix unitaire fixe, tandis que les agents individuels des salariés restent dans des quotas. L'accès des agents aux données des progiciels devient une nouvelle ligne de facture, et SAP et Google suivent le même chemin.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Amazon Quick et l'heure d'agent](2026-12-02-itforbusiness-amazon-quick-bureautique-agentique.md) (une troisième unité de facturation), la fiche [Les DSI et la tarification au résultat](2026-11-24-cio-tarification-au-resultat-dsi-sceptiques.md) et la fiche [Le marché agentique, early signs point to chaos](2026-12-01-cio-gross-marche-agentique-chaos.md).
- **Un péage à l'action** : 0,01 $ par opération standard (lecture, écriture), 0,10 $ par action avancée ; une simple mise à jour qui déclenche un Flow ou un trigger Apex est comptée comme avancée. Le prix ne dépend plus du siège ni du token, mais de l'appel.
- **Un enregistrement obligatoire des agents** : agents individuels et d'entreprise doivent être déclarés pour utiliser le serveur MCP, les connecteurs ou les API (période du 8 décembre 2026 au 8 mars 2027). L'éditeur interdit de présenter un agent comme une intégration ordinaire.
- **Une tendance d'éditeurs** : Google facturera les usages « à l'échelle » de Workspace par agents dès le 1er avril ; SAP a pris des mesures similaires.
- **La critique du journaliste** : un prix unitaire prévisible ne rend pas la facture prévisible, car le nombre d'appels d'un agent varie d'une exécution à l'autre.

## 3. Résumé
Annoncée à Dreamforce en septembre et précisée le 2 décembre dans un billet de Patrick Stokes et Rohan Kumar, la facturation de l'usage MCP distingue deux cas. Les agents individuels (Claude, ChatGPT, Amazon Quick, Copilot) utilisés par un salarié restent inclus dans des quotas par édition : 12 500 actions par utilisateur et par mois pour Max et Agentforce 1, 5 000 pour Core et Advanced, 200 pour Starter et Pro ; au-delà, l'entreprise paie des crédits Flex ou change d'édition. Les agents autonomes, sans utilisateur associé, paient chaque lecture et écriture : 2 crédits Flex (0,01 $) par opération CRUD, 20 crédits (0,10 $) par action avancée. Les appels en échec ne sont pas facturés et l'usage d'agents de code sur les environnements de développement reste gratuit dans les quotas. Les agents doivent être enregistrés ; les agents d'entreprise consommant des crédits Flex arrivent en février 2027, l'export des traces d'audit en janvier. L'article rappelle que Google impose le passage par ses serveurs MCP dès février et facturera les usages à l'échelle dès avril, et que SAP a pris des mesures comparables. Le journaliste juge l'argument de Salesforce (plus de contexte et de garde-fous) valable en partie seulement, et conseille un cadre d'évaluation solide et la conversion des flux agentiques les plus utilisés en intégrations déterministes.

## 4. Citations et noms
**Citations** :
- « Les nouvelles tâches réalisées par des logiciels autonomes agissant pour le compte de votre entreprise sont facturées à l'utilisation, à un prix prévisible » (Patrick Stokes et Rohan Kumar, Salesforce)
- « Nos conditions générales interdisent de présenter un agent comme une intégration ordinaire » (porte-parole de Salesforce)

**Noms cités** :
- *Patrick Stokes et Rohan Kumar* : dirigeants de Salesforce, auteurs du billet qui précise le modèle.
- *Mohith Shrivastava* : Salesforce, sur la gratuité en environnement de développement.
- *Google, SAP* : éditeurs qui suivent la même logique.
- *Crédits Flex* : unité de facturation de Salesforce.

## 5. Mots-clés
tarification IA, agents IA, dépendance fournisseur, budgets IT, interopérabilité, modèle économique

## Lecture CPO
- **Implications** :
  - Tout agent qui lit ou écrit dans un progiciel aura un coût par appel : l'inclure dans le business case et mesurer le nombre d'appels par tâche.
  - Convertir les flux agentiques stables et fréquents en intégrations déterministes, moins chères et prévisibles.
  - Pour un éditeur, l'accès des agents aux données devient un levier de monétisation (et de verrouillage) à concevoir.
- **Fiabilité** : article factuel, fondé sur la documentation de Salesforce ; analyse critique du journaliste ; aucune réaction de client rapportée.
- **Maturité** : Tendance émergente : trois grands éditeurs convergent vers un péage d'accès des agents.
- **Réutilisation** : présentation DSI sur le coût caché de l'agentique (siège, token, heure d'agent, appel) ; post LinkedIn « le SaaS ne meurt pas, il met un péage ».
