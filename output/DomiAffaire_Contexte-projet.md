# DomiAffaire-beta · Contexte du projet

Document de travail pour **Wassim Ouertani, Firas Chabbouh, Ines Cherif et Rihab Gharbi**. Le projet réunit **Qualité du logiciel** et **DevOps & IaC** dans un rapport DMAIC unique. La coordination par Wassim est une proposition à valider en équipe.

## 1. Périmètre et état du code

- **API** dans `api/` avec Spring Boot, Maven, Java 17 et MongoDB.
- **Client web** dans `web-client-07-06-2024/` avec Angular 15.
- Les travaux portent sur l’API et le client web. Les autres applications présentes dans l’historique sont hors périmètre. Le sujet demande d’améliorer les fonctionnalités existantes sans ajouter de fonctionnalités métier.
- Les tests Java, les tests Angular et les scénarios Cypress ont été retirés de la copie de travail avec leurs configurations et dépendances de test. Le chat a été retiré du frontend, y compris ses boutons, sa route et ses dépendances. L’acceptation et le rejet des consultations restent disponibles dans le code. Le retrait du chat concernait le frontend.
- **Vérifié après modification.** `mvn -o clean package` a réussi. L’API a démarré avec MongoDB et `GET /api/visitors/faqs` a renvoyé HTTP 200 et une liste JSON. Le build Angular de développement a réussi avec `npm run build -- --configuration development`. Dans Chrome, l’accueil et la connexion s’affichent et l’ancienne route du chat mène à la page 404. Ces contrôles couvrent le démarrage et les routes citées.
- **Point ouvert.** Le build Angular de production échoue sur le budget de 4 kB pour les feuilles de style de l’accueil, du pied de page et du composant des échéances.

### Cadrage et baseline à valider

Le sujet exige un dépôt d’équipe neuf et le tag `v0-baseline` sur le premier commit de l’import à l’identique. La copie de travail a déjà été modifiée. Validez avec les enseignants quel instantané utiliser comme référence et documentez l’état des suites de tests et du chat à cet instantané. Avant de publier le dépôt, vérifiez l’éligibilité du code, sa provenance et l’absence de secrets et de données privées.

### À rendre à la fin de la semaine 1

Une fiche de cadrage d’une page, à faire valider par les deux enseignants. Inclure l’origine, l’auteur ou coauteur, l’équipe et son chef, la taille du code, la stack, l’état DevOps et les caractéristiques ISO/IEC 25010 envisagées. Vérifier qu’au moins un membre a coécrit le code, que celui-ci est partageable et que le dépôt ne contient aucun secret.

## 2. Cadre des deux matières

- **DMAIC** structure l’amélioration de cette application existante. **DMADV**, abordé dans le cours, s’applique à la conception d’un produit ou d’un processus. Le projet demandé utilise DMAIC.
- **ISO/IEC 25010** sert à structurer le contrat de qualité produit. Indiquez l’édition retenue. Avec l’édition 2023, **ISO/IEC 25019:2023** fournit le modèle de qualité à l’utilisation.
- **ISO/IEC 5055** concerne les mesures automatisées de la qualité du code source. Complétez-les par des métriques orientées objet pour le Java et des métriques web.
- **CMMI** peut éclairer l’audit des pratiques et des preuves de l’équipe, notamment les revues, la gestion des changements et la reproductibilité.
- Le sujet DevOps demande Git, une plateforme GitHub ou GitLab, un pipeline GitHub Actions ou GitLab CI, Docker et Compose, un environnement de staging, deux contrôles de sécurité automatisés et un Quality Gate bloquant.

## 3. Travaux communs et phases DMAIC

**Define et Analyze sont des rendus communs.** Pour **Measure, Improve et Control**, inscrivez dans le rapport le périmètre et les preuves de chaque membre.

### 1. Define · production collective

