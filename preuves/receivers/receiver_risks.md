# Analyse des risques - Broadcast Receivers

## 1. ProfileInstallReceiver
*   **Nom complet** : `androidx.profileinstaller.ProfileInstallReceiver`
*   **État d'exportation** : `true` (Exporté)
*   **Protections en place** : Protégé par la permission système `android.permission.DUMP`.
*   **Risques identifiés** : **Faible**. Ce receiver fait partie de la bibliothèque Androidx ProfileInstaller. Bien qu'il soit exporté, il requiert la permission `android.permission.DUMP`, qui est une permission à niveau de protection élevé (`signatureOrSystem` ou `signature|privileged` selon la version d'Android). Ainsi, seules des applications système ou privilégiées peuvent lui envoyer des broadcasts.
*   **Référence au code source** : `AndroidManifest.xml` (déclaré automatiquement par la dépendance Androidx).
