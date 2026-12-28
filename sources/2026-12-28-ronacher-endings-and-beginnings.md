# Endings and Beginnings

**Référence** : Armin Ronacher, blog personnel (lucumr.pocoo.org), 27 décembre 2026, billet de bilan d'année, https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/

**Axe** : IA appliquée au produit (Product management)

## 1. L'idée clé
Ronacher reconnaît s'être « beaucoup trompé » en janvier en pensant que les modèles avaient plafonné : l'humain n'est plus le goulot, il sort de la boucle, et ce qui freine désormais, ce sont des systèmes lents (vérification, outillage). Le débat sur l'efficacité de la technologie est clos ; la communauté open source doit façonner ce changement plutôt que s'en retirer.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Cherny, software singularity](2026-12-24-cherny-software-singularity.md) (le goulot passe à la spécification), la fiche [Mollick, machines construites en dormant](2026-12-23-mollick-machines-construites-en-dormant.md) (une personne obtient en une nuit des réalisations complètes) et la fiche [Silicon, les contributions IA divisent l'open source](2026-12-18-silicon-open-source-contributions-ia.md) (la relecture humaine, ressource rare).
- **Le goulot n'est plus humain mais système** : Cherny le place dans la formulation du besoin, Ronacher dans des boucles de vérification qui prennent des minutes au lieu de millisecondes ; d'où des langages et environnements conçus pour itérer vite (exemple de Blood, environ 1,5 million de lignes écrites en deux mois).
- **On ne lit plus le code, et c'est un facteur d'exclusion** : langages, sorties de compilateur et documentation sont optimisés pour les agents ; ceux qui n'utilisent pas d'agents ne peuvent plus contribuer à certains projets. La fiche Silicon voyait les projets protéger la relecture humaine ; ici, un mainteneur reconnu dit qu'il relit de moins en moins.
- **L'abondance dévalue la démonstration** : après trois mois de projets en série (firmware, système d'exploitation, remplaçants de Photoshop et Premiere), seuls deux projets ont « fait bouger les choses » pour lui ; quand tout le monde peut produire du logiciel impressionnant, il impressionne peu. Contrepoint direct à l'enthousiasme de Mollick.
- **Le revirement d'un sceptique** : un auteur open source influent qui disait l'inverse en janvier, avec une dimension politique (accès à environ 200 dollars par mois réservé aux Occidentaux aisés, modèles ouverts, protection des communs, pouvoir concentré dans des entreprises domiciliées dans deux pays).

## 3. Résumé
Ronacher ouvre sur un aveu : en janvier, il pensait que les modèles avaient atteint leur plafond et que l'essentiel de leur impact sur l'ingénierie logicielle était acquis ; il s'est trompé et pense que l'industrie franchit un « horizon des événements ». Premier point, les nouveaux goulots : il disait en janvier que l'humain était le facteur limitant, mais les gens quittent la boucle ; restent des systèmes inefficaces (vérification en minutes, postes déplacés vers le cloud sans résoudre le problème), et l'on construit des langages et environnements pour itérer plus vite, comme Blood. Deuxième point, il lit de moins en moins le code, et outils comme documentation sont pensés pour les agents, ce qui exclut ceux qui ne s'en servent pas. Troisième point, beaucoup de pairs refusent ces outils pour des raisons de principe ; le débat porte désormais sur la morale, l'éthique, la communauté et la santé mentale, préoccupations qu'il juge réelles. Il prend Rust en exemple : ses problèmes de performance pourraient sans doute être réglés vite avec des agents, mais son processus RFC et sa culture de revue rendent ce virage improbable. Quatrième point, pas de retour en arrière : il liste trois mois de projets faits avec des agents (implémentations Python et JavaScript, langages, firmware de routeur, jeux 3D avec ses enfants, AirPlay, Linux sur un vieil iPhone, système d'exploitation, remplaçants de Photoshop et Premiere), mais seuls Pi et Roam ont compté. Cinquième point, citant Margin Call (« la musique s'est arrêtée »), il appelle l'open source à façonner le changement : risque de code généré de mauvaise qualité, mais promesse de projets plus ambitieux, de pilotes ouverts, de logiciels plus sûrs, accessibles et traduits ; il demande de travailler sur les modèles ouverts, la baisse du prix des jetons et des lois protégeant les communs. Sixième point, il refuse que des entreprises privées domiciliées dans deux pays décident seules de qui peut accéder à ces modèles, et demande à ses amis sceptiques de s'y confronter sérieusement pendant les fêtes. Il conclut sur ses enfants, qui grandissent avec l'IA comme une évidence, et sur la nécessité que les contributeurs expérimentés participent à ce qui vient.

## 4. Citations et noms
**Citations** :
- « En regardant cette année, je me suis beaucoup trompé. » (« Looking back at this year, I was very wrong. »), Armin Ronacher
- « Ce qui nous freine maintenant, ce sont nos systèmes inefficaces. » (« What holds us back now are our inefficient systems. »), Armin Ronacher
- « Le débat sur le fait de savoir si cette technologie fonctionne est tranché, les preuves sont écrasantes. » (« The argument about whether this technology works is settled as the evidence is overwhelming. »), Armin Ronacher

**Noms cités** :
- *Armin Ronacher* : auteur, développeur open source de longue date, qui travaille par ailleurs pour Earendil.
- *Earendil* : structure pour laquelle il travaille en parallèle de ses projets.
- *Pi et Roam* : les deux projets qui ont, selon lui, compté cette année.
- *Blood* : langage d'environ 1,5 million de lignes écrit en deux mois, exemple d'outillage conçu pour l'itération rapide.
- *Rust* : exemple de projet dont la culture de revue et le processus RFC freinent l'adoption des agents.
- *Tiny Glade* : jeu dont les clones générés se multiplient, illustration de la dévaluation de l'effort.
- *Margin Call* : film cité pour l'image de « la musique qui s'arrête ».

## 5. Mots-clés
agents de code, goulot d'étranglement, vérification, open source, modèles ouverts, compétences

## Lecture CPO
- **Implications** :
  - Si l'humain sort de la boucle, l'investissement prioritaire devient la vitesse de vérification (tests, environnements, CI) : un sujet de plateforme et de budget, pas seulement d'outillage individuel.
  - L'abondance de prototypes impressionnants rend la démonstration peu probante : la discovery doit juger la valeur et l'usage, pas la prouesse technique.
  - Une partie des équipes refusera les agents pour des raisons éthiques : la conduite du changement doit traiter ces objections comme réelles, pas comme de la résistance.
- **Fiabilité** : praticien très reconnu, billet personnel sans intérêt commercial affiché (il travaille toutefois dans l'écosystème des agents) ; aucun chiffre hors son propre décompte de projets, témoignage subjectif assumé.
- **Maturité** : Signal faible : un revirement individuel marquant, cohérent avec Cherny et Mollick, mais la sortie de l'humain de la boucle reste une observation de pointe, loin des pratiques des grandes organisations.
- **Réutilisation** : post LinkedIn « Le sceptique de janvier : "je me suis beaucoup trompé" » ; table ronde sur le nouveau goulot (vérification plutôt que code) ; à associer à Cherny et Mollick dans une note sur le bilan 2026 des agents de code.
