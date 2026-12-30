# Le cloud privé revient-il vraiment de loin ?

**Référence** : Thierry Derouet, InformatiqueNews, 29 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 26 sur 63, rubrique Cloud & Modernisation SI ; recherche assistée par IA avec vérification humaine, selon le média), https://www.informatiquenews.fr/cloud-prive-retour-rapatriement-cloud-public-307902

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
Le retour du cloud privé est réel mais limité : il ne signe pas un exode du cloud public, dont les dépenses battent des records. Les deux mouvements traduisent la fin des migrations systématiques. En 2027, la modernisation du SI se mesurera à la qualité du service rendu, application par application, pas au nombre d'applications migrées.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Broadcom a réveillé la virtualisation](2026-12-23-informatiquenews-broadcom-reveil-virtualisation.md) (même auteur, même série : le marché de l'hyperviseur), la fiche [Boiron sort de VMware](2026-11-30-itsocial-boiron-sortie-vmware.md) et le discours dominant sur le « rapatriement massif » du cloud public.
- **Le rapatriement remis à sa taille** : le chiffre de Broadcom (50 % de son panel a rapatrié des charges) ne mesure pas les volumes ; SlashData (plus de 3 000 développeurs) observe des flux dans tous les sens (31 % du sur site vers le public, 28 % du public vers le privé, 24 % vers le sur site). Contre-feu utile au récit du grand retour.
- **Le public continue de croître** : selon Synergy Research Group, 168 milliards de dollars de dépenses trimestrielles d'infrastructure cloud (+55 % sur un an, +59 % pour l'IaaS et le PaaS publics). Les deux tendances coexistent.
- **Le cloud privé change de métier** : il doit offrir aux développeurs du libre-service comparable au public (Kubernetes et IA dans VMware Cloud Foundation, Nutanix ouvert aux baies NetApp), et il ne suppose plus de posséder ses serveurs (offre dédiée SecNumCloud de Free Pro).
- **Un changement d'indicateur de modernisation** : passer du nombre d'applications migrées à la qualité du service, en comptant le coût d'exploitation de plusieurs environnements. Critère directement utilisable en pilotage de portefeuille.

## 3. Résumé
L'article part d'un paradoxe : Broadcom affirme que la moitié de son panel a rapatrié des charges, alors que les dépenses cloud atteignent des records. L'auteur vérifie si le phénomène dépasse les clients des spécialistes du cloud privé. En février, Guillaume André (Nutanix France) cite Showroomprivé, qui exploite son e-commerce en interne. Le 18 mars, Flexera rapporte que 73 % des organisations exploitent des environnements hybrides. Le 13 mai, SlashData montre des flux dans les deux sens. Le 9 juin, le chiffre de Broadcom (50 %) est rappelé avec sa limite : il ne dit rien des volumes. Le 29 octobre, Synergy Research Group chiffre la croissance du cloud public (168 Md$ par trimestre, +55 %). Deuxième temps : le cloud privé change de métier. Nutanix s'ouvre aux baies NetApp (avril), Broadcom ajoute Kubernetes et l'IA à VMware Cloud Foundation (septembre) ; il s'agit d'offrir du libre-service aux développeurs, mais la complexité demeure selon François Berjamin-Salaun (SCC Technologies). Septeo investit dans ses propres capacités de calcul sans chiffrer ses économies (novembre), Valérie Bertino (Kyndryl) rappelle la pertinence du mainframe pour certaines opérations, Free Pro obtient la qualification SecNumCloud de son offre dédiée (1er décembre). Conclusion : en 2027, comparer coût complet, disponibilité et contraintes de chaque application, ainsi que le coût d'exploitation de plusieurs environnements, et mesurer la modernisation à la qualité du service rendu.

## 4. Citations et noms
**Citations** :
- « Le cloud privé ne signifie pas nécessairement posséder ses serveurs. » (Thierry Derouet)
- « On a longtemps mesuré la modernisation du SI au nombre d'applications migrées vers le cloud. » (Thierry Derouet)

**Noms cités** :
- *Broadcom, VMware Cloud Foundation* : source du chiffre de 50 % de rapatriement ; ajoute Kubernetes et l'IA à son cloud privé.
- *Flexera* : 73 % des organisations en environnement hybride.
- *SlashData* : enquête auprès de plus de 3 000 développeurs cloud, flux dans les deux sens.
- *Synergy Research Group* : mesure la croissance des dépenses cloud (168 Md$ par trimestre).
- *Nutanix, Guillaume André* : éditeur de cloud privé et son représentant en France, qui cite Showroomprivé ; ouverture aux baies NetApp.
- *Showroomprivé* : exemple d'e-commerce exploité en interne.
- *François Berjamin-Salaun (SCC Technologies)* : rappelle la complexité du cloud privé.
- *Septeo* : investit dans ses propres capacités de calcul.
- *Valérie Bertino (Kyndryl)* : défend la pertinence du mainframe pour certaines opérations.
- *Free Pro* : qualification SecNumCloud de son offre dédiée.

## 5. Mots-clés
cloud hybride, coût total de possession, rationalisation applicative, modernisation du si, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Arbitrer l'hébergement application par application (coût complet, disponibilité, contraintes), pas par doctrine « cloud first » ou « retour sur site ».
  - Intégrer le coût d'exploitation de plusieurs environnements dans les business cases : l'hybride a un coût propre.
  - Remplacer, dans les tableaux de bord de portefeuille, le taux de migration par des indicateurs de qualité de service.
  - Se méfier des chiffres de rapatriement publiés par des éditeurs de cloud privé.
- **Fiabilité** : journaliste spécialisé, synthèse de fin d'année ; chiffres d'études tierces (Flexera, SlashData, Synergy) et d'un éditeur intéressé (Broadcom), avec leurs limites signalées par l'auteur. Pas de cas chiffré d'économies (Septeo ne les chiffre pas).
- **Maturité** : Pratique établie : l'hybride est majoritaire et l'arbitrage par application s'installe ; le « grand retour » reste un récit d'éditeurs.
- **Réutilisation** : présentation client DSI sur la stratégie d'hébergement, avec les chiffres SlashData et Synergy en contre-point du discours de rapatriement ; post LinkedIn « mesurer la modernisation au service rendu, pas aux migrations ».
