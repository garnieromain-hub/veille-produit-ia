# Comment l'INRAE a engagé sa migration de VMware vers Proxmox

**Référence** : Clément Bohic, Silicon.fr, 17 décembre 2026, article (retour d'expérience présenté aux JRES), https://www.silicon.fr/business-1367/inrae-vmware-proxmox-231232

**Axe** : Portefeuille numérique (Investissement tech)

## 1. L'idée clé
Face à des licences VMware multipliées par 3,3 (environ 300 k€ par an), l'INRAE migre environ 3 000 VM vers Proxmox, solution libre, sans arrêt de production et avant la fin du support de vSphere 8 en octobre 2027. La difficulté principale n'est pas technique : c'est de retrouver les propriétaires des VM, ce qui transforme la migration en inventaire et en nettoyage du parc.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [Boiron](2026-11-30-itsocial-boiron-sortie-vmware.md) (sortie vers Nutanix chez un intégrateur) et [CNAF](2026-12-09-itforbusiness-cnaf-linux-oracle-vmware.md) (feuille de route de réduction des dépendances, VMware en troisième étape).
- **Une alternative open source, pas un autre éditeur** : là où Boiron change de fournisseur propriétaire, l'INRAE choisit Proxmox après un banc d'essai de huit solutions (finale contre XCP-ng).
- **Un mode opératoire détaillé et reproductible** : lots de 30 VM, 120 par semaine, scripts de prérequis, arrêt la veille, migration à 9 h, conversion via NetApp Shift Toolkit ; rare niveau de détail opérationnel.
- **La migration comme outil de rationalisation** : 900 propriétaires recensés, 30 % de réponses en trois mois, relances jusqu'aux directeurs de BU, 438 VM à décommissionner ; le sujet est la connaissance du parc.
- **Ce qui est gardé** : stockage NetApp et sauvegarde Veeam sont conservés, ce qui limite le changement à l'hyperviseur.

## 3. Résumé
Le DSI de l'INRAE, Jean-Michel Vansteene, avait annoncé une « solution libre » devant la commission d'enquête parlementaire sur les dépendances numériques ; Sandra Gaye et Maxime Marty, qui pilotent l'offre de virtualisation, en ont détaillé la mise en œuvre aux JRES. Le parc compte trois datacenters (Toulouse, CEA à Bruyères-le-Châtel, CINES à Montpellier) et une cinquantaine de sites en région. Le coût des licences VMware a été multiplié par 3,3, autour de 300 k€ par an. Huit solutions ont été évaluées, Proxmox retenu face à XCP-ng pour son SSO, sa délégation de droits, sa gestion des VLAN, sa compatibilité Veeam et sa traçabilité. Pour ne pas arrêter la production, trois nœuds ont été achetés pour un premier cluster à Toulouse, puis la capacité a été reconstituée au fil de l'eau. Depuis septembre, plus de 50 % des VM datacenter ont migré (hors 438 à décommissionner), avec un objectif de 80 % en janvier. Le principal frein est le faible taux de réponse des propriétaires, qui a aussi permis d'éliminer des VM orphelines ; les autres écueils sont les snapshots qui figent des VM actives, les vieux OS, le renommage des interfaces réseau et le mélange Intel/AMD. Pour les sites régionaux, quatre options sont proposées, suivies dans Grist. Restent à l'étude : outil de gestion multi-datacenter (PegaProx « n'est pas encore l'équivalent d'un vCenter »), NFSv4, homologation SSI et peut-être remplacement de Veeam.

## 4. Citations et noms
**Citations** :
- « solution libre » (Jean-Michel Vansteene, DSI de l'INRAE, sur la cible annoncée)
- « n'est pas encore l'équivalent d'un vCenter » (équipe INRAE, à propos de PegaProx)

**Noms cités** :
- *Jean-Michel Vansteene* : DSI de l'INRAE, qui a annoncé la migration devant la commission d'enquête parlementaire.
- *Sandra Gaye*, *Maxime Marty* : pilotes de l'offre de virtualisation, auteurs de la présentation aux JRES.
- *Proxmox*, *XCP-ng* : finalistes du banc d'essai.
- *NetApp*, *Veeam* : stockage et sauvegarde conservés ; NetApp Shift Toolkit pour la conversion des disques.
- *CEA*, *CINES* : hébergeurs de deux des trois datacenters.
- *Grist* : outil de suivi des migrations des sites régionaux.
- *PegaProx*, *Proxmox Datacenter Manager* : pistes pour remplacer vCenter.

## 5. Mots-clés
dépendance fournisseur, souveraineté, rationalisation applicative, retour d'expérience, coût total de possession

## Lecture CPO
- **Implications** :
  - Une migration d'infrastructure révèle les trous de l'inventaire : prévoir dès le départ le travail d'identification des propriétaires, qui pèse plus que la technique.
  - Les migrations forcées par une hausse de licence sont l'occasion de décommissionner : chiffrer ce gain dans le business case.
  - Changer une seule brique (l'hyperviseur) en gardant stockage et sauvegarde réduit le risque et sert de modèle de séquencement.
- **Fiabilité** : retour d'expérience de praticiens à une conférence technique, relayé en détail ; chiffres précis mais sans coût total de la migration ni coût cible.
- **Maturité** : Pratique établie : les sorties de VMware sont nombreuses, et Proxmox devient une option crédible à l'échelle de milliers de VM.
- **Réutilisation** : présentation client DSI sur la sortie de VMware (mode opératoire, écueils, inventaire) en comparant Boiron, CNAF et INRAE ; post LinkedIn « migrer 3 000 VM, le plus dur est de trouver à qui elles appartiennent ».