Les quatre préparent le questionnaire, recueillent au moins cinq réponses et conservent les questions, les réponses brutes, l’analyse et les actions retenues. Auditez Git, tests, Docker, CI/CD, déploiement, supervision, documentation et secrets. Choisissez 2 à 4 caractéristiques produit ISO/IEC 25010 et indiquez l’édition utilisée. Définissez aussi la qualité à l’utilisation à partir des tâches et des réponses. Versionnez mesures, outils et seuils dans docs/contrat-qualite.md.

### 2. Measure · responsables individuels

Établissez la référence sur v0-baseline. Couvrez les trois familles de produit : code source ISO 5055, métriques orientées objet et métriques web. Reconstituez les quatre indicateurs DORA du sujet : fréquence, délai de livraison, taux de déploiements problématiques et délai de rétablissement. Consignez les données manquantes. Chaque résultat doit avoir une valeur, un outil, ses paramètres ou sa commande et une interprétation. Automatisez la collecte et archivez les rapports dans docs/mesures/v0/.

### 3. Analyze · production collective

Classez les défauts dans un Pareto. Construisez des diagrammes d’Ishikawa pour deux ou trois problèmes dominants. Croisez les alertes et l’historique de modifications pour identifier les fichiers prioritaires. Adoptez un plan commun qui relie chaque chantier DevOps à un défaut mesuré. Pour chaque ligne, indiquez le défaut, le chiffre initial, la cause, l’action, la cible et le nom du responsable.

### 4. Improve · responsables individuels

Réalisez le plan en PR et expliquez dans le rapport le lien entre chaque changement et sa mesure. Relisez le travail d’un autre membre et partagez les résultats de tests, de scans et de déploiement.

### 5. Control · responsables individuels

Rejouez les mesures sur v1-final avec les mêmes outils et paramètres. Comparez les chiffres, expliquez les écarts, testez le blocage du Quality Gate et préparez ensemble la soutenance.

## 4. Répartition individuelle dans les deux matières

Cette répartition est proposée. Les exemples de défauts, les outils et les seuils sont à confirmer à partir des mesures initiales.

### Wassim Ouertani · Fiabilité de l’API et intégration continue

Qualité du logiciel. À Measure, auditer les tests, mesurer la couverture initiale et cibler les services métier qui méritent un filet de sécurité. Les échéances et les réservations sont des candidats à valider après l’analyse. À Improve, proposer trois tests unitaires métier et un test d’intégration. À Control, comparer la couverture et la fiabilité sur les mêmes parcours.

### Wassim · Travail DevOps et preuves

Structurer le workflow Git et les jobs de CI : compilation, tests unitaires, tests d’intégration, analyse et publication d’artefacts. Configurer les déclencheurs et les checks requis avec Rihab. Estimer le délai de mise en production d’après les preuves disponibles. Livrer une PR CI et tests API, des rapports de couverture visibles et une exécution où un test en échec rend la CI rouge.

### Firas Chabbouh · Maintenabilité et environnement reproductible

Qualité du logiciel. À Measure, collecter les métriques orientées objet du Java, comme la cohésion LCOM et la profondeur DIT, puis relever les alertes de maintenabilité avec un analyseur du code. À Improve, refactorer un point chaud confirmé, écrire deux tests unitaires métier et un test d’intégration avec Wassim. À Control, refaire les mesures OO et expliquer les effets du refactoring.

### Firas · Travail DevOps et preuves

Construire les images multi-stage du web et de l’API et fournir compose.yaml avec MongoDB et un volume. Documenter les variables dans .env.example et rendre l’analyse reproductible en conteneur. Comparer la taille des images avant et après optimisation. Livrer une PR Docker/IaC, une commande d’analyse documentée et une exécution de docker compose up depuis un poste propre.

### Ines Cherif · Qualité web et déploiement continu

Qualité du logiciel. Coordonner le questionnaire commun. À Measure, auditer les parcours web retenus (par exemple connexion, échéances et demandes de consultation) avec Lighthouse et une grille de tâches. Définir les mesures de réussite, de durée ou de satisfaction. À Improve, corriger un défaut web mesuré. À Control, rejouer les audits et les tâches sur staging dans des conditions comparables.

