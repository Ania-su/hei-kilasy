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

## Bilan C1 :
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