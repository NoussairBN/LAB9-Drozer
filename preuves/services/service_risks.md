# Analyse des risques - Services

## 1. AuthService
*   **Nom complet** : `com.withsecure.example.sieve.service.AuthService`
*   **État d'exportation** : `true` (Exporté)
*   **Protections en place** : Aucune (`Permission: null`).
*   **Risques identifiés** : **Élevé**. Ce service gère les opérations d'authentification de l'application. Son exposition sans permission permet à une application tierce de démarrer ou de se lier au service pour interagir avec les mécanismes d'authentification.
*   **Référence au code source** : `AndroidManifest.xml` (attribut `android:exported="true"`).

## 2. CryptoService
*   **Nom complet** : `com.withsecure.example.sieve.service.CryptoService`
*   **État d'exportation** : `true` (Exporté)
*   **Protections en place** : Aucune (`Permission: null`).
*   **Risques identifiés** : **Élevé**. Ce service est responsable des opérations cryptographiques (chiffrement/déchiffrement). Une application malveillante pourrait se connecter à ce service pour déchiffrer des données sensibles ou manipuler les clés de chiffrement.
*   **Référence au code source** : `AndroidManifest.xml` (attribut `android:exported="true"`).
