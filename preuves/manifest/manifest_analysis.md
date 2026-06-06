# Analyse du Manifeste Android (AndroidManifest.xml)

## 1. Permissions Déclarées (Uses Permissions)
*   `android.permission.POST_NOTIFICATIONS` : Utilisée pour afficher des notifications (standard sur API récentes).
*   `android.permission.INTERNET` : Permet l'accès réseau.
*   `android.permission.ACCESS_LOCAL_NETWORK` : Permet l'accès au réseau local.

## 2. Permissions Définies (Defines Permissions)
L'application définit les permissions suivantes pour restreindre l'accès à ses clés :
*   `com.withsecure.example.sieve.READ_KEYS`
*   `com.withsecure.example.sieve.WRITE_KEYS`

**Vulnérabilité identifiée** : Ces permissions n'ont pas d'attribut `android:protectionLevel` spécifié. Par conséquent, elles utilisent le niveau de protection par défaut (`normal`). N'importe quelle application tierce peut les déclarer dans son propre manifeste pour les obtenir automatiquement au moment de l'installation, rendant la restriction sur le chemin `/Keys` inefficace.

## 3. Configuration Globale
*   `android:allowBackup="true"` : Permet de sauvegarder les données de l'application via adb backup, ce qui peut conduire à l'extraction de la base de données.
*   `android:debuggable="true"` : L'application est marquée comme déboguable. Cela permet d'attacher un débogueur Java (jdb), d'inspecter la mémoire d'exécution en temps réel et de modifier les variables d'état (par exemple pour forcer l'authentification à réussir).

## 4. Synthèse de la surface d'attaque
L'analyse du manifeste confirme une exposition excessive et non contrôlée :
*   Activités sensibles exportées inutilement.
*   Services critiques n'imposant aucune restriction de permission.
*   Content Providers totalement ouverts à la racine de l'autorité.
