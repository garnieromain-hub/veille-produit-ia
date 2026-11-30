# Le marché de l'intégration informatique se recompose sous l'effet de la faible valeur des chantiers agentiques

**Référence** : Mourad Krim, IT Social, 27 novembre 2026, article d'analyse (s'appuie sur des communiqués d'acquisitions, le rapport Tech Trends 2026 de Malt et des offres d'emploi d'éditeurs), https://itsocial.fr/tech-digital/tech-digital-articles/le-marche-de-lintegration-informatique-se-recompose-sous-leffet-de-la-valeur-basse-des-chantiers-agentiques/

**Axe** : Investissement tech (Transformation des entreprises)

**Avertissement** : les chiffres sur les projets d'agents proviennent de Malt, plateforme d'indépendants qui a intérêt à montrer la montée de ce marché ; l'auteur le signale lui-même.

## 1. L'idée clé
Construire un système d'IA agentique coûte désormais peu : un ingénieur, une API de modèle, un orchestrateur, des connecteurs et un serveur suffisent. Le marché se recompose en trois : les éditeurs de modèles placent leurs ingénieurs chez les grands comptes, des indépendants livrent des systèmes complets, et les intégrateurs installés se regroupent autour de ce que les autres garantissent mal, l'exploitation dans la durée. L'offre s'élargit, mais la responsabilité se disperse entre construction et exploitation, et retombe sur le client.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Threard sur éditeurs et cabinets de conseil](2026-11-27-silicon-threard-editeurs-cabinets-conseil.md) (les éditeurs se font consultants, les cabinets se font éditeurs), la fiche [Jain sur les plateformes SAP et ServiceNow](2026-11-24-cio-jain-agents-plateformes-sap-servicenow.md) (coentreprise de services d'Anthropic) et la fiche [Lenny sur le marché de l'emploi](2026-11-19-lenny-marche-emploi-tech-fin-2026.md) (forward deployed engineers).
- **Un troisième acteur, l'indépendant** : selon Malt, demandes de projets d'agents x60 entre 2024 et 2025, part des indépendants spécialisés x24, usage de n8n x14 (au niveau de Java en volume de projets), 65 % de la demande de compétences IA tournée vers l'ingénierie logicielle. Threard ne voyait que le face-à-face éditeurs et cabinets.
- **Le regroupement des intégrateurs s'explique par le récurrent, pas par la compétence de construction** : inherent rachète CDI (300 clients en services gérés), Rivage prend 93,94 % d'Infoclip (8 M€ de CA, plus de 70 % récurrent), Nomios rachète Orbcom. Les acquéreurs achètent contrats, clientèle et certifications.
- **L'exploitation comme terrain de la garantie** : un agent coûte peu à construire mais davantage à exploiter (supervision, sécurité, changements de version des modèles, droits d'accès), sans standard commun de niveau de service ; Malt note +72 % de projets de pilotage financier du cloud. C'est la face opérationnelle que les fiches précédentes ne traitaient pas.
- **Des montants consolidés côté éditeurs** : plus de 9 Md$ d'engagements cumulés d'OpenAI, Anthropic, Microsoft et AWS dans des structures de déploiement (début juillet), dont 2,5 Md$ et plus de 6 000 ingénieurs pour l'entité Frontier Company de Microsoft ; Mistral AI recrute pour des usages souverains, certaines offres réservées aux Français.
- **Une grille contractuelle pour la DSI** : prévoir dès le contrat qui exploite et avec quels engagements, récupérer code, documentation et accès, accepter que l'ingénieur de l'éditeur apporte vitesse mais pas neutralité, séparer construction et exploitation.

