# Comment Broadcom a réveillé le marché de la virtualisation

**Référence** : Thierry Derouet, InformatiqueNews, 22 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 5 sur 63 ; recherche assistée par IA avec vérification humaine, selon le média), https://www.informatiquenews.fr/broadcom-vmware-marche-virtualisation-2026-307790

**Axe** : Investissement tech (Portefeuille numérique)

## 1. L'idée clé
En repositionnant VMware comme plateforme de cloud privé pour grands comptes, Broadcom a rendu l'hyperviseur à nouveau stratégique : en 2026, les concurrents ont changé d'architecture, l'open source a accéléré et les petites infrastructures sont redevenues un marché disputé. Le vrai signal n'est pas la fin de VMware, mais la possibilité de dissocier à nouveau calcul, stockage et virtualisation, à condition de ne pas troquer une dépendance contre une autre.

## 2. Ce qui est nouveau
**Par rapport à** : les fiches [Boiron](2026-11-30-itsocial-boiron-sortie-vmware.md) (sortie vers Nutanix), [CNAF](2026-12-09-itforbusiness-cnaf-linux-oracle-vmware.md) (feuille de route de réduction des dépendances) et [INRAE](2026-12-18-silicon-inrae-vmware-proxmox.md) (migration vers Proxmox), qui racontent chacune un client ; celle-ci prend le point de vue du marché.
- **La réponse de l'offre, pas des clients** : Nutanix ouvre sa plateforme aux baies existantes (NetApp, puis Dell PowerStore), Proxmox ajoute la répartition dynamique des charges, Vates lève 30 M€ ; les fiches précédentes décrivaient la demande, celle-ci montre les éditeurs qui se repositionnent.
- **Broadcom revient vers les PME** : vSphere Express (novembre 2026, forfait limité à 128 cœurs), aussitôt suivi par Nutanix Element (annoncé le 3 décembre, de 1 à 200 cœurs, prévu début 2027) ; le petit parc, délaissé après le rachat, redevient un terrain de concurrence.
- **Un fournisseur qui fabrique son propre hyperviseur** : Cisco lance NFVIS-for-UC pour ses applications de téléphonie, signe que même les partenaires historiques réduisent leur exposition à VMware.
- **Le coût de sortie dans le TCO** : la recommandation finale est d'intégrer dès l'achat le coût de la prochaine sortie, ce que les retours d'expérience précédents ne formulaient pas explicitement.

## 3. Résumé
L'article part de Cisco, qui a présenté en février son propre hyperviseur pour ses applications de téléphonie : un indicateur des effets du rachat de VMware par Broadcom fin 2023, et une question, celle de l'intérêt d'une suite de cloud privé complète pour faire tourner quelques machines virtuelles. Il passe ensuite aux concurrents qui « changent eux-mêmes de modèle » : Nutanix s'ouvre en avril aux baies NetApp puis, fin juillet, à Dell PowerStore ; l'autrichien Proxmox ajoute en mai la répartition dynamique des charges ; le grenoblois Vates (Olivier Lambert) affiche ses ambitions en juillet et lève 30 M€ auprès d'IRIS et de Bpifrance le 6 octobre. L'auteur nuance avec l'enquête parlementaire sur les dépendances numériques de l'État : Thomas Jan (CAIH) y cite un CHU confronté à une hausse tarifaire de 800 % à besoins constants ; la centrale a lancé un partenariat d'innovation autour de briques ouvertes, mais les hôpitaux ne quittent pas VMware du jour au lendemain. Troisième temps, le retour vers les petits clients : en octobre, Thomas Di Giacomo (SUSE) met en garde contre la dépendance ; en novembre, Broadcom lance vSphere Express (forfait de 128 cœurs) ; le 3 décembre, Nutanix répond avec Element (1 à 200 cœurs, début 2027). Conclusion : le signal de 2026 est la redissociation possible du calcul, du stockage et de la virtualisation, sans remplacer une dépendance par une autre, et en comptant le coût de la prochaine sortie dans le coût total de possession.

## 4. Citations et noms
**Citations** :
- « Le monopole d'aujourd'hui peut être la dépendance de demain » (Thomas Di Giacomo, SUSE)
- « Reste à ne pas troquer une dépendance contre une autre. » (Thierry Derouet)
- « Le coût d'une prochaine sortie mérite désormais de figurer dans le calcul du coût total de possession. » (Thierry Derouet)

**Noms cités** :
- *Broadcom, VMware* : acquéreur et éditeur racheté fin 2023, dont la politique commerciale déclenche le mouvement ; vSphere Express est sa nouvelle offre pour PME.
- *Cisco (NFVIS-for-UC)* : hyperviseur maison pour la téléphonie, présenté en février.
- *Nutanix (Element)* : concurrent qui s'ouvre au stockage tiers et lance une offre de 1 à 200 cœurs.
- *NetApp, Dell PowerStore* : baies de stockage désormais prises en charge par Nutanix.
- *Proxmox* : hyperviseur libre autrichien, qui ajoute la répartition dynamique des charges.
- *Vates, Olivier Lambert* : éditeur grenoblois (XCP-ng) et son dirigeant ; levée de 30 M€ auprès d'IRIS et de Bpifrance.
- *Thomas Jan, CAIH* : directeur général de la centrale d'achat de l'informatique hospitalière, cite la hausse de 800 % subie par un CHU.
- *Thomas Di Giacomo, SUSE* : directeur technique et produit, met en garde contre la dépendance.
- *Loïc Duval* : auteur d'un précédent article d'InformatiqueNews cité en appui.

## 5. Mots-clés
dépendance fournisseur, réversibilité, coût total de possession, logiciel libre, achats IT, souveraineté

## Lecture CPO
- **Implications** :
  - Un parc VMware se renégocie désormais dans un marché redevenu concurrentiel : faire jouer vSphere Express, Nutanix Element, Proxmox ou XCP-ng avant tout renouvellement.
  - Inscrire le coût de réversibilité (sortie future) dans les business cases d'infrastructure, au même titre que les licences.
  - La redissociation calcul, stockage, virtualisation permet de séquencer une migration brique par brique, comme l'a fait l'INRAE.
- **Fiabilité** : journaliste spécialisé, récapitulatif de fin d'année construit sur des articles du média et des annonces d'éditeurs ; le chiffre de 800 % provient d'une audition parlementaire rapportée indirectement ; pas de données de parts de marché.
- **Maturité** : Pratique établie : la sortie ou la renégociation de VMware est un sujet installé dans les DSI ; la nouveauté est la contre-offensive vers les PME.
- **Réutilisation** : présentation client DSI sur la sortie de VMware, en ouverture marché avant les cas Boiron, CNAF et INRAE ; post LinkedIn « le coût de la prochaine sortie fait partie du TCO ».
