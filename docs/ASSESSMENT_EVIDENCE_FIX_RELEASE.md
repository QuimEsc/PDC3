# Continuitat d'evidencies curriculars i guardia de tancament verificada per identificador

Esta actualitzacio es exclusivament de frontend i manté intactes Apps Script (v31), Firebase Rules, l'activador programat i el model matematic de consolidacio curricular. Substituix el candidat anterior rebutjat (`6e8e2cb`).

## Canvis inclosos

1. **Preservacio atomica de l'historial operatiu (`mergeTeacherDashboard`, `buildOperationalEvidence`, `commitOperationalEvidence`, `PdcApp`)**:
   - `mergeTeacherDashboard` passa a ser pura i no muta l'estat global.
   - `firebaseTeacherAction("teacher_dashboard")` construix i publica atomicament l'historial operatiu (`PDC3`, `RUBRIC` i `ARENA` ponderable) protegit per sequencia i ambit.
   - Les accions docents (incloent tancaments fallits o consultes de detall) conserven integres les evidencies de rubriques i d'Arena.

2. **Actualitzacio reactiva de rubriques (`subscribeTeacherData`, `refreshDashboard`)**:
   - `subscribeTeacherData` escolta el node `rubrics` amb un indicador de canvi pendent que reflectix altes, modificacions i eliminacions legitimes sense trencar la finestra de refresc ni generar bucles.

3. **Guardia de tancament estrictament vinculada per identificador (`isSubmissionResolvedForClosure`)**:
   - Exclou falsos bloquejos unicament quan l'intent `submissionId` concret te una resolucio acreditada en `events`, `academic/backendGrades`, `state.commands` (`teacher_review`), `academic/pendingAnswerManagement` (`RESOLVED`), una sobreescriptura docent posterior vinculada al mateix `submissionId`, o un intent posterior cronologicament valid sobre la mateixa activitat.
   - L'existencia d'una nota anterior mai oculta ni dona per resolt un intent posterior sense qualificar.

## Publicacio i retorn

- **Publicacio:** unicament actualitzar GitHub Pages des de la branca `release/assessment-evidence-fix-v2-20261210` (sense ancestria privada ni force push). No cal publicar Apps Script (v31) ni modificar Firebase Rules.
- **Manifest:** `release/assessment-evidence-fix.json` inclou el commit base public (`77d8f37d3b70dcbb9c445ac932456fc36a89dbd6`), el commit font (`6ccf1636d677f7acc2c1453abc90a22b13019955`), el patch `release/assessment-evidence-fix.patch` i les empremtes SHA-256 de tots els artefactes.
- **Retorn:** recuperar l'arbre de GitHub Pages (`77d8f37d3b70dcbb9c445ac932456fc36a89dbd6`), mantenint Apps Script v31 i Firebase Rules sense canvis.
