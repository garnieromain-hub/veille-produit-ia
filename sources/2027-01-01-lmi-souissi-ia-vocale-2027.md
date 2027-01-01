# IA vocale : 2027, l'année du passage à l'échelle dans les entreprises

**Référence** : Mohamed Ali Souissi, Le Monde Informatique, 31 décembre 2026, article d'analyse, https://www.lemondeinformatique.fr/donnees-ia/ia-vocale-2027-l-annee-du-passage-a-l-echelle-dans-les-entreprises

**Axe** : IA appliquée au produit

## 1. L'idée clé
Après une vague de lancements de modèles vocaux en temps réel fin 2026, 2027 sera l'année du déploiement à grande échelle des agents vocaux en entreprise. Mais leur généralisation ne se jouera pas sur le prix à la minute : elle dépendra de leur fiabilité et du coût par demande résolue.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Avec Skydive, OpenAI révolutionne l'agent Computer Use](2026-12-16-itforbusiness-openai-skydive-computer-use.md) (voix et écran en temps réel sur le poste) et la fiche [Meta prépare Muse for Enterprise pour conquérir les grands comptes](2026-12-21-lmi-meta-muse-for-enterprise.md). Discours dominant : les agents vocaux remplacent progressivement les centres d'appels, et le débat porte sur le prix à la minute.
- **Le changement d'architecture, expliqué** : les modèles « speech-to-speech » traitent directement le signal audio et écoutent pendant qu'ils parlent (duplex intégral), au lieu de l'enchaînement transcription, génération, synthèse. Conséquence produit : l'agent doit gérer l'interruption et savoir ce que l'utilisateur a déjà entendu (exemple du patient qui corrige une date de rendez-vous).
- **Deux choix de conception opposés** : Familiar mise sur un modèle unique qui raisonne pendant la conversation, Meta sépare le dialogue de l'exécution des tâches (l'agent continue de parler pendant qu'il cherche un vol et modifie la réservation). C'est un choix de conception, pas seulement de fournisseur.
- **Le coût par demande résolue comme indicateur** : les tarifs publics pour 1 000 heures vont de 1 000 $ (Fish Audio) à 5 400 $ (Google), mais ne couvrent pas les mêmes prestations (outils et raisonnement facturés à part) ; le vrai coût dépend des transferts et rappels nécessaires pour clore un dossier.
- **Des mesures de fiabilité publiques** : les classements de Cekura montrent que la tâche principale est accomplie dans 78,6 % à 90,5 % des cas selon le modèle, mais qu'un scénario ne réussit trois fois de suite que dans 28,6 % à 50 % des cas, et que l'émotion exprimée seulement par l'intonation n'est détectée que 3 fois sur 90. Aucun classement n'évalue le français.

## 3. Résumé
L'article part d'un chiffre de Gartner : moins de 10 % des interactions vocales sont entièrement automatisées en 2026, plus de 70 % le seraient en 2030, et 2027 en serait l'étape de déploiement. Il décrit ensuite l'accélération technique : Google, Meta, OpenAI et Alibaba ont lancé des modèles de conversation en temps réel en deux semaines, avec des modèles « speech-to-speech » en duplex intégral, illustrés par la prise de rendez-vous médicaux. Les usages sont engagés mais partiels : selon Avoxi et Metrigy (200 responsables), 55 % des multinationales utilisent déjà des agents vocaux et 92 % les utilisent ou prévoient de le faire d'ici deux ans, mais elles les ont déployés dans 17 pays sur 37 servis en moyenne. Les témoignages publiés par OpenAI montrent le passage à l'échelle : Retell AI passe de 30 millions d'appels mensuels début 2026 à plus de 100 millions en septembre, Anker atteint 80,4 % de résolution au support de premier niveau, EliseAI a supprimé 23 000 lignes de code en passant à GPT-Live-1. L'auteur compare deux architectures (Familiar, modèle de 27 milliards de paramètres à 940 ms avant le premier mot ; Meta, qui sépare dialogue et exécution), puis le coût, premier arbitrage, en relevant les tarifs publics et leurs périmètres différents. Il aborde la fiabilité avec les classements de Cekura, puis les réserves : sessions simultanées limitées chez Google, données hébergées à Singapour et Pékin pour Alibaba, licence de Fish Audio payante au-delà de 500 000 $ de chiffre d'affaires, pas d'évaluation en français. Il termine sur l'extension de la commande vocale au poste de travail avec Skydive (conservation des données 30 jours en cas d'alerte, service non disponible pour les abonnés Pro de l'EEE, du Royaume-Uni et de la Suisse).

## 4. Citations et noms
**Citations** :
- « Moins de 10 % des interactions vocales sont entièrement automatisées dans les entreprises en 2026 » (Mohamed Ali Souissi, d'après Gartner)
- « Leur généralisation dépendra de leur fiabilité et de leur coût par demande résolue. » (Mohamed Ali Souissi)

**Noms cités** :
- *Gartner* : part des interactions vocales automatisées en 2026 et prévision 2030.
- *Avoxi, Metrigy* : enquête sur le déploiement des agents vocaux dans les multinationales.
- *Google (Gemini Live Duplex 1), Meta (Muse Realtime Voice), OpenAI (GPT-Live-1.2, Skydive), Alibaba (Qwen-Audio-4-Live)* : modèles vocaux en temps réel lancés fin 2026.
- *Familiar, Fish Audio (Realtime1-Mini), Kyutai (Moshi)* : acteurs alternatifs, dont deux architectures ou licences contrastées.
- *Retell AI, Anker, EliseAI (Tony Stoyanov, directeur technique)* : témoignages clients publiés par OpenAI.
- *Cekura* : classements de fiabilité, de régularité (Pass³) et de détection des émotions.
- *VentureBeat* : source des précisions d'OpenAI sur la conservation des données de Skydive.

## 5. Mots-clés
agents vocaux, conception de produits IA, service client, fiabilité, coût par tâche, evals

## Lecture CPO
- **Implications** :
  - Piloter un agent vocal au coût par demande résolue (transferts et rappels compris), pas au prix à la minute affiché.
  - Mesurer la régularité, pas seulement le taux de réussite : un scénario qui passe une fois sur deux ne tient pas en production. Construire ses propres evals en français, puisqu'aucun classement public ne le couvre.
  - Concevoir les parcours vocaux pour l'interruption et la correction en cours de phrase, et choisir explicitement entre modèle unique et séparation dialogue / exécution.
  - Vérifier la localisation des données et les conditions de licence avant de retenir un modèle (Alibaba, Fish Audio).
- **Fiabilité** : journaliste spécialisé ; chiffres sourcés (Gartner, Avoxi-Metrigy, Cekura, tarifs publics), mais plusieurs exemples clients proviennent de témoignages publiés par OpenAI et les performances de Familiar sont déclarées par la start-up. L'article signale lui-même les limites des comparaisons de prix et des classements.
- **Maturité** : Tendance émergente : les déploiements existent et grossissent vite, mais restent partiels (17 pays sur 37) et moins de 10 % des interactions sont automatisées.
- **Réutilisation** : présentation client sur la relation client vocale (coût par demande résolue, tableau de fiabilité Cekura) ; post LinkedIn « 90 % de réussite, 50 % de régularité : ce que les démos d'agents vocaux ne montrent pas » ; article OCTO sur les evals d'agents conversationnels.
