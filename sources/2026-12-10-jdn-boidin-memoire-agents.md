# Agents IA : le vrai chantier, c'est la mémoire qu'on leur donne

**Référence** : Yoann Boidin (Taladata), Journal du Net, 9 décembre 2026, tribune (chronique), https://www.journaldunet.com/intelligence-artificielle/1559983-agents-ia-le-vrai-chantier-c-est-la-memoire-qu-on-leur-donne/

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
Pour un agent IA, la mémoire qu'on lui fournit (données historisées, décisions écrites, contexte partagé) compte davantage que le modèle : sans elle, il comble les vides par des réponses plausibles mais incohérentes d'une session à l'autre. Les modèles progresseront pour tous ; la différence entre entreprises viendra de cette mémoire.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Sacolick, couche de contexte](2026-12-02-cio-sacolick-couche-contexte-ia.md) (vision DSI, centralisée et outillée), la fiche [standards de portabilité du contexte](2026-12-09-cio-standards-portabilite-contexte-agents.md) (la mémoire accumulée exclue de la portabilité, nouveau verrou) et le discours dominant sur l'ingénierie du contexte.
- **Un retour d'expérience à petite échelle** : un praticien qui fait tourner trois agents depuis plus d'un an montre le symptôme concret (des recommandations contradictoires d'une session à l'autre sur l'endroit où nettoyer les données), là où Sacolick raisonnait à l'échelle d'un SI.
- **Les décisions écrites comme couche de mémoire à part entière** : au-delà des données et des conventions, l'auteur insiste sur la trace des décisions prises, ce qui a fait disparaître la plupart des erreurs dans son cas.
- **Séparer l'IA qui propose des données qui calculent** : les indicateurs vivent dans dbt, versionnés et testés, et l'agent ne les recalcule pas. Une règle d'architecture simple, transposable à une équipe produit.
- **Un prolongement vers la « mémoire de marque »** : les moteurs de réponse lisent ce que le web dit de l'entreprise et comblent les vides de la même façon. Apport secondaire, hors du sujet agents internes.

## 3. Résumé
L'auteur part de plus d'un an passé à construire un système d'agents pour le SEO : il devait sans cesse redonner aux agents le contexte du client, l'historique et les décisions passées. Il raconte un cas sur une architecture data : un agent recommandait, session après session, de nettoyer les données à des endroits différents (n8n, BigQuery, scripts Python), sans se souvenir de ses conseils précédents ; chaque recommandation tenait isolément, l'ensemble était chaotique. Il a corrigé en rédigeant une charte data et des notes de projet, après quoi les erreurs ont presque disparu. Il en tire trois couches de mémoire : la donnée historisée, les décisions écrites et le contexte partagé (conventions, vocabulaire, règles). Il décrit son propre système : séparation stricte entre l'IA qui propose et les données qui calculent, calculs et indicateurs dans dbt sous forme de modèles versionnés et testés, trois agents (technique, business, marketing) qui partagent un carnet de bord dans Obsidian, et lui qui décide. Il élargit ensuite à la « mémoire de marque » : ChatGPT, Gemini ou les AI Overviews s'appuient sur ce que le web dit d'une entreprise et comblent les informations absentes ou contradictoires. Il propose cinq étapes pour commencer : écrire les décisions, historiser les données, versionner les règles de calcul, garder une seule source de vérité par sujet, définir ce que l'agent doit relire avant d'agir. Conclusion : les modèles progresseront, la différence viendra de la mémoire qu'on leur donne.

## 4. Citations et noms
**Citations** :
- « Le modèle compte moins que la mémoire qu'on lui donne », Yoann Boidin.

**Noms cités** :
- *Yoann Boidin, Taladata* : auteur, praticien qui décrit son propre système d'agents.
- *n8n, BigQuery, Python* : outils entre lesquels l'agent hésitait pour le nettoyage des données.
- *dbt* : outil où vivent les calculs et indicateurs versionnés et testés.
- *Obsidian* : carnet de bord partagé par les trois agents.
- *ChatGPT, Gemini, AI Overviews* : moteurs de réponse cités pour la « mémoire de marque ».

## 5. Mots-clés
ingénierie du contexte, agents IA, gestion des connaissances, gouvernance des données, retour d'expérience

## Lecture CPO
- **Implications** :
  - Faire des décisions produit écrites (ADR, journal de décisions) une matière première des agents, pas seulement une trace pour les humains : c'est ce que l'agent doit relire avant d'agir.
  - Ne jamais laisser un agent recalculer un indicateur : le brancher sur une couche de métriques versionnée et testée.
  - Définir, pour chaque agent de l'équipe, la liste de ce qu'il doit relire en début de session ; c'est une spécification produit à part entière.
- **Fiabilité** : chronique d'un prestataire (Taladata) qui présente sa propre méthode ; retour d'expérience individuel, sans chiffre ni mesure de l'amélioration au-delà de « les erreurs ont presque disparu ». Intérêt commercial modéré mais réel.
- **Maturité** : Tendance émergente : l'ingénierie du contexte et de la mémoire des agents est largement discutée, mais les pratiques restent artisanales.
- **Réutilisation** : post LinkedIn « vos agents n'ont pas de mémoire, ils ont vos décisions écrites (ou pas) » ; article OCTO sur l'agent comme produit, section mémoire et contexte ; atelier client pour cartographier les trois couches de mémoire d'un cas d'usage.
