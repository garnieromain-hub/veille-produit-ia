# We Grew Revenue 60% This Year With 3 Humans and 21 Agents. What Worked, What Didn't, and What Changed. (60 % de chiffre d'affaires en plus cette année avec 3 humains et 21 agents : ce qui a marché, ce qui a échoué, ce qui a changé)

**Référence** : Jason Lemkin (fondateur de SaaStr), SaaStr, 29 décembre 2026 (date indiquée par le veilleur, non affichée sur la page), retour d'expérience, https://www.saastr.com/we-grew-revenue-60-this-year-with-3-humans-and-21-agents-what-worked-what-didnt-and-what-changed/

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Une petite entreprise peut croître fortement en remplaçant des postes par des agents (SaaStr est passé de plus de 20 salariés à 3 humains et 21 agents, avec 60 % de chiffre d'affaires en plus), mais à condition de commencer par le back-office, de nourrir les agents de données propriétaires, de limiter leur nombre et d'avoir une personne qui y consacre l'essentiel de son temps. Les agents ne font pas gagner du temps aux humains qui les pilotent : ils leur en prennent beaucoup plus.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Cloudflare et le revenu par employé](2026-12-28-saastr-lemkin-cloudflare-revenu-par-employe.md), où l'exemple SaaStr (3 humains, plus de 20 agents) n'était qu'une illustration, la fiche [l'agent 10K et la Shortlist](2026-12-28-saastr-lemkin-classement-ia-agent-shortlist.md) (les agents comme acheteurs) et le discours dominant, qui présente les agents comme un gain de temps immédiat.
- **Le bilan chiffré de ce qui a échoué** : prolifération jusqu'à environ 30 agents pour 6 réellement utiles (règle : ajouter un agent impose d'en retirer un), quatre outils de prospection en parallèle, deux agents achetés presque inutilisés, un correcteur de pitch decks qui rejette presque tout après 14 garde-fous ajoutés au prompt.
- **Le temps humain explose** : la pilote des agents passe de 30 minutes à 8 à 10 heures par jour, Lemkin à environ 4 heures ; 10K a demandé plus de 1 600 heures de construction. Cela contredit le discours du gain de temps et donne un ordre de grandeur du coût de construction.
- **Les limites passent par la facturation, pas par le prompt** : un plafond de dépenses IA de 100 $ par jour a été dépassé par un agent qui corrigeait un incident critique ; l'équipe impose désormais les limites par la facturation et les clés d'API, et a réduit d'environ 90 % ses appels d'API après audit.
- **Le back-office rembourse le plus vite** : 10K a fait passer les factures en retard de 56 % à 8 %, le délai de paiement de plus de 70 jours à 3, et clôturé l'exercice en un jour au lieu d'environ deux mois ; le quote-to-cash est passé en autonomie après trois contrats supervisés.
- **L'agent propose son propre plan de travail** : demander à 10K ce qu'il voudrait faire a fait émerger campagnes peu performantes, audiences périmées et sujets à abandonner ; l'équipe relit désormais son agenda au lieu de lui assigner des tâches, après onze mois d'attente.

## 3. Résumé
Lemkin part d'un renversement : il y a deux ans, la croissance de SaaStr était de -19 % ; cette année, le chiffre d'affaires progresse d'environ 60 % avec 3 humains et 21 agents, contre plus de 20 salariés et un second bureau auparavant. Personne n'a été licencié, les départs n'ont pas été remplacés ; il reconnaît qu'une partie de la croissance vient aussi du positionnement de SaaStr AI sur l'IA pour le go-to-market et le vibe coding, qui a attiré des sponsors (Salesforce, Replit, Vercel). Ce qui a marché : cinq agents go-to-market ont décroché deux fois plus de rendez-vous qualifiés au T1 que l'équipe de plus de quatre commerciaux de l'année précédente, des relances à environ 1 000 prospects délaissés ont obtenu 72 % d'ouverture ; l'agent 10K a automatisé le recouvrement, la clôture et le quote-to-cash (une seule facture erronée), et repéré deux clients qui payaient depuis six ans un produit arrêté ; les agents sont devenus bons une fois nourris de données propriétaires (historique client, ROI des sponsors, concurrents) ; une file unique regroupe prospects, réponses, renouvellements et tickets ; 10K a recommandé une baisse de 15 % du prix des billets, suivie d'environ 40 % de participation en plus. Ce qui a échoué : trop d'outils, trop d'agents, trop de règles dans les prompts, un plafond de dépenses non tenu, un temps humain multiplié, des coûts de construction élevés (Lemkin juge toutefois qu'un agent à 100 000 $ par an coûte moins qu'un an d'un excellent salarié) et des revues trimestrielles des éditeurs sans valeur, sauf les ingénieurs déployés chez le client. Ce qui a changé : les agents présélectionnent les fournisseurs (Notion remplacé après sept ans, un fournisseur écarté en 12 heures, un autre retenu sans appel commercial), l'usage remplace les sièges, l'agent propose son plan de travail, et l'agent Muse, à 20 $ par mois avec son propre navigateur, comble les tâches sans API. Il conclut par six conseils : commencer par le back-office, donner les données propriétaires avant d'acheter un outil, maîtriser un agent de prospection avant d'en ajouter un, auditer l'usage d'API dès le premier jour, trouver ou former une « Amelia », demander à son meilleur agent sur quoi il travaillerait.

## 4. Citations et noms
**Citations** :
- « Personne n'a été licencié. » (« Nobody was fired. »), Jason Lemkin
- « Si on ajoute un agent, on en retire un. » (« if we add an agent, we remove one »), Jason Lemkin
- « Nous avions 1,25 humain en vente et beaucoup d'agents. » (« We had 1.25 humans in sales and a lot of agents. »), Jason Lemkin

**Noms cités** :
- *Jason Lemkin* : fondateur de SaaStr, auteur.
- *Amelia* : membre de l'équipe SaaStr qui construit et pilote les agents (8 à 10 heures par jour), présentée comme le profil indispensable.
- *10K* : agent interne de SaaStr (finance, quote-to-cash, recommandations, présélection des fournisseurs).
- *Muse* : agent à 20 $ par mois doté de son propre navigateur, devenu le deuxième agent le plus utile.
- *SaaStr AI Connect, SaaStr AI Annual* : produits et événement de SaaStr cités dans les résultats.
- *Salesforce, Replit, Vercel* : sponsors attirés par le positionnement IA de SaaStr.
- *Notion, Zapier* : outils remplacés sur recommandation des agents.

## 5. Mots-clés
agents IA, retour d'expérience, go-to-market, organisation, coûts des tokens, autonomie des agents

## Lecture CPO
- **Implications** :
  - Commencer les déploiements d'agents par le back-office mesurable (recouvrement, clôture, facturation), où le retour est le plus rapide et le plus facile à prouver.
  - Prévoir un « pilote d'agents » à temps plein : le temps humain augmente au lieu de baisser, et c'est un rôle produit à part entière (construction, réglage, données).
  - Gérer les agents comme un portefeuille : plafonner leur nombre, retirer avant d'ajouter, auditer l'usage d'API et imposer les limites de coût dans la facturation plutôt que dans le prompt.
  - Pour un éditeur, l'acheteur devient un agent qui présélectionne sans appel commercial : API, données accessibles et prix publics deviennent des exigences produit.
- **Fiabilité** : récit d'un praticien qui est aussi investisseur et organisateur d'événements, et qui vend du contenu et des sponsorings sur l'IA pour le go-to-market ; chiffres internes non vérifiables, sans méthodologie, et l'auteur reconnaît que la croissance tient aussi à un effet de positionnement. L'échec relaté renforce un peu la crédibilité. Petite structure, difficilement transposable à un grand groupe.
- **Maturité** : Signal faible : cas unique d'une très petite entreprise, mais rare par la précision de son bilan des échecs.
- **Réutilisation** : post LinkedIn « les agents ne font pas gagner de temps : 30 minutes par jour devenues 8 à 10 heures » ; présentation client sur la feuille de route d'agents (back-office d'abord, un agent à la fois, limites par la facturation) ; thème « l'agent comme produit » (pilotage, portefeuille d'agents, agent qui propose son plan).
