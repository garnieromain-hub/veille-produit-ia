# Machines I Built in My Sleep

**Référence** : Ethan Mollick, One Useful Thing, 21 décembre 2026, billet de blog (essais de modèles et étude exploratoire), https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep

**Axe** : IA appliquée au produit (Transformation des entreprises)

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude, développé par Anthropic, dont le modèle Opus 5.6 est au centre du billet. Les essais et chiffres sont repris tels qu'Ethan Mollick les présente, sans évaluation propre. Romain doit relire la fiche avant toute réutilisation publique.

## 1. L'idée clé
Avec la dernière génération de modèles, dont Claude Opus 5.6, une seule personne peut obtenir en une nuit ou quelques heures des réalisations complètes : machine simulée, film de 49 minutes entièrement codé, jeu jouable, article de recherche, outil pédagogique. Ce qui compte désormais, c'est la direction donnée par un expert plus que le travail d'exécution. Décider quelles tâches restent sous responsabilité humaine devient un choix que dirigeants et pouvoirs publics doivent faire délibérément.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Willison sur Claude 5.6](2026-12-22-willison-claude-5-6-sonnet-opus.md) (essais ludiques des mêmes modèles, centrés sur la politique d'usage), la fiche [Silicon sur Copilot Cowork](2026-11-24-silicon-copilot-cowork-valeur-metier.md) (estimations de gain de temps à partir des tâches O*NET) et le billet précédent de l'auteur, « Fable 5.2 and Jagged AGI » (novembre 2026, repéré sans fiche), sur les échecs de nature nouvelle des modèles.
- **Une mesure à grande échelle de la « frontière irrégulière »** : 5 327 tâches tirées d'O*NET sur 806 métiers, exécutées par des agents et notées par d'autres IA. 52 % des tâches ordinaires sont jugées prêtes à l'emploi et 33 % demandent environ 30 minutes de travail humain ou moins ; 11 % seulement pour les versions les plus difficiles. Avec des juges plus sévères, ces taux tombent à 42 % et 8 %. Copilot Cowork appliquait des pourcentages d'études antérieures ; ici, les tâches sont réellement tentées.
- **La relecture par l'IA améliore fortement les cas durs** : sur les cas difficiles, une revue par l'IA fait passer la part prête à l'emploi de 13 % à 35 %, sans intervention humaine.
- **Le coût d'un projet d'une personne, chiffré** : le jeu *Times Table* coûterait environ 1 900 dollars d'API, ou tiendrait dans les limites hebdomadaires d'un abonnement à 200 dollars ; le film environ 4 000 dollars d'API. C'est un ordre de grandeur rare pour un prototype complet.
- **Une recherche académique de bout en bout sur une consigne d'une ligne** : 245 Go de comptes publics britanniques, 8,7 millions de propriétaires reliés à 11,1 millions d'entreprises, code d'analyse écrit par le modèle, relecture par un modèle concurrent. Willison montrait des démonstrations ; Mollick pousse jusqu'au livrable professionnel et pose la question de l'afflux d'articles écrits par IA dans les revues.
- **L'alerte sur le vivier d'experts** : si le travail d'entrée de carrière est délégué, la filière qui forme les futurs experts, ceux qui savent diriger l'IA, s'érode.

## 3. Résumé
Le billet s'ouvre sur une vidéo de l'auteur tapant sur un plan de travail nu : GPT-6.3 Astra retrouve le texte tapé et l'anime, avec des usages utiles mais aussi un risque de surveillance. Trois laboratoires (Google, OpenAI, Anthropic) ont sorti de nouveaux modèles en six semaines, chacun disant que l'IA aide à construire son successeur. Mollick enchaîne les essais avec Opus 5.6. Le premier : en une nuit, une machine à engrenages de laiton virtuels, poulies et ficelles qui forme un modèle de langage mécanique de 24 mots et dit si le thé est chaud, avec un film explicatif de 12 minutes. Le deuxième : une adaptation de *L'Appel de Cthulhu* sans générateur d'images ni de vidéo, soit un film de 49 minutes produit par environ 87 000 lignes de code (simulation de croissance d'arbres, d'érosion, de tissus), avec une voix ElevenLabs ; il relève de bons et de moins bons choix créatifs. Le troisième : un jeu, *Times Table*, choisi par le modèle parmi onze concepts et construit en trois heures et demie environ, où changer l'année change le genre et les règles. Mollick en tire une réflexion : la direction experte compte plus que le travail brut, même si un jeu jouable n'est pas un produit commercial. Viennent ensuite un article de recherche (« le cheval ou le jockey ») sur l'effet des fondateurs, produit à partir d'une consigne d'une ligne et relu par GPT-6.3 Astra, puis un outil pédagogique pour ses trois classes de 72 étudiants. Ce dernier mène des points d'étape hebdomadaires, joue un client fictif et commente les brouillons sans écrire le travail ; il est tenu à part du LMS Canvas pour des raisons réglementaires et n'a pas encore servi en cours. L'auteur évoque ses agents personnels (Muse, Duet, Dot, Grok Bot, Gemini Assistant), qui ont repéré un problème médical, corrigé des erreurs fiscales et négocié avec des services clients. Le cœur chiffré suit : la cartographie de la frontière irrégulière sur 5 327 tâches O*NET. Mollick en donne les limites : tâches fictives, IA juge de l'IA, 28 % seulement des tâches d'un métier faisables entièrement sur ordinateur, vérification par sondage. Il conclut sur l'inquiétude liée à l'emploi, l'érosion du vivier d'experts, la nécessité de décider délibérément quelles tâches exigent une responsabilité humaine, et invite à tenter un projet ambitieux pendant les fêtes en observant les choix de l'IA. En note : il ne reçoit pas de financement des laboratoires mais n'est pas facturé pour les tokens pendant ses essais.

## 4. Citations et noms
**Citations** :
- « C'est une bonne nouvelle pour ceux qui ont déjà une expertise. » (« That is good news for people who already have expertise. »), Ethan Mollick
- « Si les entreprises confient ce travail à l'IA parce que c'est moins cher, elles économisent aujourd'hui et manqueront d'experts demain. » (« If companies hand that work to AI because it is cheaper, they save money now and run out of experts later. »), Ethan Mollick
- « Je pense que c'est un choix, que les pouvoirs publics et les dirigeants devraient faire délibérément » (« I think that is a choice, and one that policymakers and company leaders should make on purpose »), Ethan Mollick, sur les tâches qui exigent une responsabilité humaine

**Noms cités** :
- *Ethan Mollick* : chercheur et auteur de One Useful Thing, auteur des essais et de l'étude.
- *Anthropic (Claude Opus 5.6, abonnement Ultra)* : modèle principal des essais.
- *OpenAI (GPT-6.3 Astra)* : lecture de la frappe au clavier et relecture de l'article de recherche.
- *Google (Gemini 4 Carbon, Gemini Assistant)* : troisième laboratoire de la frontière.
- *ElevenLabs* : voix du film.
- *Muse, Duet, Dot, Grok Bot* : agents personnels utilisés par l'auteur.
- *O*NET* : base des tâches et métiers du département américain du Travail, socle de l'étude.
- *Frontière irrégulière (jagged frontier)* : concept forgé par l'auteur et ses coauteurs sur l'inégalité des capacités de l'IA.
- *Canvas* : LMS de l'université, conservé pour les données sensibles.

## 5. Mots-clés
prototypage, agents IA, automatisation des tâches, talents juniors, emploi, coûts d'inférence

## Lecture CPO
- **Implications** :
  - Pour les équipes produit : un prototype complet (jeu, outil, analyse de données) se chiffre désormais en heures et en centaines à milliers de dollars de calcul. Le goulot devient le jugement et la direction, ce qui plaide pour investir dans la capacité à cadrer et à critiquer plutôt que dans l'exécution.
  - Les chiffres de l'étude O*NET donnent un ordre de grandeur pour un business case, à condition d'en garder les limites (IA juge de l'IA, tâches fictives) et de distinguer tâches ordinaires et difficiles.
  - La revue d'un agent par un autre agent (de 13 % à 35 % de cas durs exploitables) est une pratique à tester dans les chaînes d'evals.
  - Côté organisation : protéger les parcours juniors, sinon il n'y aura plus d'experts pour diriger les agents.
- **Fiabilité** : chercheur indépendant influent, sans financement des laboratoires mais avec des tokens non facturés pendant les essais. L'étude est exploratoire, conduite et notée par des IA, vérifiée par sondage. Les dépôts sont publiés en open source, ce qui permet de vérifier. Le billet comporte des incohérences de noms (*Times Table* / *Time Table*, Astra 6.3).
- **Maturité** : Tendance émergente : les démonstrations d'une personne produisant des livrables complets se multiplient, mais leur passage en production et leur qualité professionnelle restent à démontrer.
- **Réutilisation** : post LinkedIn sur le coût d'un prototype complet (1 900 dollars, trois heures et demie) ; présentation client sur la frontière irrégulière avec les chiffres O*NET et leurs limites ; table ronde sur les juniors et le vivier d'experts ; article OCTO sur la place du jugement produit.
