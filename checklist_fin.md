# Checklist de fin d'audit – LAB 9 Drozer
**Application auditée** : Sieve (`com.withsecure.example.sieve`)  
**Date** : 06 juin 2026  
**Auditeur** : Noussair BN

---

## Conformité de l'audit

- [x] Toutes les étapes du lab ont été suivies
- [x] Tous les composants Android ont été analysés (Activities, Services, Receivers, Providers)
- [x] Le tableau de triage est complet (5 vulnérabilités documentées)
- [x] Les remédiations proposées sont spécifiques et applicables
- [x] Le mapping OWASP MASVS est correct

---

## Absence de données sensibles

- [x] Aucune donnée utilisateur réelle n'est présente dans le rapport
- [x] Aucun mot de passe ou clé n'est inclus dans le rapport
- [x] Les captures d'écran ne contiennent pas d'informations sensibles (émulateur uniquement)
- [x] Les chemins système complets ont été anonymisés si nécessaire
- [x] Les identifiants personnels ont été supprimés

---

## Qualité du rapport

- [x] Le rapport est bien structuré
- [x] Les vulnérabilités sont clairement expliquées avec preuves
- [x] Les recommandations sont précises et actionnables (code XML fourni)
- [x] La documentation est complète
- [x] Le format des livrables est conforme aux attentes (rapport_final.md, triage.csv, checklist_fin.md)

---

## Mapping OWASP MASVS / MASTG

| ID | Vulnérabilité (Sieve) | Référence MASVS | Description |
|----|----------------------|-----------------|-------------|
| V1 | FileBackupProvider exporté sans permission | MSTG-PLATFORM-1 | L'application n'expose que les composants nécessaires via intent-filters et permissions adéquates |
| V2 | DBContentProvider sans permission globale | MSTG-STORAGE-2 | Aucune donnée sensible ne doit être accessible sans protection adéquate |
| V3 | Activities exportées sans permission (PWList, FileSelectActivity) | MSTG-PLATFORM-1 | Seuls les composants nécessaires doivent être exportés |
| V4 | AuthService / CryptoService exportés sans validation | MSTG-PLATFORM-2 | Les entrées des sources externes doivent être validées ; les services sensibles ne doivent pas être accessibles sans permission |
| V5 | Permissions READ_KEYS / WRITE_KEYS de niveau normal | MSTG-AUTH-1 | Les mécanismes d'autorisation doivent reposer sur des permissions de niveau `signature` pour les données sensibles |

---

## Résumé des étapes réalisées

### Étape 1 – Configuration de l'environnement ✅
```powershell
adb version           # Android Debug Bridge version 1.0.41
adb devices           # emulator-5554   device
adb install drozer-agent.apk   # Success
adb install sieve.apk          # Success
adb forward tcp:31415 tcp:31415
```

### Étape 2 – Connexion Drozer ✅
```
drozer console connect
# Selecting 5c976076262516e2 (Google sdk_gphone16k_x86_64 17)
# drozer Console (v3.1.0)
dz> list   # → liste de tous les modules disponibles
```

### Étape 3 – Cartographie des composants ✅
```
dz> run app.package.list -f sieve
# → com.withsecure.example.sieve (Sieve)

dz> run app.package.info -a com.withsecure.example.sieve
# → Version 1.0, UID 10230, permissions READ_KEYS / WRITE_KEYS définies

dz> run app.activity.info -a com.withsecure.example.sieve
# → MainLoginActivity (null), FileSelectActivity (null), PWList (null)

dz> run app.service.info -a com.withsecure.example.sieve
# → AuthService (null), CryptoService (null)

dz> run app.broadcast.info -a com.withsecure.example.sieve
# → ProfileInstallReceiver (android.permission.DUMP)

dz> run app.provider.info -a com.withsecure.example.sieve
# → DBContentProvider (Read/Write: null, /Keys protégé partiellement)
# → FileBackupProvider (Read/Write: null)
```

### Étapes 4-5 – Vérification des protections & Analyse des risques ✅
- Content Providers sans permission globale → risque critique de fuite de données
- Activities exportées sans restriction → contournement d'authentification possible
- Services sans permission ni validation → exécution arbitraire de fonctions sensibles
- Permissions personnalisées en niveau normal → protection partielle contournable

---

## Livrables rendus

| Fichier | Statut | Description |
|---------|--------|-------------|
| `rapport_final.md` | ✅ Complété | Rapport d'audit complet avec preuves et remédiations |
| `triage.csv` | ✅ Complété | Tableau de priorisation des 5 vulnérabilités |
| `checklist_fin.md` | ✅ Complété | Checklist + mapping OWASP MASVS |
| `preuves/` | ✅ Complété | Dossier de preuves organisé (activités, services, receivers, providers, manifest) |
| `Screenshot 2026-06-06 170001.png` | ✅ Preuve | Installation ADB + APKs |
| `Screenshot 2026-06-06 173209.png` | ✅ Preuve | Connexion Drozer + port forwarding |
| `Screenshot 2026-06-06 174436.png` | ✅ Preuve | Cartographie package + activities |
| `Screenshot 2026-06-06 174456.png` | ✅ Preuve | Services + Receivers + Providers |
| `Screenshot 2026-06-06 175319.png` | ✅ Preuve | Liste modules Drozer + Embedded Server |
