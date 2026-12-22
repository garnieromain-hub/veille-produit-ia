# Avec Gemini Helium, Google efface ses numéros de version… mais pas la confusion

**Référence** : Laurent Delattre, IT for Business, 21 décembre 2026, article d'actualité et d'analyse (annonce produit de Google du 18 décembre), https://www.itforbusiness.fr/gemini-helium-google-modeles-gemini-111376-111376

**Axe** : IA appliquée au produit

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude ; l'article compare le prix de Gemini Helium à celui de Claude Sonnet 5.5 (Anthropic). Les faits sont repris tels que publiés.

## 1. L'idée clé
Avec Gemini Helium, septième modèle Gemini en moins de trois mois, Google baisse fortement le coût par tâche à prix au token inchangé, mais rend sa gamme illisible : des noms d'éléments chimiques qui n'indiquent plus la puissance, des modèles remplacés en quelques semaines, des tarifs qui changent en cours de route. Industrialiser sur Gemini impose de gérer ses modèles comme un portefeuille mouvant.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Gemini Agent](2026-12-10-jdn-gemini-agent-google-entreprise.md) (agent Workspace optimisé pour Neon et routant vers Argon ou Hydrogen, doublement du prix d'entrée d'Argon et Carbon), la fiche [Ce qu'achète un token](2026-12-21-cio-schuman-ce-qu-achete-un-token.md) (l'éditeur fixe à la fois le prix et la quantité de tokens par tâche) et la fiche [GPT-6.3 Astra](2026-12-14-lmi-gpt-6-3-astra-couts-inference.md) (le coût par tâche comme argument commercial).
- **La vitesse de rotation des modèles, chiffrée** : Argon (30 septembre), Carbon (28 octobre), Hydrogen (12 novembre), Neon (18 novembre), Live et Live Translate, Titanium, puis Helium (18 décembre), qui remplace Hydrogen cinq semaines après sa sortie. Les fiches précédentes parlaient de tarifs ; celle-ci montre le rythme auquel un choix de modèle devient obsolète.
- **Une baisse de coût par la consommation, pas par le prix** : même tarif qu'Hydrogen (1,50 $ et 7,50 $ par million de tokens), mais plus de 40 % de tokens de sortie en moins à intelligence égale selon Google DeepMind, et 20 à 30 % d'économie estimée sur des tâches de développement. C'est le pendant favorable du mécanisme décrit dans la fiche Schuman (hausse cachée par la consommation).
- **Une architecture planificateur et exécutants vendue par l'éditeur** : un Neon qui planifie et une flotte de Helium qui exécutent en sous-agents parallèles ; le routage entre modèles devient le schéma de référence proposé par Google.
- **Des incohérences tarifaires documentées** : la fin des prix de lancement le 1er décembre double les tarifs d'Argon et de Carbon (de 2 $ / 10 $ à 4 $ / 20 $), si bien qu'Argon coûte plus cher que Neon, son remplaçant (3 $ / 15 $).
- **Le conseil aux DSI** : évaluations internes et couche d'abstraction pour pouvoir changer de modèle, plutôt que suivre la nomenclature de l'éditeur.

## 3. Résumé
L'article ouvre sur la « course folle » de Google : Helium, annoncé le 18 décembre, remplace Hydrogen cinq semaines après sa sortie. L'auteur regrette l'ancienne hiérarchie lisible (Pro pour la puissance, Flash pour la vitesse), remplacée par des noms d'éléments sans logique explicite, et retrace la chronologie : Argon, modèle de pointe pour le code et la cyberdéfense, d'abord réservé au programme Fairwind ; Carbon, présenté comme le modèle de raisonnement le plus puissant ; Hydrogen, héritier de la lignée Flash ; Neon, modèle équilibré pour le code et les agents, qui évince Argon de l'application ; puis les modèles vocaux, Titanium (version cyber réservée aux partenaires Fairwind Beacon) et Helium.

