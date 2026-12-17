<div align="center">
  <img src="docs/banner.svg" alt="Luma Photo" width="880">
  <p><sub><strong>🇺🇸 English</strong> · <a href="docs/README.es.md">🇪🇸 Español</a></sub></p>
  <p>
    <a href="https://github.com/Santiagoc57/LumaPhoto/actions"><img src="https://github.com/Santiagoc57/LumaPhoto/actions/workflows/build.yml/badge.svg" alt="Build"></a>
    <img src="https://img.shields.io/badge/Android-11%2B-3ddc84?logo=android&logoColor=white" alt="Android 11+">
    <img src="https://img.shields.io/badge/AI-on%20device-0f9d8a" alt="On-device AI">
    <img src="https://img.shields.io/badge/Java-no%20Kotlin%2C%20no%20Compose-f89820?logo=openjdk&logoColor=white" alt="Java">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT"></a>
  </p>
  <p><strong>An Android app that reviews the photos, videos and files WhatsApp leaves on your phone, keeps the good ones and sends the rest to a recoverable trash. No photo ever leaves the phone.</strong></p>
</div>

WhatsApp fills a phone with memes, chain messages, blurry shots, screenshots that expired last week and ten copies of
the same picture. **Luma Photo** (called *Luma Filtro* inside the app) looks at all of it with AI models that run on
the phone itself, tells you what is worth keeping, and lets you clean up hundreds of files in a few taps. The good ones
go to Google Photos; the rest go to a 30-day trash you can always undo.

> [!NOTE]
> Package `com.lumacontrol.filtro` · Android 11+ (targets Android 14) · plain Java with the UI built in code.
> The interface is in Spanish.

## Features

| Feature | Description |
| --- | --- |
| **Review** | One by one with swipes, or everything in a grid (1 to 6 columns) with sorting (newest, oldest, random, heaviest, relevance), filters with counts, and Google Photos–style selection (hold and drag). |
| **Search in your words** | One box for everything: text inside the photo (OCR), labels, chat and file name, plus **EmbeddingGemma** vectors for phrases like *"the hotel receipt"*. It understands people, pets, chats, videos and dates (*"Michi in March"*) and shows what it understood. Mark results as right or wrong and it learns. |
| **Analyze** | Immich-style jobs (Analyze, People, Understand, Pets) with pause, "only missing" and redo. They run in a background service, never repeat finished work and step aside while you use the app. |
| **What I found** | Exact duplicates (full-file hash), memes and chain messages, screenshots, documents, blurry, dark and burned photos, **closed eyes**, **screenshots that expire** (codes, tickets, tracking), **bursts** (keep the best), **heavy videos**, **vault suggestions** and **design references**. |
| **Rules** | Simple automations such as *"Important documents → Documents folder"* that run when analysis ends. Important documents are protected from bulk deletes. |
| **Weekly cleanup** | A weekly notification with what can go, ready to review. |
| **Similar** | Near-identical shots by perceptual hash (dHash) and by Gemma vectors, with the best one marked. |
| **People and pets** | Faces with ML Kit + **MobileFaceNet**: group, name, merge ("same person") and remove ("not them"). Dogs and cats are found with **MediaPipe** and recognized by name. **Find more** shows candidates to confirm yes / no / not sure. |
| **Viewer** | Swipe between photos, trash / keep / vault / person at the top, and set as wallpaper, open in the gallery or send at the bottom. |
| **Send anywhere** | One list for everything: a folder on the phone, WhatsApp, Google Photos, Drive, OneDrive and every other app. When you come back it asks what to do with the originals (trash, a "Sent" folder or leave them). |
| **Other files** | Documents with a preview and search inside (PDF with OCR, Word, Excel, PowerPoint, TXT), voice notes with duration and ▶, stickers and GIFs. |
| **Albums by chat** | Who sent each photo, from notifications and, for older ones, from WhatsApp's exported chats (automatic export through an accessibility service). |
| **Compress videos** | Re-encode heavy videos with Media3 to save space. |
| **Vault** | An encrypted folder unlocked with your fingerprint. |

## How it works

```mermaid
flowchart LR
  wa["WhatsApp media<br/>photos · videos · files"] --> jobs
  subgraph jobs["Background jobs (IndexService)"]
    a["Analyze<br/>ML Kit labels · OCR · quality · hashes"]
    p["People<br/>ML Kit faces → MobileFaceNet"]
    u["Understand<br/>EmbeddingGemma vectors"]
    pe["Pets<br/>MediaPipe crops → Gemma"]
  end
  jobs --> store[("App-private storage<br/>ai.json · vec.bin · faces.bin · pets.bin")]
  store --> auto["Auto<br/>findings + rules"]
  store --> find["Find<br/>exact + meaning"]
  auto --> ui["Review · Search · People"]
  find --> ui
  ui -->|keep| gp["Google Photos / folder / apps"]
  ui -->|trash| bin["30-day trash"]
  ui -->|private| vault["Fingerprint vault"]
```

### Models (all on the phone)

| Model | Used for | Size |
| --- | --- | --- |
| ML Kit: face detection, text recognition, image labeling | faces, text (OCR) and labels | bundled with Play Services / AAR |
| EmbeddingGemma (text + image), LiteRT-LM | search and grouping by meaning | downloaded inside the app the first time |
| MobileFaceNet (TFLite) | recognizing the same person | 5 MB, in `app/src/main/assets/models` |
| EfficientDet-Lite0 (MediaPipe) | finding dogs and cats | 4.6 MB, in `app/src/main/assets/models` |

## Build

You need JDK 21, the Android SDK 34 and Gradle 8.7.

```bash
git clone https://github.com/Santiagoc57/LumaPhoto.git
cd LumaPhoto
gradle :app:assembleDebug
```

The APK ends up in `app/build/outputs/apk/debug/app-debug.apk`.

Every push is built in **GitHub Actions** (`.github/workflows/build.yml`) and the APK is attached as the
`LumaPhoto-APK` artifact. To always sign with the same key, add the repository secrets `LUMA_KEYSTORE_B64` (the
`.p12` in base64) and `LUMA_KEYSTORE_PASSWORD`. Without them the debug key is used. The key is **never** stored in
the repository.

## Project structure

```text
app/src/main/java/com/lumacontrol/filtro/
  MainActivity        home (main card, quick access, what I found, by month)
  AllActivity         Search: grid, filters, search, selection, trash
  ReviewActivity      one by one
  ViewerActivity      full-screen viewer with swipe
  MatchActivity       "Find more": confirm candidates for a person or pet
  AnalyzeActivity     jobs and findings
  Jobs, IndexService  background job engine
  Ai                  ML Kit, quality, hashes, classification
  Meaning, Find       EmbeddingGemma and mixed search
  Similar, Faces, Pets  near-duplicates, people and pets
  Auto                smart findings, rules and weekly cleanup
  OtherActivity, DocText  documents and audio
  Media, Bin, Vault   file access, trash and vault
```

More detail (in Spanish) in [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).

## Permissions

- **All files access:** read the WhatsApp folder.
- **Notifications:** know which chat each photo came from.
- **Accessibility** (optional): export WhatsApp chats automatically.
- **Fingerprint:** open the vault.

## Privacy

There are no servers and no accounts. Photos, vectors, faces and names are stored only in the app's private folder.
The only download is the EmbeddingGemma model. This README intentionally has no screenshots: the app shows your own
photos.

## Credits

See [THIRD_PARTY.md](THIRD_PARTY.md). Code license: [MIT](LICENSE).
