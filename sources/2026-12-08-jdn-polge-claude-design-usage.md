# Claude Design : comment bien l'utiliser

**Référence** : Benjamin Polge, Journal du Net, 7 décembre 2026, article (test pratique), https://www.journaldunet.com/intelligence-artificielle/1559895-comment-bien-utiliser-claude-design/

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
Claude Design, outil de conception visuelle intégré à Claude.ai depuis avril 2026, produit des maquettes, decks et affiches exploitables en un quart d'heure, mais la qualité dépend presque entièrement de la référence qu'on lui fournit : avec un design system importé, le rendu est « quasi production ready » ; sans, il reste générique. L'outil accélère le prototypage sans remplacer la direction artistique humaine.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [École de Dao, « faire, c'est décider »](2026-12-02-octo-school-of-product-dao-faire-cest-decider.md), qui citait Claude Design comme gain de temps (une journée au lieu d'un mois) sans le tester, et la fiche [Willison sur les « UI smells » des LLM](2026-12-07-willison-llm-ui-smells.md), qui pointait le rendu standardisé des interfaces générées.
- **Un test chronométré sur deux cas** : création ex nihilo (marque fictive Kryos : deck de 15 diapositives en 15 minutes, site e-commerce en 15 minutes, trois affiches en 6 minutes) et modernisation d'un existant (home du JDN, 13 minutes d'analyse du code). On passe de l'anecdote à des ordres de grandeur.
- **Le design system comme facteur décisif** : depuis la mise à jour de juin, Claude extrait la charte (couleurs, typographies, composants) du code ou des fichiers et vérifie ses créations par rapport à elle. Le constat de Willison sur l'uniformité trouve ici sa parade : fournir une référence.
- **Des limites d'usage collectif** : pas de versionnage, édition à plusieurs « rudimentaire ». L'outil reste individuel, ce qui freine son usage dans une équipe produit.
- **Un coût caché dans le quota** : Claude Design consomme le même quota de jetons que Claude.ai, Claude Code et Cowork, dans les abonnements de 20 à 200 $ par mois.

## 3. Résumé
L'auteur part d'un constat : Claude Design, lancé en avril 2026 et déjà mis à jour quatre fois, reste sous-estimé. Il présente d'abord l'offre : inclus dans les abonnements payants (Pro à 20 $, Max à 200 $ par mois), même quota de jetons que les autres produits d'Anthropic, export vers Canva, Gamma et Adobe ; mais pas de versionnage et une coédition rudimentaire. Il décrit ensuite deux façons de démarrer : avec un design system (importé par GitHub, connecteurs ou fichiers, que Claude analyse puis utilise pour vérifier et corriger ses créations depuis juin) ou sans, plus rapide mais plus générique. L'accès se fait par l'onglet Artifacts ou dans une conversation ; l'ancienne interface disparaît le 14 décembre. Premier test, from scratch : la marque fictive Kryos (vêtements de haute montagne). L'auteur impose dans son prompt que Claude pose d'abord des questions sur ses goûts (quatre questions). Le deck investisseurs sort en 15 minutes, proche d'un livrable final ; le site e-commerce, en 15 minutes aussi, est réaliste mais proche des templates Shopify ; trois directions d'affiches pour le métro parisien sortent en 6 minutes, éditables par sélection de zone. Second test : la home du Journal du Net, importée en zip avec le CSS ; 13 minutes d'analyse, puis trois versions modernisées (La Une, Le Desk, Mosaïque), nettement plus qualitatives que les créations ex nihilo. Conclusion : l'outil ne remplacera pas une agence, mais accélérera le prototypage, surtout pour les petites entreprises et les fondateurs solo ; Anthropic doit encore affiner son sens esthétique.

## 4. Citations et noms
**Citations** :
- « Avec une référence solide, l'IA livre déjà des designs quasi production ready. », Benjamin Polge
- « A ce stade, le design reste assez générique, proche des templates proposés sur Shopify. », Benjamin Polge
- « Le goût, la patte d'un directeur artistique restent l'apanage de l'humain. », Benjamin Polge

**Noms cités** :
- *Anthropic, Claude.ai* : éditeur et plateforme qui intègrent Claude Design.
- *Claude Code, Cowork* : autres produits d'Anthropic qui partagent le même quota de jetons.
- *Canva, Gamma, Adobe* : outils vers lesquels on peut exporter les créations.
- *Shopify* : référence des templates génériques auxquels ressemble le site généré.
- *Kryos* : marque fictive créée pour le test.
- *Journal du Net* : site dont la home sert de cas de modernisation.

## 5. Mots-clés
prototypage ia, design produit, design system, vibe coding, qualité

## Lecture CPO
- **Implications** :
  - Avant de déployer Claude Design (ou équivalent) auprès des PM, rendre le design system lisible par la machine (code, fichiers de tokens) : c'est lui qui fait la différence entre maquette générique et maquette exploitable.
  - Utiliser l'outil pour explorer plusieurs directions en discovery (trois variantes en quelques minutes), pas pour livrer : la direction artistique reste chez les designers.
  - Faute de versionnage et de vraie coédition, cadrer l'usage comme individuel et prévoir où les maquettes sont archivées et partagées.
  - Intégrer la consommation de jetons du design dans le suivi des coûts IA de l'équipe.
- **Fiabilité** : test d'un journaliste, sur deux cas, sans lien commercial affiché ; chiffres de durée observés par l'auteur, jugement de qualité subjectif.
- **Maturité** : Tendance émergente : outil en production et en évolution rapide, mais usages en équipe encore limités par l'absence de versionnage.
- **Réutilisation** : démonstration dans une présentation client sur le prototypage IA (avec la fiche Willison sur l'uniformité) ; post LinkedIn « sans design system, l'IA fait du Shopify » ; atelier PM et designers sur la préparation du design system.
