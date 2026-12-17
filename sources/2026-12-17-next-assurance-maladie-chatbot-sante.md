# L'Assurance Maladie promet un vrai chatbot IA spécialisé en santé pour le printemps 2027

**Référence** : Martin Clavey, Next, 16 décembre 2026, article (sur le rapport de la mission de cadrage publié par le ministère de la Santé le 14 décembre 2026), https://next.ink/274242/lassurance-maladie-promet-un-vrai-chatbot-ia-specialise-en-sante-pour-le-printemps-2027/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Le ministère de la Santé et l'Assurance Maladie veulent ouvrir au printemps 2027 un assistant IA de santé grand public, gratuit et souverain, mais le rapport de cadrage le conçoit avec prudence : un premier niveau sans identification ni personnalisation ni recommandation de médicament, et des réponses encadrées par des arbres de décision validés, pas par un modèle de langage seul.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [IA dans l'État : L'Assistant décolle](2026-12-15-silicon-ia-etat-assistant-chantiers.md) (assistant interne aux agents publics), la fiche [Cnil et HAS, responsabilité des déployeurs d'IA en santé](2026-12-01-itsocial-cnil-has-ia-sante-deployeurs.md) (cadre de gouvernance des établissements) et le discours dominant (les chatbots santé grand public d'OpenAI, Anthropic, Microsoft et Perplexity, fondés sur un modèle généraliste).
- **Un produit public découpé en niveaux de risque** : niveau 1 au printemps 2027, sans identification, sans texte nouveau ni marquage CE ; niveau 2 en 2028, personnalisé via Mon espace santé et le DMP. Le périmètre fonctionnel est calibré pour éviter un nouveau cadre réglementaire, un arbitrage qui devient un choix de conception.
- **Le LLM n'est pas le moteur de la décision** : le rapport recommande de s'appuyer sur des arbres de décision, en partant des algorithmes du finlandais Duodecim (plateforme Omaolo, évaluation jugée sûre dans 97,6 % des cas sur 877 patients). À contre-courant des chatbots santé des grands éditeurs.
- **Une doctrine de réponse fixée hors de l'équipe produit** : création d'une instance scientifique rattachée à la HAS pour définir la doctrine et les arbres de décision. La Cnil et la HAS responsabilisaient les déployeurs ; ici, la validation clinique est confiée à une instance dédiée.
- **Une identité produit propre** : le service doit être distinct d'ameli et de santé.fr, avec accessibilité en FALC testée auprès des publics concernés.
- **Le flou sur la maîtrise d'œuvre** : pilotage stratégique par le ministère et l'Assurance Maladie, mais personne n'est désigné pour construire, alors qu'Alan, Capgemini, Doctolib, Mistral AI et PaperDoc ont été auditionnés.

## 3. Résumé
Next part de l'annonce conjointe du ministère et de l'Assurance Maladie : « déployer un assistant IA grand public, gratuit, souverain, sécurisé et accessible à tous », après la publication du rapport de cadrage le 14 décembre. Le projet découle de l'annonce de Sébastien Lecornu en juin sur l'IA dans les administrations, qui prévoyait un assistant santé dans ameli. L'article replace l'initiative dans un contexte de chatbots santé lancés cette année par OpenAI, Anthropic, Microsoft et Perplexity, d'assouplissement par la FDA de la surveillance de certains dispositifs à base d'IA, et de mises en garde de l'ANSM. Il détaille le calendrier du rapport (daté d'octobre) : prototype fin 2026, version expérimentale début 2027, ouverture au public fin du premier trimestre 2027, second niveau en 2028. Le premier niveau répond à des besoins généraux (comprendre une maladie, réagir à un symptôme, trouver un professionnel, comprendre une ordonnance, préparer une consultation) sans personnalisation ni recommandation de médicament. Le second passera « d'une information valable pour tous à une information propre à chacun », sans que les fonctionnalités soient précisées. Parmi les 23 recommandations : une instance scientifique auprès de la HAS, une identité propre, des arbres de décision inspirés de Duodecim et d'Omaolo plutôt qu'un modèle de langage seul, l'accessibilité en FALC. L'article termine sur les auteurs du rapport, le pilotage et les acteurs privés consultés, en relevant que la maîtrise d'œuvre reste non désignée.

## 4. Citations et noms
**Citations** :
- « Déployer un assistant IA grand public, gratuit, souverain, sécurisé et accessible à tous », ministère de la Santé et Assurance Maladie
- Passer « d'une information valable pour tous à une information propre à chacun », rapport de la mission de cadrage, sur le second niveau

**Noms cités** :
- *Assurance Maladie, ministère de la Santé* : porteurs du projet et du pilotage stratégique.
- *Martin Clavey* : journaliste de Next, auteur de l'article.
- *Sébastien Lecornu* : à l'origine de l'annonce de juin sur l'IA dans les administrations, dont l'assistant santé dans ameli.
- *Stéphanie Allassonière, Laurent Cytermann (DGCS)* : auteurs du rapport de cadrage, avec le directeur d'EuroCommons à la Caisse des dépôts.
- *Haute Autorité de santé (HAS)* : future tutelle de l'instance scientifique qui fixera la doctrine de réponse.
- *Duodecim, Omaolo* : éditeur finlandais d'algorithmes médicaux et plateforme qui les utilise, modèle de référence (Liu et al., 2024 : 97,6 % d'évaluations sûres sur 877 patients).
- *Mon espace santé, Dossier Médical Partagé, ameli, santé.fr* : services publics existants, socle du niveau 2 et identités dont le service doit se distinguer.
- *ANSM, FDA* : régulateurs cités pour leur prudence (France) et leur assouplissement (États-Unis).
- *OpenAI, Anthropic, Microsoft, Perplexity* : éditeurs de chatbots santé grand public lancés en 2026.
- *Alan, Capgemini, Doctolib, Mistral AI, PaperDoc* : acteurs privés auditionnés.
- *FALC* : méthode « facile à lire et à comprendre ».

## 5. Mots-clés
conception de produits IA, santé, réglementation, souveraineté, humain dans la boucle

## Lecture CPO
- **Implications** :
  - Découper un produit IA sensible en niveaux de risque, chacun avec son périmètre fonctionnel et son régime réglementaire, plutôt que viser d'emblée le service complet.
  - Pour les domaines critiques, combiner des règles validées (arbres de décision) et un modèle de langage pour la formulation : un patron d'architecture à proposer aux clients en santé, assurance ou finance.
  - Séparer la doctrine métier (qui décide de ce qu'on répond) de l'équipe produit (qui construit) : une gouvernance à transposer aux produits IA réglementés.
  - Côté secteur public : sans maîtrise d'œuvre désignée, le calendrier de printemps 2027 reste fragile.
- **Fiabilité** : article de presse indépendante, fondé sur un rapport public et un communiqué ministériel ; le chiffre Omaolo vient d'une étude citée par le rapport (Liu et al., 2024) ; rien sur le budget ni sur l'équipe de réalisation.
- **Maturité** : Signal faible : un projet au stade du cadrage, avec un prototype annoncé pour fin 2026 et aucune réalisation publique.
- **Réutilisation** : présentation client en santé ou assurance sur les produits IA à risque (niveaux, arbres de décision, instance de validation) ; table ronde sur l'IA dans le service public ; post LinkedIn « l'État ne confie pas le diagnostic à un LLM ».
