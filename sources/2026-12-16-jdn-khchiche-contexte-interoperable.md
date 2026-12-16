# Contexte interopérable : vos agents IA emporteront les consignes, pas forcément leur mémoire

**Référence** : Zakaria Khchiche, Journal du Net, 15 décembre 2026, chronique, https://www.journaldunet.com/intelligence-artificielle/1560391-contexte-interoperable-vos-agents-ia-emporteront-les-consignes-pas-forcement-leur-memoire/

**Axe** : IA appliquée au produit (Transformation des entreprises)

## 1. L'idée clé
La lettre « Interoperable Context » d'OpenAI, Microsoft, Nvidia et Notion rendra portables les consignes, procédures et accès aux données des agents, pas leur mémoire. Ce qui a de la valeur pour l'entreprise doit donc vivre dans des fichiers ouverts et versionnés (AGENTS.md, skills, serveurs MCP), et la bonne question à poser à un éditeur n'est pas « supportez-vous MCP ? » mais « que puis-je exporter, et que perdrais-je en partant ? ».

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [OpenAI, Microsoft, Nvidia et les standards de portabilité du contexte](2026-12-09-cio-standards-portabilite-contexte-agents.md), qui couvre déjà la lettre, ses limites (mémoire non portable, pas de calendrier) et l'avis des analystes ; la fiche [Boidin, la mémoire des agents](2026-12-10-jdn-boidin-memoire-agents.md).
- **Cinq règles opérationnelles pour des agents portables**, tirées de plus de 200 agents en production selon l'auteur : consignes versionnées dans un AGENTS.md du dépôt, une procédure métier égale une skill (SKILL.md plus documents de référence), données via MCP plutôt que connecteurs dédiés, corrections répétées des utilisateurs réinjectées dans les skills après relecture humaine, filtrage des habilitations dans l'index ou le serveur MCP et jamais dans les consignes. La fiche CIO restait au niveau stratégique ; celle-ci donne le mode d'emploi.
- **La question d'achat reformulée** : exporter consignes, procédures et accès dans un format ouvert, et chiffrer ce qui serait perdu (ce que l'agent a seulement « retenu »). Critère directement utilisable en appel d'offres.
- **L'absence d'Anthropic signalée** : à l'origine de MCP et d'Agent Skills, Anthropic ne signe pas la lettre, mais ces standards sont confiés à l'Agentic AI Foundation (Linux Foundation). Détail absent de la fiche CIO, et les quatre standards de départ sont nommés, dont Agent Plugins.
- Pour le reste (engagement sans spécification ni calendrier, mémoire propre à chaque plateforme) : redite de la fiche CIO.

## 3. Résumé
L'auteur part de la lettre publiée le 7 décembre 2026 par OpenAI, Microsoft, Nvidia et Notion : élargir la prise en charge des standards qui font circuler le contexte d'un client entre agents, étendre l'existant, écrire les manquants, avec un groupe de travail ouvert. Quatre standards servent de base : MCP (accès aux données et outils), AGENTS.md (consignes), Agent Skills (procédures) et Agent Plugins (qui regroupe les précédents). La lettre admet que historique, mémoires, personnalisation et états internes peuvent rester propres à chaque plateforme. Conséquence pour un DSI : stocker ce qui a de la valeur dans des fichiers ouverts, pas dans la mémoire d'une plateforme. L'auteur déroule ensuite ses cinq règles (consignes versionnées, une skill par procédure, avec le chargement à la demande de Microsoft Agent Framework en exemple, données via MCP, boucle de retour d'expérience relue par un humain, droits d'accès dans la source). Il nuance : c'est un engagement sans spécification ni calendrier, chaque plateforme garde mémoire et personnalisation, et Anthropic n'a pas signé, même si ses standards sont hébergés par la Linux Foundation. Il conclut par la question à poser à chaque éditeur : ce qui tient dans un fichier sera portable, ce que l'agent a seulement retenu ne le sera pas forcément.

## 4. Citations et noms
**Citations** :
- « Les consignes sont des fichiers versionnés, pas des champs dans un éditeur. », Zakaria Khchiche
- « Un contexte portable n'est pas un contexte ouvert à tous. », Zakaria Khchiche

**Noms cités** :
- *Zakaria Khchiche* : chroniqueur, accompagne le déploiement d'agents IA (plus de 200 en production revendiqués).
- *OpenAI, Microsoft, Nvidia, Notion* : signataires de la lettre « Interoperable Context ».
- *MCP, AGENTS.md, Agent Skills, Agent Plugins* : les quatre standards de départ.
- *Anthropic* : à l'origine de MCP et d'Agent Skills, non signataire.
- *Agentic AI Foundation (Linux Foundation)* : structure qui héberge MCP et Agent Skills.
- *Microsoft Agent Framework* : exemple de chargement des skills à la demande.

## 5. Mots-clés
interopérabilité, dépendance fournisseur, couche de contexte, skills, agents IA, réversibilité

## Lecture CPO
- **Implications** :
  - Traiter consignes et procédures d'agent comme du code produit : dans le dépôt, versionnées, relues, testées ; refuser les configurations enfermées dans l'interface d'un éditeur.
  - Ajouter aux grilles d'achat la question d'export (consignes, skills, accès) et une estimation de ce que coûterait la perte de la mémoire.
  - Organiser la boucle de feedback utilisateur vers les skills comme un rituel produit, avec relecture humaine.
  - Placer les habilitations dans la couche de données, jamais dans le prompt.
- **Fiabilité** : praticien qui vend de l'accompagnement d'agents ; chiffre de 200 agents non vérifiable ; faits sur la lettre cohérents avec la fiche CIO.
- **Maturité** : Tendance émergente : les formats ouverts sont adoptés, mais la portabilité promise par la lettre n'est qu'un engagement.
- **Réutilisation** : article OCTO « l'agent comme produit » (le contexte comme actif versionné) ; checklist client « cinq règles pour un agent portable » ; post LinkedIn « vos agents emporteront les consignes, pas la mémoire ».
