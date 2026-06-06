# Analyse des risques - Activities

## 1. MainLoginActivity
*   **Nom complet** : `com.withsecure.example.sieve.activity.MainLoginActivity`
*   **État d'exportation** : `true` (Exportée)
*   **Protections en place** : Aucune (`Permission: null`).
*   **Risques identifiés** : Faible/Normal. C'est l'activité d'accueil principale (Launcher) permettant d'entrer dans l'application. Elle doit nécessairement être exportée pour que l'utilisateur puisse lancer l'application.
*   **Référence au code source** : `AndroidManifest.xml` (définit l'intent-filter `MAIN` / `LAUNCHER`).

## 2. FileSelectActivity
*   **Nom complet** : `com.withsecure.example.sieve.activity.FileSelectActivity`
*   **État d'exportation** : `true` (Exportée)
*   **Protections en place** : Aucune (`Permission: null`).
*   **Risques identifiés** : **Élevé**. Une application tierce malveillante peut lancer directement cette activité pour accéder à l'interface de sélection de fichiers de mots de passe, contournant ainsi le login de `MainLoginActivity`.
*   **Référence au code source** : `AndroidManifest.xml` (attribut `android:exported="true"`).

## 3. PWList
*   **Nom complet** : `com.withsecure.example.sieve.activity.PWList`
*   **État d'exportation** : `true` (Exportée)
*   **Protections en place** : Aucune (`Permission: null`).
*   **Risques identifiés** : **Critique**. Cette activité affiche la liste des mots de passe. N'importe quelle application malveillante peut exécuter la commande `am start -n com.withsecure.example.sieve/.activity.PWList` pour ouvrir directement l'écran contenant les mots de passe de l'utilisateur sans s'authentifier.
*   **Référence au code source** : `AndroidManifest.xml` (attribut `android:exported="true"`).
