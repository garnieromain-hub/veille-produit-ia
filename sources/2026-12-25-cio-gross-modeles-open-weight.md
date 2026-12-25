# What IT leaders should know about open-weight AI models

**Référence** : Grant Gross, CIO.com, 24 décembre 2026, article d'analyse (« Ce que les DSI doivent savoir sur les modèles d'IA à poids ouverts »), https://www.cio.com/article/4263241/what-it-leaders-should-know-about-open-weight-ai-models.html

**Axe** : IA appliquée au produit (Investissement tech)

> **Conflit d'intérêts** : cette fiche a été rédigée par un modèle Claude ; Claude est cité parmi les modèles fermés de comparaison.

## 1. L'idée clé
Les modèles à poids ouverts gagnent les entreprises pour leur coût et le contrôle qu'ils donnent, et Gartner leur prédit 90 % des workflows agentiques d'ici 2030. Mais ils ne suppriment pas le coût, ils le déplacent : en détenant les poids, l'entreprise devient son propre fournisseur (hébergement, GPU, correctifs, evals, garde-fous, sécurité). Ils ne sont moins chers qu'à volume élevé et stable, avec les compétences en interne.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [baromètre OpenRouter](2026-12-10-silicon-openrouter-barometre-usages-ia.md) (78 % des tokens sur des modèles ouverts, mais 25 à 30 % des dépenses) et la fiche [Mistral 5](2026-12-21-itforbusiness-mistral-5-nano-flash.md) (sobriété qui rend crédible l'hébergement interne) ; le discours dominant présente le modèle ouvert comme simplement moins cher et plus souverain.
- **« Vous devenez le fournisseur »** : Anshul Sharma (Bristol Myers Squibb) liste les coûts transférés à l'IT (hébergement, capacité GPU, correctifs, évaluation, supervision, garde-fous), souvent sous-estimés. Les fiches précédentes raisonnaient en prix du token.
- **Un seuil de rentabilité qualifié** : le token ouvert coûte environ six fois moins cher (Yumei Dou, InAI Capital), mais le coût total n'est plus bas qu'à volume élevé et stable, avec les compétences en interne.
- **Un projet Gartner chiffré** : 90 % des workflows agentiques d'entreprise sur des modèles ouverts d'ici 2030, les étapes routinières traitées « à parité » pour un quart du prix du modèle fermé le moins cher.
- **Un risque de sécurité mesuré** : selon une évaluation du CAISI (NIST) citée par Dou, des agents bâtis sur le modèle ouvert le plus sûr de DeepSeek sont 12 fois plus détournables que les modèles américains de référence. L'absence de restrictions sur les usages cyber sert aux défenseurs comme aux attaquants.
- **Une deuxième source d'usage** : sur l'AI Gateway de Vercel (via LocalClaw.io), environ 63 % des tokens passent par des modèles ouverts mi-octobre, contre 51 % 90 jours plus tôt, avec un pic à 81 % en septembre. Cela recoupe la tendance d'OpenRouter sur un autre canal.

## 3. Résumé
L'article part de l'intérêt croissant des DSI pour les modèles à poids ouverts, qu'ils peuvent exécuter sur leur infrastructure et affiner, face à ChatGPT ou Claude. Il rappelle que ces modèles existent depuis avant GPT-2 (2019) et cite la projection de Gartner (90 % des workflows agentiques en 2030), argumentée par les analystes Mark Petty et Raymond Paquet. Viennent les données de Vercel et le point de vue de Mohamed Elgendy (Kolena) : la qualité est suffisante dans la plupart des cas, la vraie question est le niveau de contrôle voulu, et l'économie se paie en travail d'exploitation et de sécurité. Partie « Now, you're the vendor » : Anshul Sharma conteste l'argument du coût, qui passe de la facture à l'équipe interne ; Yumei Dou chiffre l'écart de prix du token et pose les conditions de rentabilité, puis cite l'évaluation du CAISI sur DeepSeek. Partie « Security in the spotlight » : Matt Wyckhouse (Finite State) souligne que l'hébergement interne met la sécurité à la charge de l'IT, que beaucoup de modèles viennent de Chine et que le plus grand risque est un hébergement sur une infrastructure adverse ; l'absence de restrictions cyber aide les défenseurs mais aussi les attaquants. Conclusion, « Interest growing » : Sharma prévoit une forte croissance, notamment dans les secteurs réglementés, et un mix routé entre modèles de pointe pour les questions rares et difficiles et modèles ouverts pour les volumes prévisibles.

## 4. Citations et noms
**Citations** :
- « Les modèles à poids ouverts ne suppriment pas le coût. Ils le déplacent de la facture vers votre propre équipe. » (« Open-weight models don't remove cost. They move it from the invoice to your own team. », Anshul Sharma, Bristol Myers Squibb)
- « Détenir les poids fait du red-teaming, des correctifs et du post-entraînement le travail de votre équipe. » (« Holding the weights makes red-teaming, patching, and post-training your team's job. », Yumei Dou, InAI Capital)

**Noms cités** :
- *Gartner, Mark Petty, Raymond Paquet* : cabinet et analystes auteurs de la projection 2030.
- *Vercel AI Gateway, LocalClaw.io* : passerelle d'accès aux modèles et site qui en relaie les données d'usage.
- *Mohamed Elgendy (Kolena)* : PDG d'un éditeur d'évaluation de modèles, pour qui la question est le niveau de contrôle.
- *Anshul Sharma (Bristol Myers Squibb)* : responsable des systèmes de connaissance, praticien sceptique sur le coût, partisan du routage.
- *Yumei Dou (InAI Capital)* : fondatrice et directrice IA d'un fonds, chiffre l'écart de prix et les risques.
- *CAISI (NIST), DeepSeek* : centre américain d'évaluation et modèle chinois jugé 12 fois plus détournable.
- *Matt Wyckhouse (Finite State)* : PDG d'un éditeur de sécurité, sur la provenance et l'hébergement des modèles.
- *ChatGPT, Claude, GPT-2* : modèles fermés de comparaison et repère historique.

## 5. Mots-clés
modèles ouverts, coûts des tokens, routage de modèles, build vs buy, sécurité des agents, FinOps

## Lecture CPO
- **Implications** :
  - Un business case de modèle ouvert doit compter le coût complet (GPU, exploitation, evals, garde-fous, red-teaming, compétences), pas le prix du token : la rentabilité suppose un volume élevé et stable.
  - Concevoir le produit avec un routage entre modèles de pointe et modèles ouverts selon la difficulté et le volume des tâches.
  - Faire de la provenance du modèle et du lieu d'hébergement un critère de choix explicite, avec un test de sécurité (détournement d'agent) avant mise en production.
- **Fiabilité** : journaliste de CIO.com, cinq sources nommées (un praticien de grand groupe, un fonds, deux éditeurs, Gartner) ; chiffres Gartner et CAISI rapportés sans méthodologie, données Vercel de seconde main via un site tiers ; aucun modèle ouvert occidental (Mistral, Llama) n'est évoqué.
- **Maturité** : Tendance émergente : la part des modèles ouverts monte nettement sur les passerelles, mais le coût complet en entreprise reste peu documenté.
- **Réutilisation** : post LinkedIn « le modèle ouvert déplace le coût de la facture vers l'équipe » ; présentation client DSI sur le build vs buy des modèles, à croiser avec les fiches OpenRouter et Mistral 5.
