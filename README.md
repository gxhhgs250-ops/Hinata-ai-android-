# HINATA AI: personal Android assistant for Bikash

Hindi-first (Hindi / Hinglish / English) voice assistant. Kotlin, Jetpack Compose, MVVM, Room, SpeechRecognizer, TextToSpeech, Storage Access Framework, and a small backend that keeps the AI API key off the phone.

Main screen: **HINATA AI**: "Hello BIKASH, main aapki kya madad kar sakti hoon?"

---

## 1. Honest status: what is tested and what is not

| Part | Status |
|---|---|
| Hindi/Hinglish/English **command parser** (apps, timer, alarm, battery, settings, media, volume, torch, dial, navigation, "yaad rakho") | Compiled and **75 unit tests pass** (built where this project was written) |
| **App-name matcher** (Hindi spellings → installed apps), **DOCX reader**, **document search / excerpt picker**, **speech text cleaner** | Compiled and tested together with the above |
| **Backend** (`backend/`): auth, validation, prompt building, rate limit, size limit, timeouts, key never leaked | **17 tests pass** against a mock AI provider; not yet run against the real Anthropic API |
| Android code: Compose UI, ViewModel, Room, SpeechRecognizer/TTS, PhoneController, PDF import, accessibility service | **Written, but NOT compiled or run yet.** The environment this was written in cannot reach Google's Maven / Android SDK, so no Android build was possible. **No APK has been produced.** Expect to fix a few compile errors on first build. |
| On-device behaviour (Hindi recognition quality, Hindi TTS voice, media keys, PDF text on your files) | **Not verified.** Depends on your phone and its installed speech services |

To get the APK, use one of the two routes in section 4. Nothing below should be read as "this already runs on a phone".

## 2. Architecture (MVVM)

```
Compose UI  ──►  HinataViewModel  ──►  Repository (Room + AES-GCM)      data/
 ui/screens        ui/                 SettingsStore (EncryptedSharedPreferences)
 ui/components                         AiClient ───────► backend/server.js ──► AI API   ai/
                                       VoiceController (SpeechRecognizer + TextToSpeech) voice/
                                       PhoneController (intents, AudioManager, torch)    phone/
                                       DocumentImporter (SAF → PDF/TXT/DOCX text)        data/
core/  pure Kotlin, no Android classes, unit tested:
       CommandParser, AppMatcher, DocSearch, TextChunker, DocxExtractor, SpeechText
```

Flow of one message (typed or spoken):

1. Voice: `VoiceController` turns speech into text (only after the user taps the mic).
2. `CommandParser` checks whether it is a phone command. If yes, `PhoneController` runs it locally and **nothing is sent to the AI**.
3. Otherwise `AiClient` sends the recent chat, approved memories and (only with consent) document excerpts to **your backend**. The backend adds the API key and persona prompt and calls the AI.
4. The answer is stored (encrypted) in Room and read aloud by TextToSpeech.

## 3. Project structure

```
HinataAI/
├─ app/src/main/java/com/bikash/hinata/
│  ├─ MainActivity.kt, HinataApp.kt
│  ├─ core/    Lang, PhoneCommand, CommandParser, AppMatcher, TextTools, DocxExtractor, Text
│  ├─ data/    Entities, Daos, HinataDatabase, Crypto, Repository, SettingsStore, DocumentImporter
│  ├─ ai/      AiClient
│  ├─ voice/   VoiceController
│  ├─ phone/   PhoneController, HinataAccessibilityService
│  └─ ui/      HinataViewModel, HinataRoot, theme/, components/ (Orb, Waveform, Common), screens/
├─ app/src/test/                 unit tests for core/
├─ backend/                      server.js, test/, .env.example (Node 18+, no dependencies)
├─ .github/workflows/android-apk.yml   builds the APK in the cloud
└─ gradlew, gradle/              Gradle 8.10.2 wrapper
```

## 4. Build the APK

**Route A: Android Studio (recommended)**
1. Install Android Studio (Koala or newer, JDK 17 is bundled).
2. *File ▸ Open* this folder, let Gradle sync, press **Run ▶** with your phone connected (USB debugging on), or *Build ▸ Build APK(s)*.
3. APK path: `app/build/outputs/apk/debug/app-debug.apk`.
4. Please send me the first compile errors, if any, and I will fix them.

**Route B: no PC needed: GitHub builds it**
1. Create a GitHub repository and push this folder.
2. Open the **Actions** tab ▸ *Build HINATA APK* ▸ download the `hinata-debug-apk` artifact. The same workflow runs the unit tests.

Targets Android 8.0+ (minSdk 26), built against Android 15 (targetSdk 35).
Sideloaded apps: Android may grey out the Accessibility switch. Fix: *Settings ▸ Apps ▸ HINATA ▸ ⋮ ▸ Allow restricted settings*.

### Samsung Galaxy A12, Android 13

