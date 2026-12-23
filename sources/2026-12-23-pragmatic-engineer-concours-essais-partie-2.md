# The Pragmatic Engineer essay challenge: category winners and essays worth reading (Part 2)

**Référence** : Gergely Orosz, The Pragmatic Engineer, 22 décembre 2026, article de newsletter (sélection commentée d'essais de lecteurs, accès libre), https://newsletter.pragmaticengineer.com/p/essay-challenge-part-2

**Axe** : Product management (Transformation des entreprises)

## 1. L'idée clé
Les essais primés du concours des cinq ans de la newsletter montrent qu'en 2026 la production de code n'est plus le goulot : la difficulté est de transformer ce volume en valeur, avec des garde-fous, de la revue au bon niveau et des équipes plus petites et plus généralistes. Les rôles se brouillent (PM qui prototypent, ingénieurs qui maquettent) et la documentation remonte parce que les agents en ont besoin.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Ducher, coder vite ne fait pas livrer vite](2026-12-16-jdn-ducher-coder-vite-livrer-vite.md) (un seul retour d'expérience sur le goulot aval) et la fiche [How Ramp builds with AI](2026-12-07-pragmatic-engineer-ramp-builds-with-ai.md) (même média, une seule entreprise).
- **Un corpus de terrain, pas un cas isolé** : 82 essais mis en avant sur les deux parties, de 27 pays, surtout des startups et petites entreprises, mais aussi Google, Atlassian, Etsy, Mercedes-Benz ; une coupe transversale rare de l'ingénierie en 2026.
- **Des garde-fous dimensionnés** : Cate Huston (Twill) estime que les garde-fous doivent représenter environ un tiers de la production ; les correctifs ont dépassé un tiers des PR fusionnées en septembre, et la dépense de CI a dépassé la dépense d'IA. Un ordre de grandeur que les fiches précédentes n'avaient pas.
- **Les grandes équipes contestées** : Brittany Ellich (Bluesky) juge que les grandes équipes n'ont plus de sens quand on développe avec l'IA, et anticipe plus de généralistes et de petites entreprises.
- **La revue déplacée vers les tests d'acceptation** : Adam Tornhill (CodeScene) a remplacé le TDD par des tests d'acceptation de haut niveau, où il passe plus de 90 % de son temps de revue manuelle, et outille la qualité avec des contrôles déterministes.
- **Le goulot se déplace vers la QA et la revue** : Framer gèle ses recrutements en 2025 mais voit le temps de revue augmenter ; Broadwise réembauche des testeurs parce que la QA ne suit plus.

## 3. Résumé
Le billet s'ouvre sur l'annonce des intervenants du Pragmatic Engineer Summit (10 février 2027, San Francisco). Il rappelle le concours : près de 100 essais reçus, un grand prix de 10 000 $ (Neil Kakker, déjà présenté en partie 1) et six catégories dotées de 2 500 $, dont trois traitées ici.
1. **Construire l'usine logicielle** : Cate Huston (CTO de Twill) part du constat que la production n'est plus le goulot ; elle cite des données internes de Meta rapportées par Reuters (+220 % de changements de code, mais +36 % seulement atteignant les utilisateurs, +40 % d'incidents majeurs, +70 % de temps de gestion de crise) et défend des garde-fous qui empêchent des classes entières de problèmes. Suivent des équipes très réduites (Aarden : 12 personnes dont 4 ingénieurs, plus de 300 PR par mois), Swizec Teller (97 % de son code écrit par l'IA, « nous travaillons tous comme des staff+ »), Dolby OptiView (deux agents rédigent deux plans, les ingénieurs valident tout), Headstart (plus de 90 % du code par l'IA, mais l'IA reste moins bonne que l'humain en revue). Mentions : Miro, où des non-ingénieurs écrivent des Skills pour Claude Code ; DocuSign, où des designers ont envoyé 80 PR lors d'une journée de corrections.
2. **Le changement d'organisation vu de l'intérieur** : Brittany Ellich (Bluesky, ex-GitHub) plaide pour élargir ses compétences au-delà d'une spécialité, mesurer la qualité de l'application plutôt que l'usage de l'IA, et constate que travailler avec l'IA est épuisant. Framer, Mercedes-Benz (FOMO, isolement, surcharge documentaire), Monaco (réintroduire de la friction après des incidents), dbt Labs (mandat « aucun code écrit à la main » pour les nouveaux systèmes, transition difficile). Mentions : VistaPrint (650 ingénieurs, bootcamp de huit semaines, plus de 200 skills partagés), un ancien manager passé de 100 personnes à une entreprise de 4.
3. **Réflexions de vétérans** : Adam Tornhill n'écrit plus de code à la main depuis septembre 2025, gagne en moyenne 2 à 3 fois en vitesse, garde le « test qui échoue d'abord » pour les bugs, et limite sa fatigue décisionnelle à un agent de maintenance et une tâche de fond. Broadwise automatise la QA et recrute des testeurs ; Atlassian (Tom Hombergs) archive tous ses runbooks pour repartir de zéro.
Les enseignements finaux : 2026 a été l'année de l'apprentissage des agents (engagement sérieux fin 2025 ou début 2026), les entreprises non tech internalisent avec un seul ingénieur ce que faisaient des agences, la documentation (PRD, RFC) augmente, les rôles se brouillent, et les mandats IA imposés d'en haut sont rares dans les essais, peut-être par autosélection.

## 4. Citations et noms
**Citations** :
- « Je ne pense pas que les grandes équipes aient encore du sens quand les ingénieurs développent avec l'IA. » (Brittany Ellich ; « I don't think large teams make sense anymore when engineers are building with AI. »)
- « L'IA refera la même erreur à l'infini. » (Cate Huston ; « AI will make the same mistake endlessly. »)
- « Nous ne voulons pas parier l'avenir de notre base de code sur le fait que Claude passe une bonne journée. » (Adam Tornhill ; « we don't want to bet the future of our codebase on Claude having a good day. »)

