# Rapport de Laboratoire — Accès Root Android & Vérification d'Intégrité

---

## Phase 1 — Obtention des Privilèges Root sur l'AVD

### Séquence de commandes

```bash
emulator -avd Pixel_6 -writable-system
adb root
adb remount
adb reboot
adb root
adb remount
```

### Sorties obtenues

```
adb shell id
→ uid=0(root) gid=0(root) groups=0(root)... context=u:r:su:s0

adb shell getprop ro.boot.verifiedbootstate
→ orange

adb shell "su -c id"
→ su: invalid uid/gid '-c'  (comportement normal sur image Google APIs)
```

### Analyse des résultats

- L'identifiant `uid=0(root)` confirme que l'escalade de privilèges a fonctionné
- La valeur `orange` pour verifiedbootstate signifie que la vérification d'intégrité est désactivée et que la partition système accepte des modifications
- L'absence de `su -c` est un comportement attendu sur ce type d'émulateur
- Trace d'activité conservée : fichier `logcat_root_check.txt` (68 788 octets, 25/04/2026 11:03)

---

## Phase 2 — Fiche de Périmètre du Test

Sans délimitation claire du périmètre, aucun audit ne peut être considéré comme fiable. Ce document encadre formellement les manipulations réalisées.

| Champ | Valeur |
|---|---|
| Application testée | OWASP UnCrackable1 |
| Environnement | AVD Pixel_6, API 37 |
| But du test | Comprendre le rooting et ses effets sur la sécurité |
| Données utilisées | Entièrement fictives |
| Réseau | Environnement de test isolé |

---

## Phase 3 — Préparation de l'Environnement Virtuel

- Émulateur utilisé : Pixel_6, API 37 (Google APIs PS16K x86_64)
- Démarré avec l'option `-writable-system` depuis PowerShell
- Aucun compte personnel associé à l'appareil
- Confirmation de connexion : `adb devices` → `emulator-5554 device`

---

## Phase 4 — Déploiement de l'Application Cible

```bash
adb install -t app\build\intermediates\apk\debug\app-debug.apk
# → Success

adb shell monkey -p owasp.mstg.uncrackable1 -c android.intent.category.LAUNCHER 1
# → Events injected: 1
```

Application déployée et démarrée avec succès : OWASP UnCrackable1, référence pédagogique du guide MSTG.

---

## Phase 5 — Trois Scénarios de Test Reproductibles

| # | Manipulation | Entrée | Résultat constaté |
|---|---|---|---|
| 1 | Ouverture de l'app | — | Affichage de l'écran principal avec le champ "Enter the Secret String" |
| 2 | Saisie d'une valeur puis VERIFY | `1234` | Boîte de dialogue : "Nope... That's not it. Try again." |
| 3 | Fermeture de la boîte | Appui OK | Retour à l'écran principal |

---

## Phase 6 — Fondamentaux de la Sécurité Android

Source : https://source.android.com/docs/security

- **Isolation des processus** : chaque application tourne dans un environnement cloisonné avec un identifiant unique (UID), l'empêchant d'interagir avec les données des autres applications.
- **Système de permissions** : l'accès aux ressources sensibles (localisation, caméra, contacts) est subordonné à une autorisation explicite de l'utilisateur.
- **Protection des partitions système** : les partitions critiques sont montées en lecture seule et font l'objet d'une vérification cryptographique au démarrage.

---

## Phase 7 — Démarrage Vérifié (Verified Boot)

Source : https://source.android.com/docs/security/features/verifiedboot

**Objectif** : s'assurer que le logiciel exécuté au démarrage est exactement celui validé par le fabricant, exempt de toute altération.

**Chaîne de confiance** : chaque composant (bootloader → noyau → système) authentifie le suivant avant de lui transmettre le contrôle. Une rupture dans cette chaîne bloque le processus.

**Enjeu critique** : un bootloader compromis neutralise toutes les protections en aval — il constitue le premier verrou de sécurité du système.

### Vérification sur l'AVD

```bash
adb shell getprop ro.boot.verifiedbootstate
→ orange
```

L'état `orange` indique un système modifié mais opérationnel, ce qui est attendu sur un AVD rooté.

