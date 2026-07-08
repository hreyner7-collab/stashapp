# Stash — AI Agent Briefing

## What This Is
Stash is an Android music streaming app built with Jetpack Compose. It streams lossless audio
from Qobuz (via kennyy.com.br and qobuz.squid.wtf proxies), falls back to YouTube via a race
of 18+ Piped/Invidious servers, and syncs the user's library to OneDrive. Think Spotify but
lossless-first with instant playback.

## Tech Stack
- **Language**: Kotlin
- **UI**: Jetpack Compose (Material3)
- **DI**: Hilt
- **Player**: Media3 / ExoPlayer
- **Database**: Room
- **Networking**: OkHttp + Retrofit
- **Background work**: WorkManager
- **Storage**: OneDrive (Microsoft Graph API)

## Module Structure
```
app/                    → Main app, MainActivity, StashApplication, navigation
core/
  media/                → Player engine (PlayerRepository, ExoPlayer, streaming resolvers)
  data/                 → Room DB, DAOs, preferences, OneDrive sync
  model/                → Shared data models
  ui/                   → Shared Compose components and theme
data/
  ytmusic/              → InnerTube / YouTube Music API client
  download/             → yt-dlp wrapper, lossless download pipeline
  lyrics/               → Lyrics fetching and sync
feature/
  home/                 → Home screen, DJ station builder
  search/               → Search screen, artist profiles
  library/              → Library screen
  player/               → Now Playing screen
  settings/             → Settings screen
  playlist/             → Playlist detail screen
build-logic/            → Shared Gradle convention plugins
```

## Key Files Changed in This Session
| File | What it does |
|------|-------------|
| `app/src/main/kotlin/com/stash/app/MainActivity.kt` | 700ms branded splash screen before main UI |
| `app/src/main/kotlin/com/stash/app/StashLoadingScreen.kt` | Stash logo + spinner composable |
| `app/src/main/kotlin/com/stash/app/StashApplication.kt` | Starts library warmup + player priming on launch |
| `core/media/src/main/kotlin/com/stash/core/media/PlayerRepository.kt` | Added `primeLastPlayed()` interface method |
| `core/media/src/main/kotlin/com/stash/core/media/PlayerRepositoryImpl.kt` | Implements pipeline priming — last song prepared+paused at 0:00 on launch |
| `core/media/src/main/kotlin/com/stash/core/media/streaming/StreamSourceRegistry.kt` | **MEGA-RACE**: Piped + Kennyy + Squid all race simultaneously, first real URL wins |
| `core/media/src/main/kotlin/com/stash/core/media/streaming/PipedStreamResolver.kt` | Races 18 Piped/Invidious servers in parallel, health-ranked |
| `core/media/src/main/kotlin/com/stash/core/media/preview/StreamUrlPrewarmer.kt` | Pre-warms stream URLs for visible search rows before the user taps |
| `core/media/src/main/kotlin/com/stash/core/media/preview/LibraryWarmupService.kt` | Background pre-warms the whole library on app open |
| `core/data/src/main/kotlin/com/stash/core/data/prefs/StreamingPreference.kt` | Streaming ON by default; stores Piped instance list |
| `core/data/src/main/kotlin/com/stash/core/data/onedrive/OneDriveSyncManager.kt` | Library backup/restore via `_stash_library.json` manifest |
| `core/data/src/main/kotlin/com/stash/core/data/dj/DjStationBuilder.kt` | AI DJ seeded from listening history + playlists + library |
| `data/ytmusic/src/main/kotlin/com/stash/data/ytmusic/InnerTubeClient.kt` | Added `nextRadio()` for DJ radio seeds |
| `data/ytmusic/src/main/kotlin/com/stash/data/ytmusic/YTMusicApiClient.kt` | `getRadioTracks()` using RDAMVM playlist ID |
| `feature/home/src/main/kotlin/com/stash/feature/home/HomeViewModel.kt` | DJ button + startDj() method |
| `feature/search/src/main/kotlin/com/stash/feature/search/SearchViewModel.kt` | Pre-warms stream URLs for visible rows |

## How Playback Works (Instant Start Architecture)
1. **App launch**: `StashApplication.onCreate()` starts `LibraryWarmupService` (pre-resolves Piped URLs for library) and calls `primeLastPlayed()` (prepares last track in ExoPlayer, paused at 0:00)
2. **Splash**: 700ms branded logo screen (cosmetic only, never blocks on network)
3. **User taps a song**: `playFromStream()` → checks `StreamUrlCache` first (instant if warm) → calls `StreamSourceRegistry.resolve(preferFast=true)`
4. **Mega-race** (the key to instant playback): Piped server pool + Kennyy lossless + Squid lossless ALL race simultaneously. First to return a real URL wins, others cancelled. If kennyy answers in 300ms → song starts in 300ms.
5. **Fallback**: Antra → yt-dlp (last resort, 11–35s)
6. **Next track**: Pre-fetched while current track plays

## Streaming Source Priority (preferFast mode)
1. OneDrive warehouse (user's own synced audio — instant)
2. **MEGA-RACE** (all parallel):
   - Piped/Invidious server pool (~18 servers, ~200ms fastest)
   - Kennyy / qobuz.kennyy.com.br (~200–400ms lossless)
   - Squid / qobuz.squid.wtf (~500ms hedge, same Qobuz catalog)
3. Antra (expensive quota, skip in race)
4. YouTube yt-dlp (11–35s, last resort)

## How to Build
```bash
# Debug APK
.\gradlew assembleDebug

# Output location
app\build\outputs\apk\debug\app-debug.apk

# Install on connected device
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

## Current State
- All features implemented and building successfully
- Latest APK built and ready to install
- ADB wireless debugging paired to device at 192.168.0.135
- Streaming is ON by default after fresh install
- DJ works with zero listening history (uses fallback queries)

## Package Name
`com.stash.app`

## Min SDK / Target SDK
Check `app/build.gradle.kts` for exact values (Android 8.0+ / API 26+)
