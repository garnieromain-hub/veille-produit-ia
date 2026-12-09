# Skyfall AI veut permettre à une entreprise de fonctionner de manière complètement autonome grâce à l'IA

**Référence** : Adrien Tsagliotis, Journal du Net, 8 décembre 2026, entretien avec Sam Pasupalak (cofondateur et PDG de Skyfall AI), https://www.journaldunet.com/intelligence-artificielle/1559975-skyfall-veut-permettre-a-une-entreprise-de-fonctionner-de-maniere-completement-autonome-grace-a-l-ia/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Les LLM raisonnent dans l'espace du texte et ne savent pas planifier sur le long terme ; les world models, qui projettent plusieurs futurs possibles avant d'agir, le peuvent. Skyfall s'en sert pour faire diriger de petites entreprises par un « PDG IA », Steve, et teste l'idée sur des start-up qu'elle rachète, avec l'ambition d'une entreprise entièrement autonome.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Viktor, levée pour un « employé IA »](2026-12-08-techeu-viktor-levee-ai-employee.md) (l'agent comme salarié confié depuis Slack), la fiche [Hazan sur les entrepreneurs solo](2026-11-26-jdn-hazan-entrepreneurs-solo-ia.md) (un humain seul outillé par l'IA) et la fiche [SAP, Autonomous Enterprise](2026-11-23-cio-sap-autonomous-enterprise-caio.md) (l'« entreprise autonome » comme discours d'éditeur).
- **Le world model comme planificateur, le LLM comme exécutant** : Steve coordonne des agents spécialisés (un agent PDG, un agent par canal social) ; Gemini ou Qwen exécutent, le world model planifie. C'est une architecture explicite, là où les « employés IA » reposent sur un seul LLM.
- **Un terrain d'essai inédit : racheter des entreprises** : AlphaSocial (MRR multiplié par 2,1 en quatre mois), GammaPromo (déclin stabilisé), DeltaLeads (+12 % d'inscriptions, conversion de 6 % à 7 % en moins d'un mois) ; un PM y passe environ une heure par semaine, surtout sur la finance. Ce n'est plus un humain assisté, c'est une entreprise pilotée par l'agent sous supervision légère.
- **Les limites assumées** : Steve ne sait pas créer d'agents ni lancer un produit de zéro à un ; les humains restent meilleurs pour mettre un produit nouveau sur le marché.
- **Le rachat comme source de données** : les entreprises acquises apportent des historiques (sept ans pour l'une), utiles à l'entraînement.

## 3. Résumé
Sam Pasupalak présente Skyfall, laboratoire de recherche appliquée de 25 personnes (San Francisco, Toronto, Bangalore) qui vise l'entreprise entièrement autonome, avec trois produits fondés sur des world models : SKY-001 (world model d'ingénierie 3D, d'abord pour la CAO, en préversion, entraîné sur moins de 100 GPU, production attendue l'an prochain), Steve (« PDG IA » pour vente, marketing et service client) et Morpheus (simulateur de dynamiques d'entreprise, vendu aux chercheurs et utilisé en interne). Il oppose les LLM, qui raisonnent en texte, aux world models, qui projettent des futurs, et prévoit leur coexistence. Preuve avancée : sur le jeu de gestion RollerCoaster Tycoon, les LLM échouent là où les world models réussissent. Vient le test réel : Skyfall rachète de petites entreprises (une à cinq personnes), récupère le code, garde le fondateur un ou deux mois comme consultant, et confie la gestion à Steve, supervisé environ une heure par semaine par un PM. Résultats revendiqués : AlphaSocial (MRR x2,1, 46 abonnés actifs en plus), GammaPromo (chiffre d'affaires passé de plus de 36 000 $ en 2021 à 8 600 $ à la reprise, 8 300 $ aujourd'hui, pertes d'abonnés réduites), DeltaLeads (+12 % d'inscriptions, conversion de 6 % à 7 %) ; plus de 2 000 heures de travail de Steve pour la première. Limites : pas d'auto-création d'agents, pas de lancement de produit nouveau, « pour l'instant ». Stratégie : un programme de 2 M$ pour racheter cinq start-up de plus, avec des cibles qui grossiront vers des millions puis des dizaines de millions d'ARR, Steve devant mener la recherche de cibles d'ici 2027. Vision finale : « eudaimonia », revenu universel, entreprise d'un milliard à une personne jugée à portée, et une entreprise de la taille d'Apple à long terme.

## 4. Citations et noms
**Citations** :
- « La planification repose sur le world model, qui projette différents futurs possibles de l'entreprise », Sam Pasupalak
- « Les humains restent encore meilleurs pour mettre un produit nouveau sur le marché », Sam Pasupalak
- « Nous voulons que le revenu universel devienne une réalité », Sam Pasupalak

**Noms cités** :
- *Sam Pasupalak* : cofondateur et PDG de Skyfall AI, cofondateur de Maluuba (rachetée par Microsoft en 2017 pour 160 M$).
- *Skyfall AI (SKY-001, Steve, Morpheus)* : la start-up et ses trois produits.
- *AlphaSocial, GammaPromo, DeltaLeads* : entreprises rachetées et gérées par Steve.
- *Gemini, Qwen* : LLM utilisés pour l'exécution.
- *Yann LeCun, Yoshua Bengio, Richard Sutton* : chercheurs cités en appui de l'approche par world models.
- *Google DeepMind (Genie)* : autre world model de référence.
- *RollerCoaster Tycoon* : jeu de gestion utilisé comme banc d'essai de planification longue.

## 5. Mots-clés
agents IA, autonomie des agents, entreprise autonome, planification, conception de produits IA

## Lecture CPO
- **Implications** :
  - Pour concevoir un agent qui gère une activité dans la durée, séparer explicitement planification et exécution : c'est un choix d'architecture produit, pas un réglage de prompt.
  - Le rôle du PM dans ce modèle se réduit à une supervision hebdomadaire de la finance ; le passage de zéro à un reste humain, ce qui confirme où se concentre la valeur du PM.
  - Prendre les métriques (MRR, conversion) comme des signaux d'intérêt, pas comme une preuve : périmètres minuscules, durées courtes, aucun groupe témoin.
- **Fiabilité** : entretien sans contradiction avec un fondateur qui vend sa vision ; résultats auto-déclarés sur des entreprises qu'il possède, sans audit ; noms des entreprises rachetées invérifiables dans l'article ; la vision (revenu universel, entreprise taille Apple) relève du discours de levée.
- **Maturité** : Signal faible : une start-up de 25 personnes, des produits en préversion et trois micro-entreprises comme terrain.
- **Réutilisation** : post LinkedIn « un PDG IA, une heure de PM par semaine : ce que ça dit du zéro à un » ; présentation client sur les architectures d'agents à long horizon ; à citer en table ronde comme cas extrême, avec recul.