**Noms cités** :
- *Gergely Orosz* : auteur de la newsletter, organisateur du concours.
- *Neil Kakker* : lauréat du grand prix (« How software engineering changed: a tale of two eras »), traité en partie 1.
- *Cate Huston, Twill* : lauréate « usine logicielle », théorie des garde-fous.
- *Meta, Reuters* : données internes sur l'écart entre volume de code et changements livrés.
- *Brittany Ellich, Bluesky* : lauréate « changement d'organisation », plaidoyer pour des généralistes et de petites équipes.
- *Adam Tornhill, CodeScene* : lauréat « vétérans », revue par tests d'acceptation et outils déterministes.
- *Swizec Teller (Plasmidsaurus), Jasper Croome (Aarden), Daniel Dallos (Dolby OptiView), Nicole Hedley (Headstart), Ankit Jain (Aviator), Adilet Gaparov (Orbito AI)* : finalistes de la catégorie usine logicielle.
- *Jacob Groß (Framer), Paulo Aragao (Mercedes-Benz), Arthur Shi (Monaco), Junaid Rahim (dbt Labs), Dipti Gautam (machtfit)* : finalistes de la catégorie organisation.
- *Pavlo Honcharenko (Broadwise), Tom Hombergs (Atlassian), Ryan Cogswell (DSI)* : finalistes de la catégorie vétérans.
- *Adam Denenberg (VistaPrint), Theresa Fruhwuerth (Miro), Abhishek Chaturvedi (DocuSign)* : mentions sur la diffusion de l'IA au-delà des ingénieurs.
- *Pragmatic Engineer Summit* : conférence du média, le 10 février 2027.

## 5. Mots-clés
agents de code, goulot d'étranglement, garde-fous, organisation produit, compétences, product builder

## Lecture CPO
- **Implications** :
  - Mesurer le flux livré et les incidents, pas le volume de code ni le taux d'usage de l'IA : l'exemple de Meta (+220 % de code, +36 % livré, +40 % d'incidents) est un argument direct pour les comités de pilotage.
  - Budgéter les garde-fous (CI, tests, revue) comme une part significative de la capacité, de l'ordre d'un tiers selon Twill, et anticiper que la CI peut coûter plus que l'IA.
  - Revoir la taille et la composition des équipes : petites équipes, généralistes, PM et designers qui contribuent au code ; la QA et la revue deviennent les postes à renforcer.
  - Les PRD et la documentation reviennent parce que les agents en ont besoin : un levier pour le rôle du PM.
- **Fiabilité** : sélection éditoriale d'essais de lecteurs, majoritairement de startups ; témoignages non vérifiés et biais d'autosélection reconnu par l'auteur (peu de mandats imposés d'en haut). Le chiffre Meta est attribué à Reuters. Sert de baromètre qualitatif, pas de mesure.
- **Maturité** : Tendance émergente : les pratiques (usine logicielle, garde-fous, petites équipes) se diffusent largement en 2026 mais restent surtout documentées dans des startups.
- **Réutilisation** : article OCTO sur « le goulot n'est plus le code » (Meta, Twill, Framer, Broadwise) ; post LinkedIn sur « un tiers de garde-fous » ; table ronde sur la taille des équipes produit à l'ère des agents (Ellich contre l'organisation classique).
