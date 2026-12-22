# Luma Photo

Review WhatsApp media with on-device models.

**[Get started](#build)** · [Español](docs/README.es.md) · [Contact](https://github.com/Santiagoc57/LumaPhoto/issues/new?title=Contact%20%7C%20Luma%20Photo) · [![CI](https://github.com/Santiagoc57/LumaPhoto/actions/workflows/build.yml/badge.svg)](https://github.com/Santiagoc57/LumaPhoto/actions/workflows/build.yml)

**Try it.** On Android 11 or later, start with two disposable copies of the same image in WhatsApp media. Inspect the duplicate group before moving anything to the trash.

<img src="docs/assets/social-preview.png" width="480" alt="Luma Photo · Android · Local analysis">

WhatsApp fills a phone with memes, chain messages, blurry shots, screenshots that expired last week and ten copies of
the same picture. **Luma Photo** (called *Luma Filtro* inside the app) looks at all of it with AI models that run on
the phone itself, tells you what is worth keeping, and lets you clean up hundreds of files in a few taps. The good ones
are copied to a gallery folder that Google Photos can back up; the rest go to a trash folder with a 30-day recovery window.

> [!NOTE]
> Package `com.lumacontrol.filtro` · Android 11+, 64-bit (arm64) · targets Android 14 · plain Java with the UI built in code.
> The interface is in Spanish.

## Features

| Feature | Description |
| --- | --- |
| **Review** | One by one with swipes, or everything in a grid (1 to 6 columns) with sorting (newest, oldest, random, heaviest, relevance), filters with counts, and Google Photos–style selection (hold and drag). |
| **Search in your words** | One box for everything: text inside the photo (OCR), labels, chat and file name, plus **EmbeddingGemma** vectors for phrases like *"the hotel receipt"*. It understands people, pets, chats, videos, dates (*"Michi in March"*) and exclusions (*"cats without cars"*, typed in Spanish), and shows what it understood. It also suggests searches with how many photos each one finds. Mark results as right or wrong and it learns. |
| **Analyze** | Immich-style jobs (Analyze, People, Understand, Pets) with pause, "only missing" and redo. They run in a background service, never repeat finished work and step aside while you use the app. |
| **What I found** | Exact duplicates (full-file hash), memes and chain messages, screenshots, documents, blurry, dark and burned photos, **closed eyes**, **screenshots that expire** (codes, tickets, tracking), **bursts** (keep the best), **heavy videos**, **vault suggestions** and **design references**. |
| **Rules** | Simple automations such as *"Michi → save a copy"*. When analysis ends it **asks first**: how many photos, which ones you tagged and which it recognized. An original only leaves WhatsApp once its copy is complete, and there is a history of what was done. |
| **Weekly cleanup** | A weekly notification with what can go, ready to review. |
| **Similar** | Near-identical shots by perceptual hash (dHash) and by Gemma vectors, with the best one marked, adjustable similarity and time span, and "trash up to here". |
| **People and pets** | Faces with ML Kit + **MobileFaceNet**: group, name, merge ("same person") and remove ("not them"). Dogs and cats are found with **MediaPipe** and recognized by name. **Find more** shows candidates to confirm yes / no / not sure. |
| **Viewer** | Swipe between photos, trash / keep / vault / person at the top, and set as wallpaper, open in the gallery or send at the bottom. |
| **Send anywhere** | One list for everything: a folder on the phone, WhatsApp, Google Photos, Drive, OneDrive and every other app. When you come back it asks what to do with the originals (trash, a "Sent" folder or leave them). |
| **Other files** | Documents with a preview and search inside (PDF with OCR, Word, Excel, PowerPoint, TXT), filters by file type (PDF, Word, zip, psd, ai…), exact duplicates across folders, voice notes, stickers and GIFs. |
| **Albums by chat** | Who sent each photo, from notifications and, for older ones, from WhatsApp's exported chats (automatic export through an accessibility service). |
| **Compress videos** | Re-encode heavy videos with Media3 to save space. |
| **Vault** | An encrypted folder unlocked with your fingerprint, with a warning when something in it has no backup. |
| **Quick clean** | Ready-made piles (exact copies, burst leftovers, expired screenshots, similar themes). The piles that look like what you already deleted come first. One decision per pile: trash, keep, look or skip. Your people, your pets and important documents stay out of the theme piles. |
| **Find similar** | Pick one or several photos and get the closest ones, best match first, with adjustable precision and "select up to here". |
| **Encrypted backup** | Names, pets, rules, what it learned, the analysis and, if you want, the vault, in one file locked with your password. On another phone it finds your photos again by name and size. |
| **Welcome and help** | An animated first-run tour, how to use the app, what happens to your data, a way to share the app, and a button to erase everything. |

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
  ui -->|keep| gp["Gallery folder / apps"]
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
gradle :app:testDebugUnitTest   # trash, rules, copies and backup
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
  QuickActivity       Quick clean: ready-made piles
  MatchActivity       "Find more": confirm candidates for a person or pet
  AnalyzeActivity     jobs and findings
  Jobs, IndexService  background job engine
  Ai                  ML Kit, quality, hashes, classification
  Meaning, Find       EmbeddingGemma and mixed search
  Similar, Faces, Pets  near-duplicates, people and pets
  Auto                smart findings, rules and weekly cleanup
  OtherActivity, DocText  documents and audio
  Media, Bin, Vault   file access, trash and vault
  Backup, Box, Keys   encrypted backup, file format, matching photos on another phone
  WelcomeActivity, HelpActivity  welcome, help and sharing
```

More detail (in Spanish) in [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).

## Permissions

- **All files access:** read the WhatsApp folder.
- **Notifications:** know which chat each photo came from.
- **Accessibility** (optional): export WhatsApp chats automatically. It turns itself off when the export ends.
- **Fingerprint:** open the vault.

## Before you rely on it

- **Google Photos does not upload anything by itself.** The app copies to `Pictures/WhatsApp guardadas`; turn on that folder in
  Google Photos › Settings › Backup › Back up device folders.
- **The vault lives only on this phone.** Uninstalling the app, clearing its data or removing the screen lock destroys it. Make a
  backup that includes it, and keep it somewhere else.
- **The backup password can't be recovered**, and photos outside the vault are not part of the backup.

## Privacy

There are no servers and no accounts. Photos, vectors, faces and names are stored only in the app's private folder.
The only download is the EmbeddingGemma model. This README intentionally has no screenshots: the app shows your own
photos.

## Credits

See [THIRD_PARTY.md](THIRD_PARTY.md). Code license: [MIT](LICENSE).

## Contact and contributions

Interested in Luma Photo or a collaboration? [Feel free to contact me on GitHub](https://github.com/Santiagoc57/LumaPhoto/issues/new?title=Contact%20%7C%20Luma%20Photo).

[Report a bug](https://github.com/Santiagoc57/LumaPhoto/issues/new?template=bug.md) or [suggest a feature](https://github.com/Santiagoc57/LumaPhoto/issues/new?template=feature.md). For a first contribution, try the setup guide and send a correction for any step that was unclear.

Issues are public. Leave out personal data and credentials. If this helped, consider a star or [explore my other projects](https://github.com/Santiagoc57?tab=repositories).