### Ines · Travail DevOps et preuves

Automatiser la publication d’images versionnées et le déploiement staging après fusion vers main, avec scripts/deploy.sh. Ajouter un contrôle post-déploiement qui échoue si l’application ne répond pas. Documenter la fréquence de déploiement et le délai de rétablissement selon les preuves disponibles. Livrer une PR CD, un journal de déploiement, une preuve de smoke test et les résultats des parcours.

### Rihab Gharbi · Sécurité du code et Quality Gate

Qualité du logiciel. À Measure, relever et interpréter les défauts de sécurité et de fiabilité du code source avec un analyseur retenu pour ISO 5055, en coordination avec Firas. Avec l’équipe, proposer des seuils argumentés. À Improve, corriger un défaut confirmé. À Control, re-mesurer et expliquer l’écart v0/v1.

### Rihab · Travail DevOps et preuves

Brancher deux contrôles de sécurité automatisés, par exemple dépendances et secrets. Relier le Quality Gate aux seuils du contrat et le rendre obligatoire avec Wassim. Documenter le taux de déploiements problématiques à partir des traces disponibles. Livrer une PR DevSecOps, les rapports des scans et les captures d’une CI verte puis d’une PR de démonstration bloquée par le gate.

## 5. Livrables et soutenance

### Git et qualité automatique

Travaillez avec main, develop et des branches par action. Utilisez des préfixes cohérents (test:, ci:, refactor:, etc.). Fusionnez au moins quatre PR vers develop, chacune commentée et relue par un autre membre. Protégez main contre les pushes directs et imposez les checks verts. Chacun laisse des commits, des branches et des revues traçables. Vérifiez le minimum global de cinq tests unitaires métier et deux d’intégration, ainsi que la couverture publiée. Le Quality Gate applique les seuils du contrat et empêche réellement la fusion.

### Dépôt et rapport

Remettez un dépôt GitHub ou GitLab avec les tags v0-baseline et v1-final, les fichiers Docker et IaC, la configuration CI/CD, le script de déploiement, le README et les rapports docs/mesures/v0/ et docs/mesures/v1/. Ajoutez docs/contrat-qualite.md, docs/tableau-de-bord.md et docs/IA.md, qui indique les usages de l’IA et ce que l’équipe a retenu, modifié ou écarté. Le rapport DMAIC réunit les deux matières à chaque phase. Joignez la fiche validée, les preuves d’enquête et les captures des pipelines vert et rouge.

### Démonstrations et évaluation

À mi-parcours, préparez le tag initial, la mesure reproductible, le plan d’action et le tableau de bord. À la fin, préparez l’évaluation croisée et l’auto-évaluation. Filmez une vidéo d’environ 3 à 5 minutes où chaque membre se présente, explique sa contribution avec sa propre voix et participe à la démonstration du commit au déploiement, plus le passage vert-rouge. En direct, montrez Compose sur un poste propre, un pipeline complet, un blocage par le gate et le tableau avant/après. Chacun doit pouvoir expliquer l’ensemble.

### Premier jalon de l’équipe

Confirmez le périmètre et le responsable, validez le traitement des tests, lancez le questionnaire et préparez le dépôt de référence. Visez un premier enchaînement dépôt, mesures et CI en fin de semaine 2, puis priorisez les corrections à partir des chiffres.

Le README doit permettre de comprendre l’application et sa stack, de la lancer localement ou avec Compose, d’exécuter les tests, de comprendre les stages du pipeline, de retrouver les seuils du Quality Gate et de contribuer. Le dashboard compare chaque métrique entre `v0-baseline` et `v1-final`, indique la cible et explique les écarts. L’équipe montre un pipeline vert et une PR de démonstration où le gate bloque la fusion.

## 6. Questionnaire à diffuser

**Titre du formulaire**  
Votre expérience sur DomiAffaire

