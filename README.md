# ZeroVault — Offline Zero-Knowledge Android Password Manager

**ZeroVault** is a privacy-first, completely offline Android password manager engineered with **Kotlin**, **Jetpack Compose**, **Room + SQLCipher**, **Android Keystore**, **BiometricPrompt**, **Hilt**, and **Clean Architecture (MVVM)**.

Every credential, secure note, folder, password history entry, and security audit log stays strictly on your device. ZeroVault declares **zero network permissions** (`INTERNET` is completely absent), contains **no cloud sync**, **no analytics**, and **no telemetry**.

---

## Key Features

### Secure Password Vault
- Full encrypted CRUD for credentials (website/app name, username, password, URL, notes, category, favorites).
- Folder & custom category organization with color accents and icon selection.
- Real-time local search, category/favorites/weak filters, and sorting.
- Automatic **Password History** archiving whenever a credential password is rotated.
- Secure clipboard copying marked with Android 13+ `EXTRA_IS_SENSITIVE` and an automatic countdown auto-clear timer (15s–120s).

### Automatic Browser & App Autofill (Chrome, Firefox, Edge, Brave & Apps)
- Native Android **Autofill Framework (`AutofillService`)** integration with inline keyboard suggestions (Android 11+) and dark-themed dropdown cards for **Google Chrome**, **Firefox**, **Edge**, **Brave**, **Opera**, **Samsung Internet**, **DuckDuckGo**, **Vivaldi**, **Kiwi**, WebViews, and native Android apps.
- Automatically offers matching saved credentials when logging into websites, gated behind **Master PIN** or **Biometrics** whenever ZeroVault is locked.
- Automatically prompts to **Save New** credentials or **Update Existing** passwords (preserving old passwords in Password History) right after submitting a login form — even if ZeroVault was locked at the time of login.
- Includes an in-flow **Vault Search & Strong Password Generator** picker (`AutofillAuthActivity` with `FLAG_SECURE`) and phishing-resistant registrable-domain matching.

### Advanced Password Generator
- Cryptographically secure random passwords (**8–64 characters**) powered by `java.security.SecureRandom`.
- Independent character class toggles (uppercase, lowercase, numbers, symbols) with guaranteed inclusion and **Exclude Ambiguous** (`I, l, 1, O, 0, o, |`).
- **Memorable Diceware-style Passphrases** (3–8 words, configurable separator, capitalization, and random numbers).
- Real-time syntax highlighting (letters, digits, symbols), strength meter, and theoretical entropy in bits.

### Biometric & Access Security
- **Master PIN** (6–12 digits, rejecting trivial repeated/sequential patterns) with brute-force exponential lockout protection.
- **BiometricPrompt** authentication paired with hardware-backed **Android Keystore** wrapping.
- Configurable **inactivity auto-lock** and **lock-on-background** via `ProcessLifecycleOwner`.
- **Re-authentication gate** before revealing/copying sensitive passwords or exporting backups.
- Screenshot and recents-screen protection via `WindowManager.LayoutParams.FLAG_SECURE` plus a window-focus **Privacy Curtain Overlay**.

### Local Security Health Dashboard
- 100% offline password auditing: overall **Vault Security Score (0–100)**, weak passwords, reused passwords, duplicate entries, and credentials missing important fields.
- One-tap drill-down from any finding straight to the affected credential.

### Encrypted Backup & Restore (`.zvbak`)
- Exports and restores encrypted vault archives using **Android Storage Access Framework (SAF)** (zero storage permissions required, zero temporary files on disk).
- Protected with **AES-256-GCM** + **PBKDF2-HMAC-SHA256 (210,000 iterations)** + **GCM Associated Authenticated Data (AAD)** + **SHA-256** integrity verification.
- Re-authentication required prior to export; plaintext export is never performed.

### Additional Safeguards
- Encrypted **Secure Notes** vault.
- **Offline Security Audit Logs** stored inside the encrypted database (strictly non-sensitive event metadata; never logs passwords or PINs).
- **Emergency Vault Reset** with explicit two-step data-loss warning and Master PIN verification.

