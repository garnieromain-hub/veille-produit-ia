# Avec Amazon Quick et l'IA agentique, AWS se relance dans la course à la bureautique

**Référence** : Laurent Delattre, IT for Business (rubrique @Work), 1er décembre 2026, article (annonces d'AWS re:Invent), https://www.itforbusiness.fr/amazon-quick-aws-bureautique-ia-agentique-110619

**Axe** : IA appliquée au produit (Investissement tech)

## 1. L'idée clé
AWS revient sur la bureautique, qu'il avait quittée en abandonnant WorkDocs en 2025, avec Quick Docs, Quick Sheets et Quick Slides : des documents où un agent agit à la place de l'utilisateur (« l'ère du faire faire »). Mais déloger Word et Excel demandera plus qu'une couche d'IA, et l'offre reste en préversion, avec une tarification à l'« heure d'agent » difficile à prévoir.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Ignite 2026 du même auteur](2026-11-26-itforbusiness-ignite-2026-entreprise-agentique.md) (Microsoft fait d'Office un ensemble de modules de Copilot) et la fiche [IT for Business sur les métriques de facturation de l'IA](2026-11-24-itforbusiness-metriques-facturation-ia-dsi.md).
- **Un quatrième acteur dans la bureautique agentique** : après Microsoft (Copilot Workspaces), Google (Gemini dans Chat) et OpenAI (ChatGPT Space, agent « dot »), AWS entre avec une suite complète, compatible Word, Excel et PowerPoint.
- **Une unité de facturation nouvelle, l'heure d'agent** : 8 heures incluses par utilisateur et par mois en Professional, 18 en Enterprise, 3 $ l'heure au-delà, le mode « Smart » consommant plus que « Fast ». C'est un exemple concret de facturation à l'usage de l'agent, distincte du siège et du token.
- **Deux grilles tarifaires** : de gratuit à 100 $ par utilisateur et par mois sur quick.aws.com, de 3 $ à 40 $ via la console AWS, plus 250 $ d'infrastructure par compte.
- **Un traitement hybride sur poste avec HP** : en 2027, la requête est planifiée dans le cloud et exécutée en grande partie sur des PC IA HP, pour réduire tokens et latence et garder les données en local.
- **Les angles morts pour l'Europe** : régions d'hébergement et contrôles d'administration non précisés ; l'auteur juge aussi les éditeurs européens trop occupés à cloner Microsoft 365.

## 3. Résumé
L'article ouvre sur le retour d'AWS dans le traitement de texte, le tableur et les présentations, face à Microsoft 365 et Google Workspace, alors qu'Amazon avait abandonné WorkDocs en 2025 et que l'IA agentique bouleverse le secteur. À re:Invent, AWS présente Quick Docs, Quick Sheets et Quick Slides, qui rejoignent Amazon Quick (ex-Quick Suite, lancé en octobre 2025). Exemples : un commercial demande à l'agent de modifier une diapositive d'après un retour client ; un tableur de prévisions se met à jour seul après une vente conclue dans le CRM ; les modifications sont tracées et les sources indiquées. La technologie de Quick Docs sert déjà chaque mois à plus de 150 000 salariés d'Amazon ; Quick Sheets offre plus de 500 fonctions, des tableaux croisés et des connexions à S3 et Aurora. L'auteur compare avec Microsoft, Google et OpenAI, et critique les éditeurs européens. Viennent la compatibilité (import et export Office, extensions Office et Outlook), le calendrier (Quick Docs en préversion en décembre 2026, Sheets et Slides en janvier 2027, sans date de disponibilité générale), les tarifs et quotas d'heures d'agent, puis le partenariat HP pour 2027. Côté sécurité, hébergement AWS et chiffrement, mais régions et contrôles non précisés, un point bloquant pour les entreprises françaises. Conclusion : l'IA transforme la bureautique, mais pour déloger Word et Excel « il faudra plus qu'une sauce IA bien relevée ».

## 4. Citations et noms
**Citations** :
- « Nous entrons dans l'ère du « faire faire » », Laurent Delattre
- « il faudra plus qu'une sauce IA bien relevée », Laurent Delattre

**Noms cités** :
- *AWS, Amazon Quick (Quick Docs, Quick Sheets, Quick Slides)* : nouvelle suite bureautique agentique annoncée à re:Invent.
- *WorkDocs* : ancienne suite d'Amazon, abandonnée en 2025.
- *Microsoft (Copilot Workspaces, Ignite 2026), Google (Gemini, Google Chat), OpenAI (ChatGPT Space, agent « dot »)* : concurrents dans la bureautique agentique.
- *HP* : partenaire pour l'exécution hybride sur PC IA en 2027.
- *Amazon S3, Aurora* : sources de données connectables à Quick Sheets.
- *Heure d'agent* : unité de facturation et de quota de l'offre.

## 5. Mots-clés
bureautique agentique, agents ia, tarification, souveraineté, dépendance éditeur

## Lecture CPO
- **Implications** :
  - Pour les DSI, une alternative de plus à Microsoft 365 pour négocier, mais en préversion et sans garanties d'hébergement en Europe : à suivre, pas à déployer.
  - Prévoir dans les business cases une ligne « consommation d'agent » (heures ou tokens) en plus de la licence par siège, avec un risque de dépassement.
  - Pour les équipes produit, le modèle « l'agent modifie le document et trace ses sources » devient le standard d'interaction à viser.
- **Fiabilité** : journaliste spécialisé, regard critique ; chiffres issus des annonces d'AWS (150 000 utilisateurs internes, tarifs), non vérifiés de façon indépendante.
- **Maturité** : Signal faible pour AWS (préversion, pas de date de disponibilité) ; Tendance émergente pour la bureautique agentique en général.
- **Réutilisation** : en table ronde DSI sur la tarification de l'IA (heure d'agent contre siège) ; en présentation client sur le paysage concurrentiel de la bureautique agentique, avec la fiche Ignite.