Helium est présenté comme « l'hydrogène en mieux » : selon Koray Kavukcuoglu (Google DeepMind), il égale le meilleur score d'Hydrogen dès son niveau de réflexion par défaut avec plus de 40 % de tokens de sortie en moins ; Artificial Analysis lui donne 55 points contre 50 ; le raisonnement sur très long contexte passe de 58,5 % à 86,8 % et les attaques par injection indirecte réussies de 3,7 % à 1,3 %. Il vise les gros volumes et les sous-agents.

Côté coût, le tarif ne change pas mais la facture à la tâche baisse : l'auteur rappelle que le prix au token ne suffit pas à juger le coût final. Helium est 25 % moins cher que GPT-6.2 Sol et Claude Sonnet 5.5 (2 $ / 10 $), bénéficie d'une remise de 95 % sur les préfixes de prompt répétés, et devient le modèle par défaut de l'application Gemini et du nouvel agent Gemini. Limites pour les entreprises : sur Google Cloud, il est réservé aux clients vérifiés dans certaines régions et ne fonctionne pas encore avec la Live API. En conclusion, modèles qui apparaissent et disparaissent, tarifs mouvants et noms qui ne disent plus la puissance imposent aux entreprises de gérer leurs modèles comme un portefeuille, avec évaluations internes et couche d'abstraction ; un tableau des tarifs API de la gamme clôt l'article.

## 4. Citations et noms
**Citations** :
- « Jadis, la hiérarchie était lisible : Pro pour la puissance, Flash pour la vitesse. » (Laurent Delattre)
- « Industrialiser sur Gemini impose de gérer ses modèles comme un portefeuille mouvant. » (Laurent Delattre)

**Noms cités** :
- *Google, Google DeepMind, Google Cloud* : éditeur de la gamme Gemini.
- *Koray Kavukcuoglu* : vice-président senior de Google DeepMind, source des chiffres de performance et d'économie de tokens.
- *Gemini Helium, Hydrogen, Neon, Argon, Carbon, Titanium, Live* : modèles de la gamme, avec leur rôle et leur prix.
- *Fairwind, Fairwind Beacon* : programmes de Google réservant certains modèles cyber à des défenseurs et partenaires.
- *Artificial Analysis* : indice d'intelligence indépendant (Helium 55, Hydrogen 50).
- *GPT-6.2 Sol (OpenAI), Claude Sonnet 5.5 (Anthropic)* : modèles concurrents servant de comparaison de prix.
- *AI Studio, Antigravity, Gemini for business* : canaux de déploiement de Helium.
- *The New Stack, The Next Web* : médias cités pour la remise sur préfixes répétés.

## 5. Mots-clés
choix de modèle, routage de modèles, coût par tâche, coûts des tokens, dépendance fournisseur, évaluation

## Lecture CPO
- **Implications** :
  - Concevoir les produits IA avec une couche d'abstraction des modèles : un modèle choisi peut être remplacé ou repositionné en cinq semaines.
  - Maintenir un jeu d'évaluations internes rejouable à chaque sortie de modèle, plutôt que se fier au nom ou au rang dans la gamme.
  - Suivre le coût par tâche réelle, pas le prix au token : à tarif égal, Helium consomme beaucoup moins.
  - Étudier le schéma planificateur et exécutants pour les agents à fort volume.
- **Fiabilité** : journaliste spécialisé, chiffres de performance largement fournis par Google (hors l'indice d'Artificial Analysis) ; certaines sources ne sont pas précisées (benchmark de long contexte, injections) ; calculs tarifaires de l'auteur vérifiables sur les grilles publiques.
- **Maturité** : Tendance émergente : la gestion des modèles comme portefeuille, avec évaluations et routage, devient nécessaire, mais peu d'entreprises l'ont outillée.
- **Réutilisation** : article OCTO ou présentation client sur la gestion d'un portefeuille de modèles (rotation, coût par tâche, abstraction) ; post LinkedIn « sept modèles en trois mois ».
