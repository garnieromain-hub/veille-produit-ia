# Count the tickets that come back before you scale your AI service desk

**Référence** : Sunil Gentyala (HCLTech), CIO.com, 30 novembre 2026, tribune (rubrique Opinion), https://www.cio.com/article/4254620/count-the-tickets-that-come-back-before-you-scale-your-ai-service-desk.html

**Axe** : Transformation des entreprises (Investissement tech)

## 1. L'idée clé
Un service desk IA paraît rentable tant qu'on compte les tickets clos ; mesuré au coût par résolution durable (une résolution vérifiée qui tient après une fenêtre de suivi), le gain peut disparaître. Il faut fixer cette définition avant le pilote, pas après.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [test de correction de bugs Fable et Opus](2026-11-24-venturebeat-test-correction-bugs-fable-opus.md) (le coût par tentative réussie, qui intègre les échecs), la fiche [valeur métier de Copilot Cowork](2026-11-24-silicon-copilot-cowork-valeur-metier.md) (gains de temps convertis en valeur) et le discours dominant qui mesure les agents IA au volume traité ou au taux d'automatisation.
- **Le coût par résolution durable** : l'indicateur ajoute une fenêtre de suivi (sept jours pour une demande courante) et compte toute récidive comme un échec, ce que ni le coût par ticket ni le taux d'automatisation ne captent.
- **Un exemple qui inverse le résultat** : sur deux groupes de 500 demandes, l'IA semble 9 % moins chère au ticket clos (11,37 $ contre 12,50 $) mais coûte plus cher par résolution durable (13,50 $ contre 13,33 $) ; chiffres inventés par l'auteur pour l'illustration.
- **Un protocole de pilote opérationnel** : définition de « résolu » validée par le propriétaire de l'application, rapprochement des tickets rouverts et doublons (avec avis vie privée et RH), échantillonnage des cas clos silencieux, 90 jours d'historique avant le pilote.
- **La distinction économie cash et capacité** : 2 700 heures gagnées par an ne sont pas une réduction de contrat, rejoignant les critiques sur la conversion des gains de temps en valeur.

## 3. Résumé
L'auteur part d'un constat : un ticket clos par un agent n'est pas toujours un problème résolu, et un service desk IA peut gonfler ses résultats en comptant les fermetures. Il s'appuie sur un article de Grant Gross (CIO, octobre) où Jeet Pattanaik (Glokal AI) montre, dans un exemple hypothétique, qu'un taux de réouverture de 15 % ramène les économies promises à environ 60 %. Il rappelle aussi l'étude de Brynjolfsson, Li et Raymond (Quarterly Journal of Economics, 5 172 agents de support) : environ 15 % de problèmes résolus par heure en plus, surtout chez les moins expérimentés, preuve que l'IA aide, à condition de mesurer la résolution. Il propose ensuite sa méthode : définir « résolu » avant le pilote, fixer une fenêtre de suivi, compter les récidives, relier tickets rouverts, doublons et contacts répétés, échantillonner les cas clos sans retour, inclure dans le coût temps humain, abonnement, usage des modèles, maintenance et base de connaissances, séparer cash et capacité, comparer des files comparables sur la même période. Son exemple chiffré montre une économie apparente de 9 % qui devient un surcoût par résolution durable. Il s'appuie enfin sur la FinOps Foundation (coût par résultat réussi, allocation des coûts partagés) et conseille d'analyser 90 jours d'historique avant de lancer le pilote.

## 4. Citations et noms
**Citations** :
- « Un ticket clos par l'agent n'est pas toujours un problème résolu » (« a ticket the agent closed isn't always a problem solved »), Sunil Gentyala.

**Noms cités** :
- *Sunil Gentyala* : auteur, consultant en cybersécurité et sécurité de l'IA chez HCLTech.
- *Grant Gross, CIO.com* : auteur de l'article d'octobre sur les économies réelles des agents IA en IT.
- *Jeet Pattanaik, Glokal AI* : auteur de l'exemple sur le taux de réouverture de 15 %.
- *West Monroe* : cabinet décrit dans l'article de Grant Gross.
- *Brynjolfsson, Li et Raymond* : étude sur 5 172 agents de support (+15 % de résolutions par heure).
- *FinOps Foundation* : recommandations sur le coût par résultat réussi et l'allocation des coûts partagés.
- *Coût par résolution durable* : indicateur proposé par l'auteur.

## 5. Mots-clés
mesure du ROI, agents IA, FinOps, mise en production, qualité

## Lecture CPO
- **Implications** :
  - Avant tout pilote d'agent IA, écrire la définition du succès (résolution vérifiée, fenêtre de suivi) avec le métier : c'est une décision produit, pas un réglage technique.
  - Remplacer les indicateurs de volume (tickets clos, taux d'automatisation) par un coût par résultat durable dans les business cases.
  - Séparer dans les arbitrages de portefeuille les économies cash des gains de capacité.
- **Fiabilité** : tribune d'un consultant d'intégrateur (HCLTech) ; chiffres de l'exemple explicitement inventés ; s'appuie sur une étude académique solide (QJE) et sur la FinOps Foundation ; pas de retour d'expérience réel.
- **Maturité** : Tendance émergente : la critique des métriques de volume progresse, mais le coût par résolution durable n'est pas encore une pratique courante.
- **Réutilisation** : présentation client sur le cadrage d'un pilote d'agent IA ; article OCTO sur la mesure de la valeur des agents ; post LinkedIn avec l'exemple 9 % d'économie qui devient un surcoût.