---

## Phase 8 — AVB (Android Verified Boot 2.0)

Source : https://source.android.com/docs/security/features/verifiedboot/avb

AVB apporte une vérification cryptographique indépendante de chaque partition au démarrage. La protection anti-rollback interdit tout retour vers une version antérieure du système susceptible de contenir des vulnérabilités déjà corrigées.

### Propriétés relevées

```bash
adb shell getprop ro.boot.veritymode           → enforcing
adb shell getprop ro.boot.vbmeta.device_state  → (vide — non applicable sur émulateur)
adb shell getprop ro.boot.flash.locked         → (vide — non applicable sur émulateur)
adb shell getprop ro.debuggable                → 1 (image de débogage, normal sur AVD)
adb shell getprop ro.secure                    → 1 (mode sécurisé activé)
```

---

## Phase 9 — Qu'est-ce que le Rooting ?

1. Obtenir le root, c'est acquérir les droits super-utilisateur (uid=0) sur Android, l'équivalent du compte administrateur sous Linux.
2. Cette opération contourne les protections natives du système et invalide la chaîne de confiance du Verified Boot.
3. Dans un cadre de laboratoire, cela permet d'observer des artefacts système normalement inaccessibles et d'analyser le comportement sécuritaire des applications.
4. L'opération reste risquée : elle exige un environnement strictement isolé, une traçabilité rigoureuse et une remise à zéro systématique après chaque session.

---

## Phase 10 — Utilité du Lab (usage exclusivement non opérationnel)

Dans un environnement autorisé uniquement, l'accès privilégié permet de :

- Consulter des fichiers normalement protégés (`/data`, SharedPreferences, bases SQLite)
- Analyser le comportement runtime de l'application à bas niveau (traces système, appels natifs)
- Évaluer la robustesse du stockage face à un attaquant disposant de privilèges élevés

---

## Récapitulatif des Commandes Essentielles

```bash
# Démarrer l'AVD en mode écriture
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd Pixel_6 -writable-system

# Élévation de privilèges
adb root
adb remount

# Vérifications
adb shell id                                    # uid=0(root)
adb shell getprop ro.boot.verifiedbootstate     # orange

# Journalisation
adb logcat -d | Select-Object -Last 200 | Out-File logcat_root_check.txt
```

---

## Phase 11 — Matrice des Risques

| # | Risque | Description |
|---|---|---|
| 1 | Biais d'analyse | Un environnement rooté peut fausser l'évaluation de la sécurité réelle d'une application. |
| 2 | Surface d'attaque élargie | Si l'appareil quitte le contexte du lab, il devient vulnérable à des menaces externes difficiles à maîtriser. |
| 3 | Exposition de données sensibles | La présence de données réelles sur un AVD rooté crée un risque de violation de confidentialité. |
| 4 | Instabilité de l'environnement | Un système rooté peut se montrer instable, rendant les tests non reproductibles. |
| 5 | Confusion comptes perso/test | L'utilisation d'un compte personnel sur l'AVD de test expose à une fuite d'informations. |
| 6 | Nettoyage insuffisant | Ne pas effacer l'AVD en fin de session laisse persister des données accessibles ultérieurement. |
| 7 | Réseau non cloisonné | L'absence d'isolation réseau peut provoquer des interactions non souhaitées avec des systèmes externes. |
| 8 | Traçabilité absente | Sans journalisation ni captures, il est impossible de reproduire ou d'auditer les tests. |

---

## Phase 12 — Mesures de Sécurité à Appliquer

| # | Mesure | Description |
|---|---|---|
| 1 | Isolation réseau | Utiliser un réseau dédié ou hors ligne pour éviter tout trafic non contrôlé. |
| 2 | Données fictives exclusivement | N'utiliser que des données inventées pour éliminer tout risque de fuite réelle. |
| 3 | AVD dédié aux tests | Réserver un émulateur uniquement aux analyses de sécurité, sans usage personnel. |
| 4 | Remise à zéro après chaque session | Supprimer toutes les données en fin de test pour ne laisser aucune trace. |
| 5 | Documentation détaillée | Consigner chaque étape pour garantir la reproductibilité et l'auditabilité des tests. |
| 6 | Aucun compte personnel | Éviter tout compte Google ou autre pour ne pas mélanger données personnelles et données de test. |
| 7 | Contrôle des APK installées | N'installer que des applications dont la provenance est connue et approuvée. |
| 8 | Captures horodatées | Documenter visuellement chaque étape clé pour assurer une traçabilité complète. |

