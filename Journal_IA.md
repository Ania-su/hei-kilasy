# Journal IA — Kilasy

Outil utilisé : GitHub Copilot, dans IntelliJ IDEA

## Changement C1 : Pénalité de retard

### Échange 1 — 17:47 25/11
Demande :

    Propose une méthode penalizedGrade(raw, max, deadline, submittedDay) 
    en BigDecimal, arrondi à 1 décimale HALF_UP, qui retourne la note finale sur 20, 
    sans nouvelle classe et sans corriger les codes

Proposition :

    une méthode qui compte les jours de retard avec ChronoUnit.DAYS.between 
    (0 si rendu à l'heure), calcule la pénalité avec 
    BigDecimal.valueOf(Math.min(lateDays, 5), 1) 
    (donc 0,1 par jour, plafonné à 0,5), puis raw × 20 × (1 − pénalité) ÷ max
    Elle lève une exception si max <= 0
Décision : `gardé, en mettant les méthodes en private et pas juste static`

Pourquoi :

    le calcul est correct, 
    le plafond de 50 % passe par Math.min(lateDays, 5), 
    et la note ne peut pas être négative (pénalité ≤ 0,5 et points validés entre 0 et le barème)

Vérification :

    recalcul à la main sur 16/20 : 
        0 jour → 16, 
        1 jour → 14,4, 
        3 jours → 11,2, 
        8 jours → 8
    Les 4 cas de l'énoncé sont bons.

### Échange 2 — 10:03 26/11
Demande :

    Utilise penalizedGrade dans SubmissionController, 
    GradeReport et CsvExport, pour que correction, 
    relevé et export donnent la même note. 
    La méthode est déjà recopiée dans les 3 classes
    Pas de nouvelle classe, ne touche à rien d'autre, 
    montre les changements fichier par fichier

Proposition : 
- `GradeReport` : le calcul de la note est remplacé par un appel à `penalizedGrade`.
- `CsvExport` : le calcul en `double` avec `Math.floor` est remplacé par `penalizedGrade`, la
  virgule décimale est conservée.
- `SubmissionController` : `get()` et `grade()` utilisent `penalizedGrade`. Dans `grade()`,
  `deadline` et `submittedAt` sont calculés avant la note, donc l'email et le JSON affichent la
  même note pénalisée.

Décision : `gardé avec une correction`

Pourquoi :

    Dans get(), rawPoints était passé en BigDecimal, ce qui aurait changé le JSON
    (16.00 au lieu de 16.0). J'ai comparé avec le code d'origine, 
    où c'était un double, et j'ai remis raw.doubleValue() 
    pour ne pas changer le format de l'API

Vérification :

    git diff relu en entier : pas de nouvelle classe, rien d'autre modifié,
    Math.floor supprimé. 

    relevé (Tri à bulles) : Alice 16.0, Bob 14.4, Clara 11.2, David 8.0 ;
    export CSV : 16,0 / 14,4 / 11,2 / 8,0, identique au relevé ;
    Emma (SQL, 27,5/40) : 13,8 dans le relevé et dans le CSV, alors que l'ancien
    Math.floor aurait donné 13,7

    Correction (GET /submissions/1 à 4) : 16.0 / 14.4 / 11.2 / 8.0,
    rawPoints toujours à 16.0 (format du JSON inchangé).

    Correction avec email (PUT /submissions/7/grade, 8 points sur 10, 1 jour de retard) :
    grade = 14.4 dans la réponse, et l'email reçu dans Mailpit affiche 14.4/20.
    Pour une même soumission en retard, la correction, le relevé et l'export donnent la même note

### Bilan C1 :
- Fichiers modifiés
  - `SubmissionController.java` : `get()` et `grade()` utilisent la note pénalisée
  - `GradeReport.java` :  le relevé utilise la note pénalisée
  - `CsvExport.java` : l'export utilise la note pénalisée, plus de Math.floor

- Ce que l'IA a bien fait : méthode penalizedGrade correcte, remplacements limités au calcul
- Ce que j'ai corrigé : méthodes en private static, et rawPoints remis en double dans get()
- Ce que j'ai vérifié moi-même : calcul à la main, git diff, relevé, CSV, correction et email

## Changement C2 : Notification par SMS

### Échange 1 — 13:57 26/11

Demande :

    Nouvelle instruction : Avant, quand un enseignant note une soumission, 
    l'étudiant reçoit un email. Il faut maintenant qu'il reçoive aussi un SMS simulé, 
    un simple message dans les logs comme ceci : 
    « [SMS] <numéro> : Votre note pour « <exercice> » est disponible : 14,4/20. »
    Si le SMS échoue, la note doit rester publiée et l'API doit répondre normalement : 
    le problème doit juste apparaître dans les logs. Si l'étudiant n'a pas de numéro, 
    on n'envoie rien.
    Ne pas réorganiser le code, modifie seulement les fichiers existants, sans
    toucher au reste.

Proposition :

    un try/catch avec le System.out.println du SMS directement dans grade()

Décision : `refusé`

Pourquoi : 

    critères 1 et 2 remplis, mais pas le 3 : 
    changer de fournisseur obligerait à modifier la méthode de notation.

Vérification : 
    
    relecture du code et des critères demandés.

### Échange 2 — 14:03 26/11

Demande :

    Voici les 3 critères à compléter:
        - L'étudiant reçoit l'email, comme avant, et le SMS simulé.
        - Si l'envoi du SMS échoue, la note reste publiée.
        - Changer de fournisseur SMS plus tard ne doit pas obliger à modifier le code de la notation.
    Le 3e critère n'est pas rempli.
    Propose une interface SmsSender avec une méthode send() qui affiche le message dans les logs. 
    Dans SubmissionController.grade(), appelle SmsSender.send() après l'envoi de l'email.

Proposition : 

    une interface SmsSender avec la méthode send(), une implémentation LoggingSmsSender
    qui fait le System.out.println, injectée dans SubmissionController, et un
    try/catch dans grade() autour de l'appel pour gérer l'échec de l'envoi ; sans numéro,
    rien n'est envoyé.

Décision : `gardé`

Pourquoi : 

    critères 1 et 2 remplis, et le 3 est maintenant respecté : 
    le fournisseur SMS peut être changé sans toucher à la notation.

Limite :

    L'interface SmsSender et LoggingSmsSender sont dans SubmissionController.java, car le
    module interdit de réorganiser le code donc pas de nouveaux fichiers. 
    Ce fichier cumule donc plusieurs responsabilités, ce qui le rend plus difficile
    à maintenir, même s'il fonctionne.

Vérification : 

    relecture du code et des critères demandés + test :
        - Cas normal : PUT /submissions/2/grade (16 points, 1 jour de retard) : la console affiche
        « [SMS] +261 34 00 000 02 : Votre note pour « Tri à bulles » est disponible : 14,4/20. » 
        et l'email est dans Mailpit.

        - Panne simulée avec [
            curl -i -X PUT http://localhost:8080/submissions/5/grade \
                -H "Content-Type: application/json" \ 
                -d '{"points": 15, "feedback": "panne"}'
        ]: j'ai remplacé le bloc de le corps de LoggingSmsSender.send() par une RuntimeException.
        Le message reçu : [SMS] Échec de l'envoi à +261 34 00 000 06 : Panne de SMS simulée
        Ce que la note est devenue : {
            ...
            "feedback":"panne",
            "late":false,
            "grade":15.0,
            ...
        }
        La note reste donc publiée malgré la panne du SMS.

### Bilan C2 :
- Fichiers modifiés :
    - `SubmissionController.java` : grade() envoie un SMS simulé après l'email via l'interface SmsSender 
  (implémentation LoggingSmsSender), avec try/catch pour l'échec de l'envoi
- Ce que l'IA a bien fait : l'interface SmsSender avec l'implémentation LoggingSmsSender,
  et le try/catch dans grade()
- Ce que j'ai corrigé : la première version mettait l'envoi directement dans grade() et ne
  respectait pas le critère 3. J'ai demandé à l'IA d'ajouter une interface pour séparer.

## Changement C3 : Exercices minutés

### Échange 1 — 17:38 26/11
Demande :

    Certains exercices deviennent minutés : l'enseignant fixe une durée en minutes, en plus ou à
    la place de l'échéance. Dans schema.sql, rends la colonne deadline de exercise optionnelle,
    ajoute une colonne duration_minutes (entier, optionnelle) à exercise, et crée une table
    exercise_start (exercise_id, student_id, started_at) avec une contrainte d'unicité sur le
    couple exercise_id / student_id.
    Dans Exercise, ajoute un champ durationMinutes. Dans ExerciseController : la création accepte
    durationMinutes (strictement positif) et exige au moins la durée ou l'échéance ; la liste et
    le détail renvoient la durée et acceptent une échéance nulle sans planter.
    Ne réorganise pas le code, modifie seulement les fichiers existants.

Proposition :

    schema.sql : deadline optionnelle, colonne duration_minutes, table exercise_start
    (unique par exercice et étudiant). Exercise : champ durationMinutes. ExerciseController :
    création avec durée ou échéance (au moins l'une des deux), durée validée (entier > 0),
    liste et détail qui acceptent une échéance nulle. Copilot a aussi réécrit la validation
    de l'échéance dans create() (messages d'erreur, exception attrapée), ce que je n'avais
    pas demandé.

Décision : `gardé`

Pourquoi :

    les tests de création passent (durée seule, durée + échéance, échéance seule, refus si
    aucune des deux, durées invalides, échéance passée ou mal formatée). Je n'ai pas relu le
    code ligne par ligne : j'ai validé le comportement par les tests.

Vérification :

    POST /exercises dans 6 cas (201 pour les cas valides, 400 pour les autres) et
    GET /exercises : l'échéance nulle ne fait pas planter la liste.

### Échange 2 — 17:47 26/11
Demande :

    Ajoute POST /exercises/{id}/start. Le corps contient studentId, comme pour la soumission.
    Il enregistre l'heure de démarrage dans exercise_start. Si l'exercice n'existe pas ou si
    l'étudiant n'existe pas, 404. Si l'exercice n'a pas de durée, 400 avec un message explicite.
    Si l'étudiant a déjà démarré cet exercice, ne relance pas le décompte : renvoie le démarrage
    existant. La réponse contient startedAt, durationMinutes et l'heure de fin.
    Ne réorganise pas le code, modifie seulement les fichiers existants, et montre-moi les
    changements.

Proposition :

    un endpoint start dans ExerciseController qui enregistre l'heure de démarrage, renvoie
    startedAt, durationMinutes et endsAt, et ne relance pas le décompte au deuxième appel.

Décision : `gardé avec une correction`

Pourquoi :

    Dans mes tests, un étudiant inexistant sur un exercice sans durée renvoyait 400 au lieu
    de 404, parce que la vérification de la durée passait avant celle de l'étudiant.
    J'ai inversé les deux blocs dans ExerciseController : le 404 « Étudiant introuvable »
    est maintenant testé avant le 400 « Cet exercice n'a pas de durée ».

Vérification :

    start normal (200), redémarrage (même startedAt), autre étudiant (son propre décompte),
    exercice sans durée (400), exercice inconnu (404), étudiant inconnu (404, y compris sur
    un exercice sans durée après la correction), studentId manquant (400).

### Échange 3 — 18:36 26/11
Demande :

    Une échéance peut maintenant être nulle (exercice minuté sans échéance). Dans
    SubmissionController (submit, get et grade), GradeReport et CsvExport, le code lit la
    deadline sans vérifier qu'elle existe. Fais en sorte que rien ne plante quand elle est
    nulle : la soumission n'est alors jamais en retard, et penalizedGrade n'applique aucune
    pénalité. Pour les exercices avec échéance, le comportement doit rester strictement
    identique à avant, y compris la pénalité de retard. Dans le CSV, laisse la colonne
    echeance vide quand il n'y en a pas.
    Ne réorganise pas le code, modifie seulement les fichiers existants, ne change rien d'autre,
    et montre-moi les changements fichier par fichier.

Proposition :

    SubmissionController (submit, get, grade), GradeReport, CsvExport : lecture de la
    deadline qui accepte null, pas de retard ni de pénalité sans échéance, colonne echeance
    vide dans le CSV.

Décision : `gardé`

Pourquoi :

    pour les exercices avec échéance, les notes de C1 sont inchangées dans mes tests, et il
    n'y a plus de plantage sur l'exercice sans échéance.

Vérification :

    soumission 2 de Bob toujours à 14.4, CSV identique pour les exercices existants, noter
    une soumission de l'exercice minuté sans échéance : 200, note sans pénalité (15.0),
    CSV avec l'échéance vide pour cet exercice.

### Échange 4 — 18:53 26/11 : refus à la soumission après la durée
Demande :

    Dans submit(), pour un exercice qui a une durée : si l'étudiant n'a pas démarré l'exercice
    (pas de ligne dans exercise_start), refuse avec le code 422 et un message explicite. Si
    l'heure actuelle dépasse le départ plus la durée, refuse aussi avec 422 et un message clair
    qui indique que le temps est écoulé. Dans les deux cas, rien ne doit être enregistré.
    Pour un exercice sans durée, le comportement doit rester exactement le même qu'avant.
    Ne réorganise pas le code, modifie seulement les fichiers existants, et montre-moi les
    changements.

Proposition :

    dans submit(), pour un exercice minuté : 422 si l'étudiant n'a pas démarré, 422 si le
    temps est écoulé, avant tout enregistrement.

Décision : `gardé`

Pourquoi :

    les deux refus donnent le bon code et un message explicite, et le refus n'enregistre rien.

Vérification :

    sans start : 422 « Vous devez démarrer l'exercice avant de soumettre » ; après 65 s sur
    un exercice d'une minute : 422 « Le temps imparti pour cet exercice est écoulé », et le
    relevé de l'étudiant montre toujours l'exercice « À RENDRE » ; dans le temps : 201.

### Échange 5 — 19:57 26/11
Demande :

    Dans le relevé de notes, pour chaque exercice minuté que l'étudiant a soumis, ajoute le temps
    utilisé : la durée entre son heure de démarrage (exercise_start) et sa soumission, en minutes
    arrondies à 1 décimale, dans un champ timeUsedMinutes. Pour un exercice sans durée, le champ
    n'apparaît pas et le relevé reste identique à avant.
    Ne réorganise pas le code, modifie seulement les fichiers existants, et montre-moi les
    changements.

Proposition :

    GradeReport joint exercise_start et ajoute timeUsedMinutes (arrondi à 1 décimale) pour
    les exercices minutés soumis.

Décision : `gardé`

Pourquoi :

    le champ n'apparaît que sur les exercices minutés, et le relevé des autres est inchangé.

Vérification :

    soumission 20 secondes après le démarrage : timeUsedMinutes = 0.3 ; relevé d'Emma
    (aucun exercice minuté) identique à avant.

### Test des critères combinés
Exercice avec durée et échéance : j'ai passé son échéance dans le passé en base, puis
soumis et noté 20 points : late true et note 10.0, donc la pénalité de C1 (plafond −50 %)
s'applique toujours par rapport à l'échéance.

Les vérifications curl et résultats ci-dessus sont ceux que je rapporte avoir effectués ;
ils n'ont pas été réexécutés lors de cette revue.

### Bilan C3
- Fichiers modifiés :
    - `schema.sql` : échéance optionnelle, durée, table exercise_start
    - `Exercise.java` : champ durationMinutes
    - `ExerciseController.java` : création avec durée, liste et détail, endpoint start
    - `SubmissionController.java` : refus 422, échéance nulle dans submit, get et grade
    - `GradeReport.java` : échéance nulle, timeUsedMinutes
    - `CsvExport.java` : échéance nulle, colonne echeance vide
- Ce que l'IA a bien fait : le schéma, la validation de la durée, le refus en 422 et le
  calcul du temps utilisé.
- Ce que j'ai corrigé : j'ai repéré le cas où un étudiant inconnu qui démarre un exercice
  sans durée pouvait recevoir 400 au lieu de 404, puis j'ai placé la vérification de
  l'existence de l'étudiant avant celle de la durée dans `start()`.
- Ce que j'ai vérifié moi-même : par des tests curl (création, start, 422 avant et après la
  durée, rien d'enregistré après un refus, relevé, CSV, durée + échéance avec pénalité,
  non-régression de C1 et C2), selon les résultats rapportés plus haut. Je n'ai pas relu le
  code ligne par ligne : j'ai d'abord validé le comportement par les tests, ce qui a laissé
  passer un bug que seul un test a révélé.
