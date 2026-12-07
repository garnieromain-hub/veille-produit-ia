# LLM UI Smells & How to Avoid Them

**Référence** : Simon Willison, simonwillison.net, 7 décembre 2026, billet de lien relayant un Gist de Taylor Finley (« LLM UI Smells & How to Avoid Them », https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb), https://simonwillison.net/2026/Dec/7/llm-ui-smells/

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
Les interfaces générées par les LLM ont leurs tics reconnaissables, comme leurs textes : sur-titres en police à chasse fixe, badges qui clignotent sans raison, dégradés violets, cartes imbriquées, textes marketing sur des écrans fonctionnels. La règle de Finley : un choix de design qui ne sert qu'à montrer le savoir-faire de son auteur doit être supprimé, chaque pixel doit être motivé.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Romain Dao, « Faire, c'est décider »](2026-12-02-octo-school-of-product-dao-faire-cest-decider.md) (le designer qui construit seul avec l'IA doit garder le choix et vérifier) et le discours dominant sur le prototypage IA, centré sur la vitesse de production plutôt que sur la qualité du rendu.
- **Un catalogue nommé de défauts d'interface** : huit « smells » avec leur correctif (supprimer les sur-titres, réserver les badges aux états exceptionnels, couleurs neutres et un seul accent, espacement plutôt que cartes, pas d'emoji dans les contrôles, libellés littéraux). Là où Dao parle de jugement, Finley donne une liste vérifiable.
- **Les causes expliquées** : les modèles tendent vers la moyenne des gabarits web génériques, les évaluateurs humains récompensent l'effet visuel, et le modèle laisse fuiter son contexte de prompt dans l'interface (« fichiers traités localement » sur un outil qui n'envoie rien).
- **Le piège du « bon goût IA »** : corriger le violet par une esthétique indie tout aussi prévisible (fond crème, serif éditorial, accent terre cuite). Le défaut n'est pas un style mais l'absence de lien avec le domaine du produit.
- **Un usage outillé** : le Gist est conçu pour être collé dans un agent qui fait une passe d'audit ; Willison l'a testé sur un de ses projets et l'agent a repéré un défaut qu'il n'avait pas vu.

## 3. Résumé
Willison part d'un constat connu : les textes générés par LLM ont des tics (« worth naming », « No X, no Y »), qu'il traque avec son propre surligneur de clichés. Il signale que les interfaces ont les mêmes, et relaie le Gist de Taylor Finley, repéré sur Hacker News, en citant quatre exemples : les sur-titres en majuscules à chasse fixe que Claude place en haut des sections, la fuite de contexte dans les textes, les cartes à bordure supérieure courbe et colorée, et les textes qui se lisent « comme la page d'accueil d'une start-up pas sûre d'elle ». Le Gist lui-même part d'une idée de critique de cinéma : un mouvement de caméra doit servir l'histoire ; un élément d'interface doit orienter, montrer un état ou réduire une friction. Il explique les causes (moyenne statistique, préférences des évaluateurs, fuite du prompt), puis détaille huit défauts et leurs correctifs, le dernier étant la surcorrection vers un « bon goût IA » standardisé. Il se termine par une grille d'audit des écrans. Willison conclut sur l'usage : coller le Gist dans un agent pour une passe de revue, ce qui a fonctionné sur son projet.

## 4. Citations et noms
**Citations** :
- « Chaque écran se lit comme la page d'accueil d'une start-up pas sûre d'elle » (« Every screen reads like an insecure startup landing page »), Taylor Finley
- Si un choix de design n'existe que pour montrer le savoir-faire de son créateur, il faut le supprimer, Taylor Finley (paraphrase de la conclusion du Gist)

**Noms cités** :
- *Simon Willison* : développeur et blogueur, relaie le Gist et l'a testé en audit.
- *Taylor Finley (birep)* : auteur du Gist et du catalogue des huit défauts.
- *LLM cliché highlighter* : outil de Willison qui repère les tics d'écriture des LLM.
- *Claude* : cité comme auteur typique des sur-titres à chasse fixe.
- *Hacker News* : canal par lequel le Gist a circulé.

## 5. Mots-clés
prototypage ia, design produit, qualité, vérification, conception de produits IA

## Lecture CPO
- **Implications** :
  - Ajouter une passe d'audit « UI smells » dans la revue des prototypes générés par IA avant qu'ils soient montrés en test utilisateur ou à un client : un prototype générique fausse les retours.
  - Donner aux PM et designers une liste de vérification explicite, utilisable aussi comme consigne pour l'agent qui génère l'interface.
  - Ancrer le style dans le domaine du produit et le design system de l'entreprise, plutôt que de laisser le modèle choisir par défaut.
- **Fiabilité** : praticiens indépendants, sans intérêt commercial ; catalogue fondé sur l'observation, sans données ; un seul test anecdotique de Willison.
- **Maturité** : Signal faible : la notion de défauts typiques des interfaces générées commence à être formalisée, sans pratique installée.
- **Réutilisation** : post LinkedIn « votre prototype IA a des tics » avec deux ou trois exemples visuels ; atelier ou présentation client sur la qualité des prototypes IA, avec la fiche Dao ; consigne à intégrer dans les outils de prototypage des équipes.