---

## Phase 13 — OWASP MASVS : Deux Exigences Clés

Source : https://mas.owasp.org/MASVS/

1. **STORAGE-1** : Toute donnée sensible (clés API, mots de passe, tokens) doit être chiffrée et stockée via des mécanismes appropriés — jamais en clair dans des fichiers SharedPreferences ou une base SQLite.

2. **NETWORK-1** : Toutes les communications réseau doivent transiter par TLS avec une configuration robuste et une vérification stricte des certificats serveur, afin de prévenir les attaques de type man-in-the-middle.

---

## Phase 14 — OWASP MASTG : Deux Pistes de Tests

Source : https://mas.owasp.org/MASTG/

1. **Audit du stockage local** : Avec les droits root, inspecter `/data/data/[package_name]/shared_prefs/` pour détecter la présence éventuelle de tokens ou mots de passe stockés en clair.

2. **Analyse des journaux d'exécution** : Surveiller les sorties de `adb logcat` pendant l'utilisation de l'application pour identifier d'éventuelles fuites de données sensibles dans les traces de débogage.

---

## Phase 15 — Synthèse des Commandes de Rooting

```bash
# Vérifier la connexion
adb devices

# Élévation et montage
adb root
adb remount

# Vérifications d'intégrité
adb shell id
adb shell getprop ro.boot.veritymode
adb shell getprop ro.boot.vbmeta.device_state
adb shell "su -c id"

# Désactivation de verity si nécessaire
adb disable-verity
adb reboot
adb remount

# Journalisation
adb logcat -d | tail -n 200 > logcat_root_check.txt

# Commandes fastboot (appareils physiques de labo uniquement)
fastboot oem device-info
fastboot getvar avb_boot_state
fastboot boot magisk_patched.img    # Démarrage temporaire, sans flashage
```

---

## Phase 16 — Fiche de Traçabilité Environnement

| Champ | Valeur |
|---|---|
| Date de réalisation | 25/04/2026 |
| Auteur | Étudiant — formation sécurité mobile |
| Matériel utilisé | AVD Pixel_6, API 37 (Google APIs PS16K x86_64) |
| Version Android | Android 14 (API 37) |
| Application analysée | OWASP UnCrackable1 |
| Scénario 1 | Lancement de l'app → écran d'accueil affiché |
| Scénario 2 | Saisie "1234" + VERIFY → message d'échec affiché |
| Scénario 3 | Appui OK → retour à l'écran principal |
| Constats | uid=0(root) confirmé · verifiedbootstate=orange · overlayfs actif |
| Limitations observées | su -c indisponible sur image Google APIs · vbmeta.device_state non renseigné |
| Remise à zéro | À réaliser en fin de session (voir phase 17) |

---

## Phase 17 — Procédure d'Effacement AVD

```bash
# Arrêt via ADB
adb emu avd stop
# Puis dans Android Studio : Device Manager → Wipe Data
```

Via Android Studio : Device Manager → clic droit sur Pixel_6 → Wipe Data → confirmer la suppression.

---

## Phase 18 — Procédure d'Effacement Appareil Physique (si utilisé)

1. Paramètres → Réinitialisation → Retour aux paramètres d'usine → Redémarrage
2. Contrôler l'absence de comptes, profils et certificats résiduels
3. Conserver une capture de l'assistant de configuration initial comme preuve

```bash
# Alternative fastboot (labo uniquement)
fastboot erase userdata
# Redémarrer l'appareil
```

---

## Sources Consultées

- Android Security : https://source.android.com/docs/security
- Verified Boot : https://source.android.com/docs/security/features/verifiedboot
- AVB 2.0 : https://source.android.com/docs/security/features/verifiedboot/avb
- OWASP MASVS : https://mas.owasp.org/MASVS/
- OWASP MASTG : https://mas.owasp.org/MASTG/