---

## Architecture Diagram

```text
┌──────────────────────────────────────────────────────────────────────┐
│                   Presentation Layer (Jetpack Compose)               │
│  17 Screens • Material 3 Obsidian Theme • Adaptive NavBar / NavRail  │
│  AuthViewModel • VaultViewModel • GeneratorVM • SettingsBackupVM     │
└───────────────────────────────────┬──────────────────────────────────┘
                                    │ StateFlow / Events
┌───────────────────────────────────▼──────────────────────────────────┐
│                          Domain & Security Layer                     │
│  VaultSessionManager ──► CryptoEngine (AES-256-GCM, PBKDF2, HKDF)    │
│  AndroidKeystoreManager (Hardware TEE / StrongBox AES-256 KEK)       │
│  BiometricAuthHelper • SecureClipboardManager • PasswordGenerator    │
│  ZeroVaultAutofillService • AutofillDomainMatcher • AutofillAuthUI   │
│  SecurityHealthAnalyzer • VaultBackupCrypto (.zvbak AES-256-GCM)     │
└───────────────────────────────────┬──────────────────────────────────┘
                                    │ Unlocked Master Key Only
┌───────────────────────────────────▼──────────────────────────────────┐
│                          Data Layer (Offline Only)                   │
│  VaultRepository ──► VaultDatabaseManager (SQLCipher AES-256 Room)   │
│  Entities: Credential • SecureNote • Category • History • AuditLog   │
│  SecurityPreferencesRepository (Jetpack DataStore Preferences)       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Visual Preview & Screens

ZeroVault ships with **17 complete dark-first screens**:
1. **Splash Screen** — Animated obsidian vault shield
2. **First-Launch Security Setup** — Offline cryptographic guarantees overview
3. **PIN Creation** — Tactical numeric keypad with pattern validation & confirmation
4. **Biometric Enrollment** — Hardware availability detection & Keystore key wrapping
5. **Vault Unlock Screen** — Master PIN + BiometricPrompt + lockout countdown
6. **Dashboard** — Security Score Gauge, vault stats, quick actions, favorites, recents
7. **All Passwords** — Search, folder/favorite/weak filters, sort, quick copy
8. **Add Credential** — Validated form with live strength meter & inline generator
9. **Edit Credential** — Updates entry and archives rotated passwords to history
10. **Credential Details** — Re-auth reveal guard, syntax-highlighted password, password history
11. **Password Generator** — Random passwords (8–64) & memorable passphrases
12. **Security Health Dashboard** — Local weak/reused/duplicate/incomplete analysis
13. **Secure Notes** — Encrypted memos & recovery codes
14. **Categories & Folders** — Built-in & custom folders with colors & icons
15. **Backup & Restore** — Re-authenticated AES-256-GCM `.zvbak` export/import
16. **Application Settings** — Auto-lock, biometrics, `FLAG_SECURE`, clipboard timer, Change PIN, Emergency Reset
17. **Security & Privacy Information** — Live Keystore hardware status, cryptographic disclosure & Offline Audit Logs

---

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI Framework | Jetpack Compose + Material Design 3 |
| Architecture | Clean Architecture + MVVM |
| Local Database | Room + SQLCipher (`net.zetetic:sqlcipher-android`) |
| Key Management | Android Keystore (AES-256-GCM, StrongBox / TEE) |
| Authentication | AndroidX `BiometricPrompt` + PBKDF2-HMAC-SHA256 Master PIN |
| Dependency Injection | Dagger Hilt + KSP |
| Navigation | Type-safe Navigation Compose (`@Serializable` routes) |
| Preferences | Jetpack DataStore Preferences |
| Lifecycle & Concurrency | Kotlin Coroutines, Flow, `ProcessLifecycleOwner` |
| System Autofill | Android Autofill Framework (`AutofillService` + `androidx.autofill` Inline Suggestions) |
| Serialization | `kotlinx.serialization` (encrypted backup envelopes) |
| Minimum SDK | Android 8.0 (API 26) |

---

## Security Architecture

1. **Key Hierarchy**:
   - On vault creation, a random 256-bit **Database Master Key (DBMK)** is generated via `SecureRandom`.
   - The user's Master PIN derives a 256-bit Key Encryption Key (**PIN-KEK**) via `PBKDF2WithHmacSHA256` (**210,000 iterations**) with a unique 256-bit salt, which wraps the DBMK using **AES-256-GCM**.
   - A separate salted PBKDF2 verifier hash is validated in constant time (`MessageDigest.isEqual`). Neither the PIN nor the DBMK is ever stored in plaintext or hardcoded.
   - Domain-separated field encryption subkeys are derived in memory from the unlocked DBMK via **HKDF-SHA256**.
2. **Defense-in-Depth Encryption**:
   - **Full Database Encryption**: Room is backed by SQLCipher (`SupportOpenHelperFactory`), encrypting every SQLite page at rest.
   - **Authenticated Field Encryption**: Credential passwords, notes, secure note contents, and password history entries are additionally encrypted with **AES-256-GCM** with unique 96-bit nonces and Associated Data.
3. **Honest Biometric Disclosure**:
   - **Biometric authentication alone does not encrypt the database.** Enabling biometrics wraps the random 256-bit DBMK using an AES-256-GCM key inside Android Keystore. `BiometricPrompt` gates access to unwrapping that key, while your Master PIN remains your independent cryptographic fallback.
4. **Session Isolation & Zeroization**:
   - Locking the vault immediately closes the SQLCipher database handle, overwrites in-memory key byte arrays with zeros (`Arrays.fill`), and redirects the navigation stack to the Unlock screen.

---

## Database Design

| Entity | Table | Purpose |
|---|---|---|
| `CredentialEntity` | `credentials` | Encrypted password & notes, username, URL, category FK, favorite flag, timestamps |
| `SecureNoteEntity` | `secure_notes` | Encrypted note title & AES-256-GCM body, category FK, favorite flag |
| `CategoryEntity` | `categories` | Built-in and user-created folders with icon & color metadata |
| `PasswordHistoryEntity` | `password_history` | Cascade-linked encrypted previous passwords with rotation timestamps |
| `SecurityEventEntity` | `security_events` | Offline security audit trail (strictly non-sensitive event types & timestamps) |

---

## Build Instructions

1. Ensure **JDK 11+** and **Android SDK (API 36)** are configured.
2. Build the debug APK:
   ```bash
   gradle :app:assembleDebug
   ```
3. Build a release APK:
   ```bash
   gradle :app:assembleRelease
   ```

---

## Testing Instructions

Run the complete local JVM & Robolectric test suite (cryptography, password generator, security health analyzer, encrypted backup/restore, offline manifest guarantees, database lock isolation, authentication/lockout, and lifecycle auto-lock):

```bash
gradle :app:testDebugUnitTest
```

---

## Privacy Guarantees

- **Zero Network Permissions**: `AndroidManifest.xml` declares no `INTERNET` or `ACCESS_NETWORK_STATE` permissions (enforced by automated tests).
- **Zero Cloud Backup**: `android:allowBackup="false"` with explicit `backup_rules.xml` and `data_extraction_rules.xml` exclusions.
- **Zero Telemetry**: No analytics SDKs, crash reporters, ad networks, or remote endpoints.
- **Zero Plaintext Logging**: Passwords, notes, keys, and PINs are never printed to Logcat or written to audit logs.

---

## Known Limitations

- **No Cloud Recovery**: Because ZeroVault is strictly offline with zero server storage, forgetting your Master PIN without an exported `.zvbak` backup results in permanent data loss (the only recovery option is Emergency Vault Reset).
- **Device Compromise**: On a rooted device or one with a compromised OS/keyboard, an attacker with active runtime access while the vault is unlocked could capture screen/input data despite `FLAG_SECURE`.
- **Chrome 131+ Third-Party Autofill Toggle**: Recent versions of Google Chrome require enabling **Chrome → Settings → Autofill services → Autofill using another service** in addition to selecting ZeroVault in Android System Autofill settings.
