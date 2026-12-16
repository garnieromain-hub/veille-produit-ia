# Avec Skydive, OpenAI révolutionne l'agent Computer Use

**Référence** : Laurent Delattre, IT for Business, 15 décembre 2026, article d'actualité, https://www.itforbusiness.fr/openai-skydive-agent-computer-use-temps-reel-111154

**Axe** : IA appliquée au produit

## 1. L'idée clé
Avec Skydive, OpenAI fait passer l'agent qui pilote un ordinateur du tour par tour (capture d'écran, appel au modèle, action) au temps réel : un flux vidéo continu de l'écran et la voix de l'utilisateur, traités par un modèle GPT-6. Résultat annoncé : des tâches 17 fois plus rapides, et un agent qu'on peut interrompre comme un collègue. Aux DSI européennes de profiter du délai de disponibilité pour définir cas d'usage et gouvernance.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Google et l'agent Gemini en entreprise](2026-12-10-jdn-gemini-agent-google-entreprise.md) (agents autonomes intégrés à la suite bureautique), la fiche [AutomationBench](2026-12-14-silicon-automationbench-defauts-benchmarks-agentiques.md) (fiabilité des benchmarks agentiques) et le discours dominant selon lequel les agents « computer use » sont lents et peu fiables, réservés aux démonstrations.
- **Un changement d'interaction, pas seulement de vitesse** : flux vidéo continu et voix au lieu de captures successives ; l'utilisateur peut reprendre la souris à tout moment, et une pause de quelques secondes précède les envois de messages et suppressions définitives. L'agent devient un pilotage partagé plutôt qu'une tâche déléguée.
- **Des chiffres de vitesse qui changent l'usage** : une tâche OSWorld passe de 11 à 2 minutes à précision comparable (17 fois plus rapide, 26 fois en mode « Fastest »), selon OpenAI. Le point de départ reste faible : Ironclad mesure que les agents d'OpenAI ne remplissent qu'un peu plus de la moitié des critères sur des tâches de gestion de contrats.
- **L'accessibilité comme cas d'usage vitrine** : présentation avec deux cofondateurs atteints de dystrophie musculaire, dont l'un monte une vidéo à la voix sous Adobe Premiere ; un angle produit plus parlant que les cas bureautiques.
- **Un quota plutôt qu'un prix au token** : environ cinq heures d'usage automatisé par semaine en Business Premium ; l'Europe (Pro, EEE, Royaume-Uni, Suisse) attend, sans explication.

## 3. Résumé
L'auteur rappelle l'historique : Computer Use d'Anthropic fin 2024, puis Operator et le modèle CUA d'OpenAI en janvier 2025, qui réussissait 38 % des tâches OSWorld contre 72 % pour un humain. Il décrit le « syndrome du diaporama » : les agents actuels prennent une capture, lisent l'arbre d'accessibilité, interrogent le modèle puis agissent ; sur OSWorld 2.1, le Computer Use de ChatGPT met 11 minutes par tâche en moyenne, et Ironclad constate des résultats moyens sur les contrats. Skydive « rompt radicalement » avec cette logique : flux vidéo et voix, modèle GPT-6, 17 à 26 fois plus rapide selon OpenAI, interruption possible, pause de sécurité avant les actions irréversibles. L'auteur imagine des scénarios professionnels qu'OpenAI ne détaille pas : ressaisie entre ERP et portail fournisseur, rapprochements comptables, CRM mis à jour à la voix après un rendez-vous, en alternative à la RPA et à ses scripts fragiles. Le coût reste à évaluer (cinq heures par semaine en Business Premium). OpenAI met en avant l'accessibilité avec Danny Kurtzman et Steve Way (The Good Bad Things), et Ryan Hileman, ingénieur de l'équipe. Limites : macOS seulement, Windows « bientôt » sans date, abonnés Pro européens exclus pour l'instant. Conclusion : les DSI européennes ont un délai pour cadrer cas d'usage, gouvernance, usage et confidentialité d'un agent qui voit tout l'écran.

## 4. Citations et noms
**Citations** :
- « Skydive rompt radicalement avec la logique du tour par tour. » Laurent Delattre
- « Le choix n'est pas qu'un bon coup de comm'. » Laurent Delattre, à propos de l'accessibilité

**Noms cités** :
- *Skydive* : nouvel agent temps réel d'OpenAI pour piloter un Mac.
- *Operator, CUA* : premier agent et modèle « computer use » d'OpenAI (janvier 2025), point de comparaison.
- *Anthropic, Computer Use* : pionnier de la catégorie (fin 2024).
- *OSWorld, OSWorld 2.1* : benchmark de tâches sur ordinateur, source des chiffres de vitesse et de réussite.
- *Ironclad* : éditeur de gestion de contrats, auteur d'une évaluation des agents d'OpenAI.
- *Danny Kurtzman, Steve Way (The Good Bad Things)* : créateurs atteints de dystrophie musculaire, cas d'accessibilité.
- *Ryan Hileman* : ingénieur produit d'OpenAI, lui aussi concerné par un handicap des mains.
- *RPA* : automatisation par scripts, alternative que Skydive pourrait concurrencer.

## 5. Mots-clés
agents IA, autonomie des agents, accessibilité, gouvernance des agents, confidentialité, automatisation

## Lecture CPO
- **Implications** :
  - Revoir les cas d'usage RPA et de ressaisie entre applications : un agent temps réel supervisé peut remplacer des scripts fragiles sans intégration API.
  - Concevoir les produits IA autour de l'interruption et de la reprise en main (pause avant action irréversible, reprise de la souris) : c'est un motif d'interaction à copier.
  - Préparer la gouvernance avant l'arrivée en Europe : un agent qui voit tout l'écran pose des questions de confidentialité, de journalisation et de périmètre d'action.
- **Fiabilité** : chiffres de vitesse et de précision fournis par OpenAI, sans mesure indépendante ; les cas d'usage professionnels sont imaginés par l'auteur, pas par OpenAI ; seule donnée externe : Ironclad, sur la génération précédente.
- **Maturité** : Tendance émergente : la catégorie existe depuis deux ans, mais le temps réel est une annonce, limitée à macOS et hors Europe pour les abonnés Pro.
- **Réutilisation** : post LinkedIn « de la délégation au pilotage partagé » ; atelier client sur la fin de la RPA ; article OCTO sur les motifs d'interaction des agents (interruption, pause, reprise).
