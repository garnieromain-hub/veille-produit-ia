# Cheaper tokens, bigger bills: The AI cost paradox CIOs can't ignore

**Référence** : Olga Mykhaylyuk (chercheuse en prise de décision stratégique fondée sur les preuves, conseillère de dirigeants, enseignante en MBA), CIO.com, 1er décembre 2026, article d'opinion, https://www.cio.com/article/4254611/cheaper-tokens-bigger-bills-the-ai-cost-paradox-cios-cant-ignore.html

**Axe** : Investissement tech

## 1. L'idée clé
Le prix du token baisse, mais la facture de l'IA monte, parce que l'usage croît plus vite que le prix ne baisse et que l'essentiel du coût est sous la ligne de flottaison : vérification, nettoyage des données, gouvernance, dépendance au fournisseur. Le DSI doit juger l'IA à la qualité des décisions d'investissement, et non au coût unitaire, et exiger des preuves avant la dépense plutôt qu'après.

## 2. Ce qui est nouveau
**Par rapport à** : la fiche [Jetons moins chers, facture plus salée](2026-11-24-itsocial-jetons-moins-chers-facture-ia.md) (même paradoxe, déjà chiffré par Ramp et Uptime, avec le paradoxe de Jevons), la fiche [How Adesso defies the AI cost spiral](2026-11-30-cio-adesso-spirale-couts-ia.md) (un retour d'expérience de maîtrise) et la fiche [The AI invoice is a governance signal](2026-11-25-cio-mehta-facture-ia-gouvernance.md) (la facture comme signal de gouvernance). Le paradoxe lui-même et Jevons sont une redite ; l'apport est du côté de la décision.
- **Le coût par workflow complété, échecs et reprises compris** : les agents déplacent le coût de l'exécution vers la vérification et ne passent à l'échelle que là où l'on peut vérifier. Cette unité va plus loin que le « coût par tâche » d'Uptime en intégrant les échecs.
- **Le biais du pilote** : volontaires motivés, données nettoyées à la main, conformité repoussée. L'autrice applique la « vue intérieure » de Kahneman et Lovallo au business case IA et demande une « vue extérieure » fondée sur des projets comparables.
- **Une matrice risque et ambiguïté** : tri de documents et routage de tickets sont peu coûteux à automatiser et à vérifier ; crédit, recrutement, juridique et clinique voient la supervision absorber les économies.
- **Les heures gagnées n'apparaissent pas dans les comptes** sans refonte des processus ; d'où une logique d'investisseur (pipeline, due diligence, financement par étapes, arrêt rapide) et une liste de décisions à prendre avant tout engagement.

## 3. Résumé
L'autrice part du constat : le prix unitaire baisse, l'usage croît bien plus vite. Elle passe en revue les modèles de paiement (par utilisateur, par action, par appel d'API, par capacité GPU), chacun avec son risque : licences inutilisées, actions d'agents qui se multiplient, double comptage. Elle rapporte ensuite ses échanges avec des DSI de grandes entreprises, qui ne savent plus quel est leur rôle, comment justifier la dépense au CFO, ni comment préparer le budget suivant sans pouvoir montrer ce qu'a apporté le précédent : le business case reposait sur le prix des tokens, le coût réel n'est apparu qu'en production. Elle convoque l'effet Jevons (1865, charbon et machine à vapeur) et note que, contrairement à l'expérience humaine, le coût de l'IA augmente avec le contexte retenu (l'image de l'imprimante dont l'encre coûte cher). Elle distingue ensuite le chatbot qui répond de l'agent qui agit, et propose le coût par workflow complété. Vient l'iceberg : sous la facture du fournisseur, les workflows, les données (trois versions d'une politique de voyage qui coûtent chaque jour via le RAG), le management humain, la gouvernance, la conformité et la dépendance stratégique. L'exemple d'une équipe de cinq analystes, dont le rapport mensuel rédigé par l'IA exige une longue vérification le lundi matin, illustre les coûts non comptés et le biais du pilote. Une matrice risque et ambiguïté situe les tâches. Sur le ROI, deux heures gagnées par semaine ne se voient pas si elles sont réabsorbées ; les gains durables passent par la refonte des processus. Elle recommande de fixer avant d'engager la dépense la métrique et son dénominateur, la tolérance à l'erreur, la vue extérieure, les critères de passage à l'échelle ou d'arrêt et le décideur. Conclusion : le DSI doit être le plus sceptique dans la salle, sans dire non.

## 4. Citations et noms
**Citations** :
- « Le prix unitaire baisse bel et bien. L'usage, lui, croît beaucoup plus vite. » (« The price per unit is indeed falling. Usage, though, is growing much faster. »), Olga Mykhaylyuk.
- « Être sceptique ne veut pas dire dire non. » (« Being sceptical doesn't mean saying no. »), Olga Mykhaylyuk.

**Noms cités** :
- *Olga Mykhaylyuk* : autrice, chercheuse et conseillère en qualité des décisions.
- *William Stanley Jevons* : économiste, effet de rebond observé en 1865 sur le charbon, appliqué à l'IA.
- *Daniel Kahneman et Dan Lovallo* : « Delusions of Success » (Harvard Business Review, juillet 2003), vue intérieure contre vue extérieure.
- *Paradoxe de Jevons* : une ressource moins chère suscite plus d'usages et la consommation totale monte.
- *Vue extérieure* (outside view) : estimer un projet à partir des résultats de projets comparables.

## 5. Mots-clés
coûts des tokens, mesure du ROI, budgets IT, gouvernance IA, business case, vérification

## Lecture CPO
- **Implications** :
  - Dans le business case d'une fonctionnalité IA, chiffrer le coût par workflow complété (échecs et reprises inclus) et le temps de vérification humaine, pas seulement le prix des tokens.
  - Se méfier des résultats de pilote : noter explicitement ce qui a été facilité (volontaires, données nettoyées, conformité repoussée) avant d'extrapoler.
  - Gérer le portefeuille d'initiatives IA comme un investisseur : financement par étapes, critères d'arrêt fixés à l'avance, décideur nommé.
  - Mettre le tri des données (doublons, versions) au budget du responsable de processus métier.
- **Fiabilité** : chercheuse et conseillère, sans produit IA à vendre mais avec une activité de conseil en décision. Aucune donnée chiffrée sur les prix ou les coûts : les exemples (cinq analystes, deux heures, trois versions) sont illustratifs. Les références (Jevons, Kahneman et Lovallo) sont solides.
- **Maturité** : Tendance émergente : le paradoxe est bien documenté, mais les unités de compte (coût par workflow) et la gestion des initiatives IA en logique d'investisseur restent peu pratiquées.
- **Réutilisation** : présentation client DSI ou CFO sur le budget IA 2027 (l'iceberg des coûts et la liste des décisions avant engagement) ; article OCTO sur le lean portfolio appliqué à l'IA, en complément des fiches IT Social et Adesso.
