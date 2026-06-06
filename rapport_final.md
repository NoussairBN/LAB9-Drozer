# Rapport d'audit de sécurité - Application Android

## Informations générales

| Champ | Valeur |
|-------|--------|
| **Application** | Sieve |
| **Package** | com.withsecure.example.sieve |
| **Version** | 1.0 |
| **Date d'audit** | 06 juin 2026 |
| **Auditeur** | Noussair BN |
| **Environnement** | Émulateur Android – Google sdk_gphone16k_x86_64 API 17 |
| **Outil principal** | Drozer Console v3.1.0 |
| **ADB** | Android Debug Bridge v1.0.41 |

---

## Résumé exécutif

L'audit de sécurité de l'application **Sieve** (`com.withsecure.example.sieve`) a été réalisé dans un cadre défensif et contrôlé sur émulateur Android. Sieve est une application de gestion de mots de passe intentionnellement vulnérable, utilisée à des fins pédagogiques.

L'analyse de la surface d'attaque via Drozer a mis en évidence **5 vulnérabilités significatives**, dont **2 de niveau critique**. Les principales failles identifiées sont :

1. **Deux Content Providers exportés sans aucune permission de lecture/écriture** (`DBContentProvider` et `FileBackupProvider`), exposant potentiellement les données sensibles (mots de passe, clés) à toute application installée sur l'appareil.
2. **Trois activités exportées sans restriction de permission** (`MainLoginActivity`, `FileSelectActivity`, `PWList`), permettant un contournement potentiel de l'authentification.
3. **Deux services exportés sans validation d'intent** (`AuthService`, `CryptoService`), permettant un déclenchement arbitraire de fonctionnalités sensibles.

Ces vulnérabilités sont directement exploitables par une application malveillante tierce installée sur le même appareil, sans nécessiter de privilèges particuliers.

---

## Méthodologie

L'audit a suivi une approche d'analyse défensive en 5 étapes :

1. **Préparation de l'environnement** : Installation de l'agent Drozer et de l'application cible sur l'émulateur, configuration du port forwarding (`tcp:31415`).
2. **Connexion et validation** : Établissement du canal de communication Drozer entre l'hôte Windows et l'émulateur Android.
3. **Cartographie des composants** : Identification exhaustive des composants Android exposés (Activities, Services, Broadcast Receivers, Content Providers) via les modules `app.package.info`, `app.activity.info`, `app.service.info`, `app.broadcast.info`, `app.provider.info`.
4. **Vérification des protections** : Analyse des permissions déclarées, des intent-filters et des flags d'export via `app.package.manifest` et `scanner.provider.finduris`.
5. **Analyse des risques et triage** : Évaluation de la sévérité, de l'impact et proposition de remédiations alignées sur l'OWASP MASVS.

---

## Environnement technique

```
ADB version       : 1.0.41 (build 37.0.0-14910828)
Plateforme hôte   : Windows 10.0.26200
Émulateur         : Google sdk_gphone16k_x86_64 (API 17)
ID appareil       : 5c976076262516e2
Port forwarding   : emulator-5554 tcp:31415 → tcp:31415
Drozer Console    : v3.1.0
```

---

## Cartographie des composants exposés

### Informations sur le package

```
Package           : com.withsecure.example.sieve
Application Label : Sieve
Process Name      : com.withsecure.example.sieve
Version           : 1.0
Data Directory    : /data/user/0/com.withsecure.example.sieve
UID               : 10230
GID               : [3003]
Shared Libraries  : [/system/framework/android.test.base.jar]
```

### Permissions utilisées (Uses Permissions)
- `android.permission.POST_NOTIFICATIONS`
- `com.withsecure.example.sieve.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`
- `android.permission.ACCESS_LOCAL_NETWORK`
- `android.permission.INTERNET`

### Permissions définies (Defines Permissions)
- `com.withsecure.example.sieve.READ_KEYS`
- `com.withsecure.example.sieve.WRITE_KEYS`
- `com.withsecure.example.sieve.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`

### Tableau récapitulatif des composants

| Type | Nom complet | Exporté | Permission requise |
|------|-------------|---------|-------------------|
| Activity | `MainLoginActivity` | Oui | **Aucune** |
| Activity | `FileSelectActivity` | Oui | **Aucune** |
| Activity | `PWList` | Oui | **Aucune** |
| Service | `AuthService` | Oui | **Aucune** |
| Service | `CryptoService` | Oui | **Aucune** |
| Broadcast Receiver | `ProfileInstallReceiver` | Oui | `android.permission.DUMP` |
| Content Provider | `DBContentProvider` | Oui | **Aucune** (base) / READ_KEYS pour /Keys |
| Content Provider | `FileBackupProvider` | Oui | **Aucune** |

---

## Découvertes principales

### 🔴 V1 – CRITIQUE : Content Providers sans permission globale (DBContentProvider)

**Composant** : `com.withsecure.example.sieve.provider.DBContentProvider`

Le Content Provider principal est exporté sans permission de lecture ou d'écriture au niveau global. Bien que le chemin `/Keys` et `/Keys/*` soit protégé par les permissions `READ_KEYS` / `WRITE_KEYS`, le reste de la surface d'exposition (autres chemins) reste accessible sans restriction. `FileBackupProvider` est quant à lui totalement non protégé (Read/Write Permission : null).

