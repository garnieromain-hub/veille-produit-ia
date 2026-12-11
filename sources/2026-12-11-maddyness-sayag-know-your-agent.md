# Know Your Agent : qui autorise un agent IA à engager une entreprise ?

**Référence** : Alban Sayag (PDG de Youtrust), Maddyness, 10 décembre 2026, tribune, https://www.maddyness.com/2026/12/10/know-your-agent-qui-autorise-un-agent-ia-a-engager-une-entreprise/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
Il faut un « Know Your Agent » (KYA), équivalent du KYC bancaire pour les agents IA : savoir quel agent agit, pour qui et dans quelles limites. Le grand public a ses protocoles de paiement agentique, mais en B2B, engager une entreprise suppose de remonter une chaîne de pouvoirs (registre, représentant légal, délégations, agent) que personne ne sait vérifier aujourd'hui ; les attestations d'eIDAS 2.0 pourraient en être la base.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Jagodzinski, commerce agentique et relation client](2026-12-02-lmi-jagodzinski-commerce-agentique-relation-client.md) (le commerce agentique vu côté catalogue et données produit), la fiche [Palo Alto, agents et accès cloud](2026-11-30-lmi-palo-alto-agents-ia-acces-cloud.md) (identités et droits des agents à l'intérieur du SI) et le discours dominant qui traite le commerce agentique comme un sujet grand public de paiement.
- **Le pouvoir de représentation, angle mort du B2B** : la question n'est plus seulement « l'agent est-il authentifié ? » mais « a-t-il le droit d'engager cette société ? ». Aucun protocole de paiement ne lit aujourd'hui la chaîne registre, représentant légal, délégations.
- **La fraude au faux acheteur comme risque existant amplifié** : l'usurpation d'une entreprise réelle (adresse mail crédible, Kbis trouvé en ligne) existe déjà avec des humains et changera d'échelle avec des agents.
- **eIDAS 2.0 comme brique possible, mais pas conçue pour ça** : la proposition de la Commission (fin 2025, en négociation) d'étendre le portefeuille d'identité numérique aux entreprises fournirait des attestations d'attributs dont pourrait dériver le mandat d'un agent, vérifiable par le fournisseur et révocable.

## 3. Résumé
L'auteur part du KYC, qui oblige les banques à savoir qui est leur client, et propose de transposer le principe aux agents : identifier l'agent, savoir pour qui il agit, dans quelles limites. Côté grand public, Visa, Mastercard et Google ont lancé des protocoles qui permettent à un agent de dépenser au nom d'un particulier dans le cadre d'un mandat (plafond, durée, type d'achat) ; le risque reste limité, comme pour un billet de train payé avec la carte de l'utilisateur. Le B2B est d'une autre nature : un agent d'achat qui commande plusieurs milliers d'euros de mobilier payables à 60 jours, ou qui signe un contrat-cadre avec un fournisseur inconnu, engage la société. Il faut alors vérifier toute la chaîne de pouvoirs, du registre du commerce à l'agent en passant par le représentant légal et les délégations, ce qu'aucun protocole actuel ne fait. Le risque est déjà là : la fraude au faux acheteur prospère avec des humains et s'amplifiera avec des agents. L'auteur se tourne vers le cadre européen : eIDAS 2.0 prévoit un portefeuille d'identité numérique et des attestations électroniques d'attributs, chaque État membre devant proposer son portefeuille d'ici fin 2026, et la Commission a proposé fin 2025 de l'étendre aux entreprises. Mais ce portefeuille n'a pas été pensé pour des agents. Il conclut que le mandat d'un agent pourrait dériver de ces attestations, contrôlé automatiquement côté fournisseur et révocable par l'entreprise, et que la réponse viendra de la rencontre entre développeurs d'agents, spécialistes de l'identité numérique et acteurs qui portent le risque de commandes non autorisées. C'est sur le KYA B2B qu'il voit les opportunités les plus intéressantes.

## 4. Citations et noms
**Citations** :
- « Le principe est identique, appliqué à un nouveau type d'acteur. », Alban Sayag, à propos du passage du KYC au KYA

**Noms cités** :
- *Alban Sayag* : PDG de Youtrust, auteur de la tribune.
- *Youtrust* : entreprise de l'auteur, positionnée sur la confiance entre entreprises (intérêt commercial direct au sujet).
- *KYC (Know Your Customer)* : obligation bancaire d'identification du client, modèle du KYA.
- *KYA (Know Your Agent)* : concept défendu, identification de l'agent, de son mandant et de ses limites.
- *Visa, Mastercard, Google* : auteurs de protocoles de paiement agentique grand public.
- *eIDAS 2.0* : règlement européen sur l'identité numérique, portefeuille et attestations d'attributs.
- *Commission européenne* : proposition fin 2025 d'étendre le portefeuille aux entreprises.

## 5. Mots-clés
agents IA, commerce agentique, identité des agents, délégation, régulation, fraude

## Lecture CPO
- **Implications** :
  - Pour tout produit qui expose des actions à des agents (achat, commande, signature), prévoir dès la conception la vérification du mandat : qui a délégué, avec quelles limites, comment révoquer.
  - Pour les directions achats et finance, la délégation de pouvoirs devient un objet à formaliser de manière lisible par une machine, pas seulement dans un document juridique.
  - Suivre les négociations eIDAS 2.0 pour les entreprises : elles pourraient fixer le standard du mandat agentique en Europe.
- **Fiabilité** : tribune d'un PDG dont l'entreprise vend de la vérification de confiance B2B, donc intéressé à l'émergence du KYA. Aucun chiffre ; le raisonnement juridique est clair et les faits réglementaires (eIDAS 2.0, proposition de la Commission) sont vérifiables.
- **Maturité** : Signal faible : le KYA B2B est un concept, sans protocole ni mise en œuvre citée.
- **Réutilisation** : article OCTO sur « l'agent comme produit » (le mandat comme attribut produit de l'agent) ; post LinkedIn « qui a signé, l'agent ou l'entreprise ? » ; table ronde achats et DSI sur la délégation aux agents.