> Ce questionnaire fait partie d’un projet universitaire sur DomiAffaire. Vous allez essayer deux tâches dans une version de démonstration, puis donner votre avis. Nous cherchons à comprendre comment l’application fonctionne pour vous. Utilisez uniquement le compte et les données fictives qui vous ont été fournis. Évitez d’inscrire votre nom, vos coordonnées ou vos identifiants dans vos réponses. Prévoyez environ 10 minutes, tâches comprises.

Dans Google Forms, utilisez le type « Choix multiples » pour chaque question à réponse unique. Les questions ouvertes signalées comme facultatives peuvent être laissées vides.

### Votre contexte

**1. Avant cette séance, aviez-vous déjà utilisé DomiAffaire ?**

- Oui, une fois
- Oui, plusieurs fois
- Non, c’est ma première utilisation.

**2. Avant cette séance, aviez-vous déjà effectué en ligne une démarche liée à la création ou à la gestion d’une entreprise ?**

- Oui
- Non
- Je ne me souviens pas.

**3. Si vous aviez une démarche de ce type à effectuer, pour laquelle utiliseriez-vous DomiAffaire en priorité ?**

- Demander une consultation
- Faire une demande de domiciliation
- Suivre une demande déjà envoyée
- Trouver des informations sur la création d’entreprise
- Autre
- Aucune de ces démarches
- Je ne sais pas.

### Envoyer une demande de consultation

> Vous souhaitez obtenir des conseils sur la création d’une entreprise. Depuis l’accueil de DomiAffaire, envoyez une demande de consultation en utilisant les informations fictives qui vous ont été fournies. Arrêtez-vous lorsque vous pensez que la demande a été envoyée ou que vous ne pouvez plus avancer.

**4. Quel résultat avez-vous obtenu ?**

- J’ai envoyé la demande sans aide
- J’ai envoyé la demande avec de l’aide
- J’ai essayé sans parvenir à l’envoyer
- Je n’ai pas essayé cette tâche.

**5. À quel point était-il facile ou difficile d’envoyer cette demande ?**

- Très difficile
- Plutôt difficile
- Ni facile ni difficile
- Plutôt facile
- Très facile
- Tâche non essayée.

**6. À la fin, à quel point étiez-vous sûr ou sûre de savoir si la demande avait été envoyée ?**

- Pas du tout sûr
- Peu sûr
- Moyennement sûr
- Plutôt sûr
- Tout à fait sûr
- Tâche non essayée.

**7. Si quelque chose vous a gêné, décrivez l’étape concernée.**

Texte libre, facultatif.

### Retrouver le statut d’une demande de domiciliation

> Une entreprise fictive a déjà déposé une demande de domiciliation. Depuis l’accueil, retrouvez la demande indiquée sur votre fiche de scénario et relevez son état actuel. Arrêtez-vous lorsque vous pensez avoir trouvé la réponse ou que vous ne pouvez plus avancer.

**8. Quel résultat avez-vous obtenu ?**

- J’ai trouvé le statut sans aide
- J’ai trouvé le statut avec de l’aide
- J’ai essayé sans parvenir à le trouver
- Je n’ai pas essayé cette tâche.

**9. Quel statut avez-vous lu pour la demande indiquée ?**

Réponse courte, facultative. Recopiez le statut tel qu’il apparaît à l’écran. Si vous ne l’avez pas trouvé, laissez le champ vide.

**10. À quel point était-il facile ou difficile de retrouver ce statut ?**

- Très difficile
- Plutôt difficile
- Ni facile ni difficile
- Plutôt facile
- Très facile
- Tâche non essayée.

**11. Si quelque chose vous a gêné, décrivez l’étape concernée.**

Texte libre, facultatif.

### Votre avis général

**12. Dans l’ensemble, dans quelle mesure êtes-vous satisfait ou satisfaite de votre expérience pendant cette séance ?**

- Très insatisfait
- Plutôt insatisfait
- Ni satisfait ni insatisfait
- Plutôt satisfait
- Très satisfait
- Aucune tâche essayée.

