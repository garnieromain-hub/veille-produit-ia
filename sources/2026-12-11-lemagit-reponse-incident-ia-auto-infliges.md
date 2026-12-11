# La réponse à incident face à l'IA : noyés entre adversaires augmentés et incidents auto-infligés

**Référence** : Valéry Rieß-Marchive, LeMagIT, 10 décembre 2026, article d'analyse (synthèse de déclarations d'éditeurs et de témoignages de praticiens de la réponse à incident), https://www.lemagit.fr/actualites/366655669/La-reponse-a-incident-face-a-lIA-noyes-entre-adversaires-augmentes-et-incidents-auto-infliges

**Axe** : Transformation des entreprises (IA appliquée au produit)

## 1. L'idée clé
Les équipes de réponse à incident sont débordées, mais pas seulement par des attaquants que l'IA rendrait plus forts : une part significative du volume vient de l'IA que les entreprises déploient elles-mêmes (code généré vulnérable, agents trop privilégiés, rapports hallucinés). Le vrai risque est la capacité à trier, pas l'effondrement des défenses.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [LeMagIT sur les évaluations de modèles de frontière](2026-12-09-lemagit-securite-ia-frontiere-evaluation.md) (capacités offensives réelles des modèles), la fiche [O'Callaghan sur MCP](2026-12-10-cio-ocallaghan-mcp-garde-fous.md) (un agent hérite des droits de celui qui l'a branché) et au discours des éditeurs de sécurité, qui décrivent une IA offensive ayant « effondré la pyramide » des attaquants.
- **Les incidents « auto-infligés »** : selon Robert Hansen, sur 47 incidents « crypto », 24 sont classés comme auto-infligés, et environ 80 % des alertes internes d'une organisation viennent d'agents qui demandent l'accès au trousseau macOS. C'est un contrepoint chiffré, bien que de seconde main, au récit dominant de l'attaquant augmenté.
- **Un paradoxe documenté** : l'activité de réponse à incident bat des records, sans hausse comparable de la sinistralité ni flot de failles 0-day exploitées. L'auteur avance cinq explications qui ne s'excluent pas (bruit, incidents internes sans perte assurée, PME non déclarantes, défenses qui tiennent après l'accès initial, délai trop court).
- **La capacité de crise devient une clause de contrat** : certains cabinets trient les clients et refusent les prises de contrôle totales dues à la désorganisation, ce qui fait de la disponibilité d'un prestataire un sujet d'achat.
- **L'IA pour orchestrer, pas pour décider** : parmi huit pistes pour les RSSI, encadrer les agents de réponse à incident (moindre privilège, journalisation, validation humaine des actions destructrices) et réserver les seniors aux décisions critiques.

## 3. Résumé
1. Fin novembre 2026, Jeetu Patel (Cisco) et George Kurtz (CrowdStrike) affirment que l'IA a « effondré la pyramide » des attaquants et réduit de quelques jours à quelques minutes le délai entre la divulgation d'une faille et son exploitation. Patel présente Shirudo, projet open source développé avec OpenAI, comme contrôle compensatoire temporaire. Kurtz dit l'industrie « à capacité ».
2. Le signal de référence : le catalogue KEV de la CISA dépasse 1 800 entrées, avec environ 45 % d'ajouts en plus en 2026 selon des décomptes tiers. L'auteur note que cela ne mesure ni les incidents subis ni les heures humaines consommées.
3. Le 1er décembre, Jeremiah Grossman interroge les cabinets de réponse à incident. Dave Kennedy confirme la saturation : surtout du rançongiciel, avec des causes connues mais en bien plus grand nombre, souvent pilotées par l'IA. Matt Johansen cite les infiltrations par le recrutement et les campagnes « click fix ». Jonathan Claudius nuance : ses équipes sont très occupées mais pas à leurs limites. Certains cabinets deviennent sélectifs.
4. L'hypothèse du bruit interne : dès octobre, Omri Segev Moyal (Profero) soutenait que le pic vient surtout de l'IA déployée en interne. Ce qui se dégrade, ce sont les livrables plus que les attaques.
5. Robert Hansen ne voit pas de signal net du côté de la sinistralité. Il rapporte des dérives : rapports juniors hallucinés, code d'investigation « vibe-codé » qui casse des outils, agents qui effacent des logs, 24 incidents sur 47 auto-infligés.
6. L'auteur expose le paradoxe et ses explications possibles, puis propose huit pistes aux RSSI : mesurer le bruit avant d'acheter de la détection, encadrer les agents, réserver les seniors aux décisions critiques, contractualiser la capacité de crise, revenir à l'identité et aux fondamentaux, anticiper le volet juridique, mesurer le MTTD, le MTTR et les faux positifs plutôt que le volume.
7. Conclusion : la question à poser en comité est de savoir si la capacité de réponse tient à l'échelle de ce que l'organisation génère elle-même.

