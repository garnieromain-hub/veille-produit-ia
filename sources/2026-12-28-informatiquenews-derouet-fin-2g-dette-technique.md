# La fin de la 2G, ou l'incroyable longévité de la dette technique

**Référence** : Thierry Derouet, InformatiqueNews, 27 décembre 2026, article d'analyse (série « Les signaux de 2026 », signal 20 sur 63), https://www.informatiquenews.fr/la-fin-de-la-2g-ou-incroyable-longevite-de-307853

**Axe** : Portefeuille numérique

## 1. L'idée clé
L'extinction de la 2G, puis de la 3G, montre que la dette technique ne pèse pas que sur les opérateurs : gestionnaires d'ascenseurs, de réseaux d'eau et d'énergie paient la mise à niveau d'équipements qui fonctionnent encore. La leçon pour 2027 est d'acheter autrement les équipements connectés, pour ne pas acquérir aujourd'hui la dette de demain.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Stephens, les systèmes hérités s'usent-ils ?](2026-11-26-cio-stephens-legacy-usure.md) (un système ancien bien entretenu peut durer), la fiche [Anderson, dette technique à la FAA](2026-11-24-cio-anderson-faa-dette-technique-ia.md) et le discours dominant, qui traite la dette technique comme un problème de code et d'applications internes.
- **Une dette imposée de l'extérieur** : ici, rien n'a vieilli chez l'utilisateur ; c'est une infrastructure hors de son métier (le réseau mobile) qui rend obsolète un équipement conçu pour durer vingt ans. Stephens parlait de négligence d'entretien, ici l'entretien ne suffit pas.
- **Un ordre de grandeur chiffré** : 600 à 1 800 euros par téléalarme d'ascenseur (PwC, 2024), soit 139 à 418 millions d'euros théoriques pour 232 000 ascenseurs ; 620 000 cartes SIM M2M encore uniquement 2G fin juin selon l'Arcep, plus 1,39 million limitées à la 2G et la 3G.
- **Le prochain piège déjà identifié** : avec la fin de la 3G (2028 à fin 2029), un équipement capable de transmettre des données en 4G peut perdre la voix s'il n'est pas compatible VoLTE (alerte de l'Arcep du 27 novembre).
- **Des clauses d'achat concrètes** : modules de connectivité remplaçables, engagements de support, chiffrage des migrations futures dès l'achat.

## 3. Résumé
L'article part de l'échéance du 15 décembre 2026, dernière date annoncée pour l'extinction de la 2G en métropole, avant la préparation de la fin de la 3G en 2027. Il rappelle les alertes de l'année : en février, Eudes San Esteban (Wireless Logic) signalait l'impact sur l'énergie (pas les compteurs Linky, mais certains concentrateurs qui remontent leurs données) ; le lendemain, le sénateur Sébastien Fagnen déposait un rapport soulignant le décalage entre les cycles d'investissement des opérateurs et ceux des industriels. Vient la question de qui paie : le rapport reprend l'estimation PwC (600 à 1 800 euros par téléalarme d'ascenseur), soit 139 à 418 millions d'euros théoriques pour 232 000 ascenseurs, montant que l'auteur distingue de la dépense réelle ; un décret du 4 mars a renforcé les obligations de contrôle de ces dispositifs. Côté achats publics, un marché d'environ 71 000 euros attribué à Beacit par le syndicat des eaux du bassin d'Orthez illustre une modernisation imposée par une infrastructure extérieure. L'Arcep compte 620 000 cartes SIM M2M encore uniquement 2G fin juin (990 000 fin 2025) et 1,39 million limitées à la 2G et la 3G ; Orange a fermé la 2G dans 43 départements en octobre. Dernière partie : ne pas acheter la prochaine dette. L'Arcep alerte sur la VoLTE avant la fin de la 3G ; Nicolas Méchin (Hub One) défend la 5G privée pour garder la main sur son réseau ; l'auteur nuance avec l'affaire Danfoss (télémaintenance) et l'obsolescence des objets connectés. Conclusion : en 2027, DSI et acheteurs devraient exiger modules remplaçables, engagements de support et chiffrage des migrations.

## 4. Citations et noms
**Citations** :
- « Il serait dommage de mettre au rebut une machine conçue pour durer vingt ans parce que son modem n'a été pensé que pour dix. », Thierry Derouet

**Noms cités** :
- *Thierry Derouet* : auteur, signe la série « Les signaux de 2026 ».
- *Eudes San Esteban (Wireless Logic)* : a alerté en février sur les effets de la fin de la 2G et de la 3G dans l'énergie.
- *Sébastien Fagnen* : sénateur, auteur d'un rapport sur l'extinction des réseaux 2G et 3G.
- *PwC* : estimation 2024 du coût d'adaptation d'une téléalarme d'ascenseur.
- *Arcep* : régulateur, fournit le décompte des cartes SIM M2M et l'alerte sur la VoLTE.
- *Beacit et syndicat intercommunal des eaux du bassin d'Orthez* : exemple de marché public de modernisation imposée.
- *Orange* : fermeture de la 2G dans 43 départements en octobre.
- *Nicolas Méchin (Hub One)* : défend la 5G privée pour les industriels.
- *Danfoss* : affaire de télémaintenance citée comme limite de la connectivité.
- *VoLTE* : voix sur 4G, condition pour qu'un équipement garde la voix après la fin de la 3G.

## 5. Mots-clés
dette technique, obsolescence, achats, cycle de vie, rationalisation applicative

## Lecture CPO
- **Implications** :
  - Dans un portefeuille qui comprend des objets ou équipements connectés, inventorier les dépendances à des infrastructures tierces (réseaux, protocoles, plateformes) avec leur date de fin annoncée.
  - Intégrer au business case d'un équipement le coût des migrations prévisibles pendant sa durée de vie, pas seulement le prix d'achat.
  - Inscrire dans les contrats des modules remplaçables et des engagements de support alignés sur la durée de vie de la machine.
  - Transposable au logiciel et à l'IA : toute brique dont le cycle de vie est fixé par un fournisseur (modèle, API, protocole) crée la même dette imposée.
- **Fiabilité** : journaliste, analyse de synthèse fondée sur des sources publiques (Arcep, rapport sénatorial, PwC, marchés publics) ; l'auteur précise lui-même que l'estimation de 139 à 418 millions d'euros est théorique. Pas d'intérêt commercial apparent.
- **Maturité** : Tendance émergente : le problème est connu et chiffré, mais les clauses d'achat qui l'anticipent (modules remplaçables, chiffrage des migrations) ne sont pas encore la norme.
- **Réutilisation** : présentation client DSI ou achats sur la « dette imposée de l'extérieur » et le coût du cycle de vie ; post LinkedIn à partir de la citation sur le modem pensé pour dix ans ; exemple pour un article OCTO sur la dépendance aux cycles de vie des fournisseurs, y compris les modèles d'IA.
