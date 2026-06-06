# Analyse des risques - Content Providers

## 1. DBContentProvider
*   **Nom complet** : `com.withsecure.example.sieve.provider.DBContentProvider` (Authority: `com.withsecure.example.sieve.provider.DBContentProvider`)
*   **État d'exportation** : `true` (Exporté)
*   **Protections en place** :
    *   **Niveau global** : Aucune protection (`Read Permission: null`, `Write Permission: null`).
    *   **Niveau spécifique (paths /Keys et /Keys/*)** : Protégé par les permissions personnalisées `com.withsecure.example.sieve.READ_KEYS` et `com.withsecure.example.sieve.WRITE_KEYS`.
*   **Risques identifiés** : **Critique**. Bien que les clés de chiffrement soient protégées par des permissions de chemin, le chemin `/Passwords` qui contient les mots de passe n'a pas de restriction spécifique et est hérité du niveau global non protégé (null). Une application malveillante peut exécuter des requêtes de type `content://com.withsecure.example.sieve.provider.DBContentProvider/Passwords` pour extraire tous les mots de passe enregistrés.
*   **Référence au code source** : `AndroidManifest.xml` et classe Java `DBContentProvider`.

## 2. FileBackupProvider
*   **Nom complet** : `com.withsecure.example.sieve.provider.FileBackupProvider` (Authority: `com.withsecure.example.sieve.provider.FileBackupProvider`)
*   **État d'exportation** : `true` (Exporté)
*   **Protections en place** : Aucune (`Read Permission: null`, `Write Permission: null`).
*   **Risques identifiés** : **Critique**. Ce fournisseur de contenu permet de sauvegarder ou de restaurer des fichiers de base de données. N'importe quelle application tierce installée sur l'appareil peut utiliser ce provider pour copier la base de données chiffrée ou la remplacer par une base de données malveillante.
*   **Référence au code source** : `AndroidManifest.xml` et classe Java `FileBackupProvider`.