**Preuves** (extrait Drozer) :
```
Authority: com.withsecure.example.sieve.provider.DBContentProvider
  Read Permission: null
  Write Permission: null
  Path: /Keys  → Read: READ_KEYS / Write: WRITE_KEYS
  Path: /Keys/* → Read: READ_KEYS / Write: WRITE_KEYS

Authority: com.withsecure.example.sieve.provider.FileBackupProvider
  Read Permission: null
  Write Permission: null
```

**Impact** : Accès non autorisé aux données de l'application (mots de passe, fichiers de sauvegarde) par toute application tierce.

---

### 🔴 V2 – ÉLEVÉE : Activités exportées sans protection

**Composants** :
- `com.withsecure.example.sieve.activity.MainLoginActivity` – Permission : null
- `com.withsecure.example.sieve.activity.FileSelectActivity` – Permission : null
- `com.withsecure.example.sieve.activity.PWList` – Permission : null

Les trois activités sont exportées sans aucune permission requise. Un attaquant peut lancer directement `PWList` (liste des mots de passe) ou `FileSelectActivity` sans passer par l'écran de login.

**Impact** : Contournement de l'authentification, accès direct à la liste des mots de passe stockés.

---

### 🟠 V3 – ÉLEVÉE : Services exportés sans validation

**Composants** :
- `com.withsecure.example.sieve.service.AuthService` – Permission : null
- `com.withsecure.example.sieve.service.CryptoService` – Permission : null

Les deux services critiques (authentification et cryptographie) sont accessibles sans restriction. N'importe quelle application peut les démarrer ou y lier des composants.

**Impact** : Exécution de fonctions cryptographiques ou d'authentification depuis une application tierce non autorisée.

---

### 🟡 V4 – FAIBLE : Broadcast Receiver avec permission système

**Composant** : `androidx.profileinstaller.ProfileInstallReceiver`  
**Permission** : `android.permission.DUMP`

Ce receiver est protégé par une permission de niveau système. Le risque est limité car `android.permission.DUMP` est une permission de niveau `signature|privileged`.

**Impact** : Risque faible – seules les applications système peuvent déclencher ce receiver.

---

### 🟠 V5 – MOYENNE : Permissions déclarées de niveau `normal` (non `signature`)

Les permissions personnalisées `READ_KEYS` et `WRITE_KEYS` sont définies mais leur `protectionLevel` n'est pas spécifié à `signature`. Par défaut, le niveau est `normal`, ce qui signifie que n'importe quelle application peut les déclarer et obtenir l'accès aux chemins `/Keys`.

**Impact** : Toute application tierce peut demander et obtenir les permissions `READ_KEYS`/`WRITE_KEYS`, contournant la protection partielle mise en place.

---

## Recommandations prioritaires

### 1. Désactiver l'export des Content Providers ou ajouter des permissions fortes

```xml
<!-- FileBackupProvider : désactiver l'export -->
<provider
    android:name=".provider.FileBackupProvider"
    android:exported="false" />

<!-- DBContentProvider : ajouter permission globale signature -->
<provider
    android:name=".provider.DBContentProvider"
    android:exported="true"
    android:readPermission="com.withsecure.example.sieve.READ_DATA"
    android:writePermission="com.withsecure.example.sieve.WRITE_DATA" />
```

### 2. Désactiver l'export des activités sensibles

```xml
<!-- Seule MainLoginActivity doit rester exportée -->
<activity android:name=".activity.MainLoginActivity" android:exported="true" />
<activity android:name=".activity.PWList" android:exported="false" />
<activity android:name=".activity.FileSelectActivity" android:exported="false" />
```

### 3. Restreindre les services

```xml
<service android:name=".service.AuthService" android:exported="false" />
<service android:name=".service.CryptoService" android:exported="false" />
```

### 4. Passer les permissions personnalisées en `signature`

```xml
<permission
    android:name="com.withsecure.example.sieve.READ_KEYS"
    android:protectionLevel="signature" />
<permission
    android:name="com.withsecure.example.sieve.WRITE_KEYS"
    android:protectionLevel="signature" />
```

### 5. Implémenter une validation d'intent dans les services

```java
@Override
public int onStartCommand(Intent intent, int flags, int startId) {
    if (intent == null || !isValidIntent(intent)) {
        stopSelf();
        return START_NOT_STICKY;
    }
    // ...
}
```

---

## Annexes

### Annexe A : Tableau de triage complet

Voir le fichier `triage.csv` joint.

### Annexe B : Captures d'écran des preuves

- `Screenshot 2026-06-06 170001.png` – Installation ADB, drozer-agent.apk et sieve.apk
- `Screenshot 2026-06-06 173209.png` – Connexion Drozer Console (v3.1.0), port forwarding tcp:31415
- `Screenshot 2026-06-06 174436.png` – Cartographie : package info, activities exportées
- `Screenshot 2026-06-06 174456.png` – Services, Broadcast Receivers, Content Providers et leurs permissions
- `Screenshot 2026-06-06 175319.png` – Liste des modules Drozer disponibles + Embedded Server actif

### Annexe C : Mapping OWASP MASVS

Voir le fichier `checklist_fin.md` pour le mapping complet.

---

*Rapport généré dans le cadre du LAB 9 – Analyse de surface d'attaque Android avec Drozer.*  
*Audit réalisé dans un environnement contrôlé (émulateur) sur application intentionnellement vulnérable.*