* Install the **release** APK (`./gradlew assembleRelease` → `app/build/outputs/apk/release/app-release.apk`, or the `hinata-apk` artifact from GitHub). It is signed with the debug key for personal use and runs smoother than the debug build on this phone.
* Installing outside the Play Store: allow "Install unknown apps" for the app you open the APK with (Files / Chrome).
* **Accessibility switch greyed out?** Android 13 blocks it for sideloaded apps: *Settings ▸ Apps ▸ HINATA ▸ ⋮ ▸ Allow restricted settings*, then try again.
* **Hindi voice:** Samsung phones often use Samsung's own text-to-speech. If Hindi sounds poor or is missing, install/choose **Google Speech Services** as the preferred engine under *Settings ▸ General management ▸ Language ▸ Text-to-speech* (menu names can vary by One UI version), and download the Hindi voice there.
* **Hindi listening:** needs the Google app up to date; for offline use download Hindi in the Google app's offline speech settings.
* Low RAM (3-4 GB): PDFs are limited to 10 MB. Very large PDFs: split them first.

## 5. Run the backend (the AI brain)

```bash
cd backend
cp .env.example .env        # put your ANTHROPIC_API_KEY and a long random HINATA_APP_TOKENS value inside
node --env-file=.env server.js
npm test                    # 17 tests
```

* The **API key exists only on this server.** The app stores just the server address and an access token (encrypted).
* Deploy to any host with Node 18+ and HTTPS (Render, Railway, Fly.io, a VPS behind Caddy/nginx). Release builds of the app **refuse plain http://**; debug builds allow `http://10.0.2.2:8787` for the emulator.
* In the app: *Settings ▸ AI SERVER* ▸ enter the https address and token ▸ **Connection test**.
* The server rate-limits (30 requests/minute by default), caps request and document size, and treats document text as data, not instructions.
* The default model name is `claude-sonnet-5-5`; change it with `HINATA_MODEL`.

## 6. Features and Android limits

| You asked for | What HINATA does | Android limit / legitimate alternative |
|---|---|---|
| Open apps | Matches Hindi/English names to installed launcher apps | Only apps visible to the launcher intent; unknown names get a clear "not found" |
| Timers / alarms | Sends them to the Clock app (`AlarmClock` intents) | HINATA cannot verify the Clock app accepted it; "alarm band karo" opens the alarm list so **you** delete |
| Media control | Sends play/pause/next/previous media keys | Works only if a media app is active; some apps ignore it |
| Volume, torch | `AudioManager` / `CameraManager` | Media volume only (not ringer/DND); torch fails if the camera is busy |
| Battery | `BatteryManager` | none |
| Wi-Fi, Bluetooth, brightness, airplane, location | **Opens the system settings page / Wi-Fi panel** | Since Android 10 apps **cannot** toggle these silently, so you flip the switch yourself |
| Back / Home / Recents / Notifications | Optional **Navigation Helper** accessibility service | Off until you enable it; `canRetrieveWindowContent=false`, so it **cannot read your screen** |
| Calls / SMS | Opens the **dialer** with the number; never places a call or sends an SMS | Looking up contacts by name needs the contacts permission, which is not requested |
| PDF / TXT / DOCX | You pick each file with the system picker; text extracted on-device | Scanned (image-only) PDFs have no text: OCR is not included. PDFs using old Hindi fonts can extract as garbled text. Old `.doc` is unsupported. Stored text is capped at 200,000 characters per file (20 MB limit; PDFs 10 MB because they are parsed in memory) |
| Hindi speech | Android `SpeechRecognizer` with `hi-IN` | Needs the Google speech service; offline Hindi needs the language pack downloaded. Quality varies by phone |
| Hindi voice | Android `TextToSpeech` `hi-IN` | If the voice data is missing the app says so and opens the install screen. Voice choice is limited to what is installed |
| Wake word ("Hey Hinata") | **Not implemented** | Always-on listening conflicts with the "never record secretly" rule and Android background-mic limits; the mic opens only from the button |

## 7. Privacy and safety implemented

* Mic opens **only** after you tap it, after a plain-language explanation; a red **MIC ON** indicator shows while it is open; it **closes when the app leaves the screen**. Audio is never stored by HINATA.
* Files: system picker only, no storage scanning. Sending a file's text to the AI needs your **explicit yes** (what will be sent is spelled out). For questions only the relevant excerpts go, not the whole file. Consent lasts for the session.
* Confirmations before: remembering a preference, removing a file, deleting a chat, clearing history, wiping all data, enabling the accessibility helper.
* Nothing is sent or called on your behalf: no SMS, no calls, no file moves or sharing exist in the app.
* Storage: chats, document text and memories are AES-256-GCM encrypted (key in Android Keystore) before they reach the database; settings and the server token use EncryptedSharedPreferences; `allowBackup=false`.
* Revoke: *Settings ▸ PERMISSIONS AUR PRIVACY* shows live status and opens Android's permission page; *DATA* wipes everything.

## 8. Ideas for next steps

On-device OCR (ML Kit) for scanned PDFs, streaming replies, a Hindi-tuned offline speech model, a home-screen widget, and Android Auto/Bluetooth headset triggers.