## 4. Citations et noms
**Citations** :
- L'IA a « effondré la pyramide » des attaquants, selon Jeetu Patel et George Kurtz (formule rapportée par l'article).
- L'industrie de la réponse à incident est « à capacité », George Kurtz (CrowdStrike).

**Noms cités** :
- *Jeetu Patel (Cisco), George Kurtz (CrowdStrike)* : dirigeants d'éditeurs qui portent le récit de l'attaquant augmenté par l'IA.
- *Shirudo* : projet open source de Cisco et OpenAI présenté comme contrôle compensatoire.
- *Catalogue KEV de la CISA* : liste des vulnérabilités exploitées, utilisée comme signal de référence.
- *Jeremiah Grossman (Root Evidence)* : a interrogé les cabinets de réponse à incident sur leur capacité.
- *Dave Kennedy (TrustedSec, Binary Defense)* : confirme la saturation.
- *Matt Johansen (Vulnerable U)* : cite les infiltrations par le recrutement et le « click fix ».
- *Jonathan Claudius (Asymmetric)* : voix nuancée, ses équipes sont occupées mais pas saturées.
- *Omri Segev Moyal (Profero)* : défend l'hypothèse du bruit généré par l'IA interne.
- *Robert Hansen* : analyse de la sinistralité et exemples d'incidents auto-infligés.
- *MTTD, MTTR* : indicateurs de détection et de résolution recommandés à la place du volume.

## 5. Mots-clés
cybersécurité, agents IA, contrepoint, vibe coding, gouvernance IA, mesure de l'impact

## Lecture CPO
- **Implications** :
  - Le code généré et les agents en production ont un coût de sécurité qui se voit dans la charge de réponse à incident : il faut l'inclure dans le bilan de l'IA, avec la vélocité gagnée.
  - Pour un produit agentique, moindre privilège, journalisation et validation humaine des actions destructrices font partie de la définition de « terminé », pas d'un audit ultérieur.
  - Côté achats et portefeuille, la capacité de crise d'un prestataire se contractualise ; un dirigeant doit pouvoir répondre à « notre capacité de réponse tient-elle face à ce que nous générons nous-mêmes ? ».
- **Fiabilité** : journaliste spécialisé, rédacteur en chef de LeMagIT, qui confronte des éditeurs intéressés (Cisco, CrowdStrike) et des praticiens. Les chiffres clés sur les incidents auto-infligés sont anecdotiques et de seconde main (Robert Hansen), sans méthodologie publique ; l'auteur le signale lui-même.
- **Maturité** : Signal faible. L'hypothèse des incidents auto-infligés par l'IA interne est étayée par des témoignages, pas encore par des données de sinistralité.
- **Réutilisation** : post LinkedIn « votre premier attaquant IA, c'est peut-être votre propre agent » ; table ronde sur le coût caché du vibe coding ; présentation client avec les huit pistes pour les RSSI.