## 3. Résumé
L'article part d'un fait du 26 novembre : le groupe inherent rachète Corse Diffusion Informatique (fondée en 1983, plus de 300 clients en services gérés, montant non publié), après Inovacom et Everlink, dans le regroupement des infogéreurs régionaux. L'auteur relie trois mouvements observés depuis le printemps (rachats de petits prestataires à revenus récurrents, recrutement d'ingénieurs de déploiement par les éditeurs, multiplication des demandes d'agents sur les plateformes d'indépendants) à une même cause : la baisse du coût de construction d'un système d'IA, que les briques libres couvrent presque entièrement, Kubernetes excepté. Il illustre avec le rapport Malt Tech Trends 2026 (x60, x24, n8n x14, profils seniors choisis pour leur rapidité, direction technique à temps partagé en plus forte hausse), en rappelant que Malt est intermédiaire. Deuxième volet, les éditeurs : plus de 9 Md$ engagés dans le déploiement, Frontier Company chez Microsoft, coentreprise d'Anthropic avec Goldman Sachs, Blackstone et Hellman & Friedman pour les entreprises moyennes, filiale de déploiement d'OpenAI qui recrute à Paris, offres souveraines de Mistral AI ; ils prennent aux ESN la part visible du passage en production tout en restant leurs partenaires. Troisième volet, les intégrateurs : Rivage et Infoclip, Nomios et Orbcom, et Hermitage Solutions qui crée Hermitage Consulting pour faire de ses plus de 700 partenaires des « Managed Intelligence Providers », sur fond de pression sur les taux journaliers. Tension centrale : un agent coûte peu à construire mais cher à exploiter, l'AI Act impose documentation et garanties sans standard de service, et l'intégrateur offre astreinte, supervision, délais de rétablissement et assurance qu'un indépendant assume mal. Conclusion : plus d'offre et moins cher pour la DSI et la PME, mais une responsabilité qui retombe sur le client, d'où quatre recommandations contractuelles.

## 4. Citations et noms
**Citations** :
- Mourad Krim, chapeau de l'article : « Les coûts de construction bas des systèmes d'IA agentique recompose le marché de l'intégration informatique. »

**Noms cités** :
- *inherent* : groupe français de services IT, acquéreur de CDI, Inovacom et Everlink.
- *Corse Diffusion Informatique (CDI)* : infogéreur corse racheté ; son dirigeant Pierre-Marie Armanet reste en place.
- *Malt* : plateforme d'indépendants, source des chiffres Tech Trends 2026 (plus de 250 000 experts tech et data revendiqués).
- *n8n* : outil libre d'automatisation dont l'usage est multiplié par 14.
- *OpenAI, Anthropic, Microsoft, AWS* : éditeurs et clouds engageant plus de 9 Md$ dans le déploiement.
- *Frontier Company* : entité interne de Microsoft, plus de 6 000 ingénieurs, 2,5 Md$.
- *Goldman Sachs, Blackstone, Hellman & Friedman* : partenaires de la coentreprise de services d'Anthropic.
- *Mistral AI* : recrute des ingénieurs de déploiement pour la défense et les institutions souveraines.
- *Rivage Groupe, Infoclip* : holding d'infogérance et ESN parisienne rachetée à 93,94 %.
- *Nomios, Orbcom* : groupe européen de cybersécurité et prestataire portugais racheté.
- *Hermitage Solutions, Hermitage Consulting* : distributeur lyonnais et sa filiale qui promeut le statut de « Managed Intelligence Provider ».
- *Règlement européen sur l'IA (AI Act)* : impose documentation et garanties pour certains usages.

## 5. Mots-clés
agents IA, modèle économique, concentration du marché, mise en production, dépendance fournisseur

## Lecture CPO
- **Implications** :
  - Dans tout business case d'agent, chiffrer l'exploitation (supervision, mises à jour de modèles, sécurité) séparément de la construction : c'est elle qui coûte.
  - Désigner l'exploitant et ses engagements dès la contractualisation, et récupérer code, documentation et accès pour rester réversible.
  - Utiliser les ingénieurs de déploiement des éditeurs pour la vitesse, en gardant en interne ou chez un tiers la capacité d'arbitrer entre modèles.
  - Côté portefeuille de prestataires : un indépendant pour construire, un intégrateur pour opérer, une équipe produit pour porter la responsabilité de bout en bout.
- **Fiabilité** : journaliste IT qui assemble communiqués d'acquisitions (chiffres déclaratifs), offres d'emploi et rapport Malt (plateforme intéressée, méthodologie non détaillée). La thèse causale (coût de construction bas expliquant les trois mouvements) est l'interprétation de l'auteur, plausible mais non démontrée.
- **Maturité** : Tendance émergente : les mouvements sont documentés (rachats, montants engagés par les éditeurs), mais l'articulation construction et exploitation n'a encore ni standard ni modèle contractuel établi.
- **Réutilisation** : article OCTO sur « construire un agent ne coûte rien, l'exploiter si » ; présentation client DSI sur le choix des partenaires (éditeur, indépendant, intégrateur) et les quatre clauses à prévoir ; table ronde sur l'avenir des ESN, en croisant avec la fiche Threard.