**13. Si vous pouviez changer une seule chose dans les écrans ou les étapes que vous venez d’utiliser, laquelle choisiriez-vous ?**

Texte libre, facultatif.

## 7. Guide de collecte pour l’équipe

### 1. Préparer les comptes et scénarios

Donnez à chaque participant un compte de démonstration et une fiche contenant les informations fictives nécessaires. Préparez une demande de domiciliation identifiable dont le statut est connu de l’observateur. Vérifiez les deux parcours sur l’environnement de démonstration avant la diffusion.

### 2. Prétester puis recruter

Demandez à une personne extérieure à l’équipe de reformuler les consignes. Corrigez les formulations mal comprises avant la collecte. Visez au moins cinq répondants. Privilégiez des utilisateurs actuels ou potentiels. À défaut, le sujet autorise des étudiants d’une autre équipe placés en situation. Si vous utilisez Google Forms, désactivez la collecte des adresses e-mail.

### 3. Observer chaque tâche

Démarrez le chronomètre à la fin de la consigne. Pour la consultation, vérifiez que la demande a été créée. Pour la domiciliation, comparez le statut donné au statut de référence. Notez l’aide donnée et l’écran où la personne s’est bloquée. Gardez des conditions comparables lors de la mesure finale.

### Grille de relevé suggérée

Code participant / Tâche / Réussite sans aide, avec aide, échec ou non tentée / Durée / Étape du blocage / Aide donnée.
Utilisez des codes comme P01, P02 et P03. Conservez les réponses brutes sans identifiants.

Les consignes décrivent le résultat attendu sans donner la navigation à suivre. Les questions évaluent un élément à la fois et les échelles conservent les options positives, neutres et négatives. Séparez les tâches non essayées des tentatives lors du calcul du taux de réussite.

## 8. Exploitation du questionnaire dans le rapport

### Define et Measure

Décrivez les besoins et le contexte d’usage à partir des questions 1 à 3. Pour chaque tâche, indiquez le nombre de réussites sans aide sur le nombre de tentatives, le temps médian des réussites sans aide et la distribution des notes de facilité. Avec cinq répondants, présentez les effectifs, par exemple « 3 sur 5 ».

### Analyze, Improve et Control

Regroupez les obstacles par étape et vérifiez leur cause dans l’application. Par exemple, si une demande a été créée mais que l’utilisateur pense que l’envoi a échoué, vérifiez le retour affiché. Si le défaut est confirmé, corrigez-le et ajoutez un test automatisé qui vérifie la création de la demande et l’affichage de la confirmation. Rejouez le scénario sur le staging et comparez les résultats.

Conservez le formulaire, les résultats bruts sans identifiants, les observations, leur analyse et les actions retenues. Comparez les résultats avant/après sur des scénarios, des profils et des conditions aussi proches que possible. Avec un petit échantillon, présentez les effectifs et les blocages observés. Le questionnaire renseigne la qualité à l’utilisation et aide à choisir les critères produit. Les mesures du code, de la sécurité et de la livraison s’appuient sur les outils et les traces correspondants.

## 9. Sources

- Énoncé ISAMM, *Projet de fin de module DevOps & Qualité du Logiciel*, 3e INLOG, 2026-2027, sections II à XI.
- [Pew Research Center · Writing Survey Questions](https://www.pewresearch.org/writing-survey-questions/)
- [Government Analysis Function · Questionnaire design guidance](https://analysisfunction.civilservice.gov.uk/policy-store/questionnaire-design-guidance/)
- [GOV.UK · Using moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)
- [GOV.UK · Usability benchmarking](https://www.gov.uk/service-manual/measuring-success/usability-benchmarking-a-website-or-whole-service)
- [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html) · [ISO/IEC 25019:2023](https://www.iso.org/standard/78177.html) · [ISO/IEC 5055:2021](https://www.iso.org/standard/80623.html)
