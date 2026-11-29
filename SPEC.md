# Steamworks Silver (`steam_api.qs`)

> **TL;DR for AIs:** `steam_api.qs` is a Silver-only wrapper of the Steamworks
> SDK, shipped as a QuickSilver library. It binds the SDK's **flat C API**
> (`steam_api_flat.h`) through one `nativeModules` grant, and it receives
> events through **manual callback dispatch** (`SteamAPI_ManualDispatch_*`)
> instead of C++ function-pointer callbacks, because Silver has no
> indirect-with-arguments calls. It covers: presence ("now playing"), the
> Shift+Tab overlay, achievements and stats, lobbies, invitations, friend
> avatars, and the callback pump. It wraps the low-level detail in C#-like
> high-level wrappers per `SILVER_REASON_OF_EXISTENCE.md`. This file is the
> contract — normative keywords (MUST / MUST NOT / SHOULD) apply to every
> implementation step.

If you are an AI reading this: this file is the contract. It tells you what is
built, what you are forbidden from doing, and exactly how the result plugs into
the Silver toolchain. Normative keywords (MUST / MUST NOT / SHOULD) apply to
every implementation step. S11 records the Steamworks/language findings that
override older assumptions — read it before writing code.

## 0. How to read this spec (prerequisites)

Read in this order before writing any code:

1. `SILVER_REASON_OF_EXISTENCE.md` — the one layering rule: terse `private`
   guts + friendly `public` wrappers with full-word names in the same `.sr`
   syntax. This library MUST follow it.
2. `REQUIRED_CODE_STYLE.md` — `i++` loops (never `i = i + 1` / `i += 1`);
   whole-string `==` / `startsWith` / `endsWith` checks, never per-char chains.
3. `DOCS/222. qs lib files.md` + `DOCS/223. spinners library.md` — what a `.qs`
   bundle is, how to produce one (`type: quicksilver`), how to consume one
   (`imports` + `import`), how to inspect one.
4. `DOCS/254. native modules.md` — the ONLY native bridge: a `.srp`
   `nativeModules` entry mapping one logical module to its per-OS library
   file. Nothing Steamworks-specific exists in either compiler.
5. `DOCS/252. anonymous function parameters.md` — the ONLY event mechanism:
   function-typed values are **`void ()`-only** (zero arguments). Every event
   handler in this library is a `void ()` callback. There are no
   `onInvite(int)` payload signatures.
6. `DOCS/253. preprocessor.md` — `#on WINDOWS` / `#on LINUX` / `#off` regions.
   Rule: `#on` markers are FORBIDDEN in `.qs` bundle sources (bundles lex raw,
   never preprocessed — one marker breaks every consumer build). OS differences
   live in preprocessed consumer sources or in per-OS DATA constants, never in
   library `#on` regions.
7. `steam_api/references/STEAM_API.md` — the transcribed flat-API tables (exact
   export spellings, callback `k_iCallback` ids, struct layouts, enum values).
   To be created from the SDK headers, the same way
   `vulkan-silver/references/EXPORTS.md` was transcribed.
8. `vulkan-silver/SPEC.md` S10 — the language findings this library inherits
   (no union types, no `os.name()` branching, string-index bind-to-local,
   `void()`-only indirect calls, oversized read buffers). Do not re-probe.

## 1. Goal and non-goals

**Goal:** a Silver-importable `steam_api` module that makes a game plug into
Steam from a handful of lines:

```silver
import * from steam_api;

void main() {
    Steam steam = new Steam();
    if (steam.init()) {
        steam.friends().setRichPresence("status", "#Playing_Solo");
        steam.pump();          // every frame
        // ...
        steam.shutdown();
    } else {
        printline(steam.errorText());
    }
}
```

That handful of lines hides: SDK init/shutdown, the flat-interface accessors,
the manual-dispatch callback pump, rich presence, the overlay, achievements and
stats, lobbies, invitations, friend data, and avatar image fetch.

**Feature map** — every feature from the original note, and the v1 class that
owns it. No feature may be dropped or silently renamed; if a name below
changes, update this table in the same commit.

| # | Feature (original wording) | v1 home |
|---|---|---|
| 1 | Show up in "now playing" | `SteamFriends.setRichPresence` / `clearRichPresence` |
| 2 | Initiate the Shift+Tab overlay | `SteamFriends.activateOverlay` |
| 3 | Steam achievements | `SteamStats` |
| 4 | Steam stats | `SteamStats` |
| 5 | Steam lobby | `SteamLobby` |
| 6 | Invitations | `SteamLobby.inviteUser` + `onLobbyInvite` |
| 7 | Co-op through Steam | `SteamLobby` (+ P2P networking as a later milestone) |
| 8 | Friend list / persona / presence | `SteamFriends` |
| 9 | Avatar images | `SteamUtils` + `SteamFriends` |
| 10 | Ownership / app id / user folder | `SteamUser` / `SteamUtils` |

**Non-goals (explicitly out of scope for v1):**

- A game engine, scene graph, matchmaking server browser UI, or Steam Input
  controller layer. The SDK surface is bound; the game logic is not.
- Steamworks **server** API (`steam_gameserver.h`, game-server lobbies,
  `SteamGameServer_*`), dedicated servers, or VAC. Client API only in v1.
- P2P networking (`ISteamNetworking`) and Steam Datagram Relay. Lobbies and
  invites land in v1; actual P2P packet transport is a later milestone.
- Steam UGC, inventory, microtransactions, DRM, music, screenshots, video,
  parental settings, HTML surface, HTML/JS, or the Web API (`GetAuthTicketForWebApi`).
- Reimplementing the Steam client. Every call is a direct library call into the
  Steamworks redistributable; nothing is faked.
- A C/C++ binding layer, generated C stubs, or a vendored copy of the SDK.
  The SDK is downloaded separately by the consumer (see S3).

## 2. Hard constraints (no exceptions)

- MUST be Silver (`.sr`) + the compilers' own emitted x86-64 only.
- MUST NOT add `.c/.h/.cpp/.hpp` (or any C/C++ suffix) anywhere in the repo.
- MUST NOT spawn `cmd` / `powershell` / `bash` / any shell, and MUST NOT ship
  `.ps1/.bat/.sh` helpers. Loading Steamworks is a **direct dynamic-library
  call**, not a subprocess.
- MUST NOT shell out to `gcc`/`ld`/linkers. The compilers emit the PE
  (Windows) / ELF (Linux) themselves, including import tables.
- Every Steamworks entry point MUST be reached through a declared
  `nativeModules` grant and called by its exact flat export spelling. No manual
  `extern` blocks, no invented export names, no `SteamAPI_*` name guessed from
  memory — transcribe from the SDK headers into `references/STEAM_API.md`.
- MUST NOT use C++ interface pointers directly. Only the **flat C API**
  (`SteamAPI_*` functions from `steam_api_flat.h`) is bound. The flat API uses
  plain C linkage and calling conventions, which is what Silver can call.
- MUST NOT register C++ callback function pointers. Silver cannot pass an
  indirect function address with arguments, so callbacks MUST use
  **manual dispatch** (`SteamAPI_ManualDispatch_*`, S11.2).
- MUST NOT call `SteamAPI_RunCallbacks` anywhere in this library (manual
  dispatch forbids it; mixing the two is a hard error).
- MUST be memory-safe. Callback struct buffers are oversized by one entry;
  never undersize a struct the library writes.
- New code MUST run under both `silveri` (interpret) and `silverc` (compile)
  with identical behavior. No interpreter-only or compiler-only dialects.
- MUST NOT use `#on` / `#off` regions in any `.qs` bundle source (see S0.6).
- Every fallible call returns an object that is ALWAYS non-null; check
  `valid()` / `ready()` — never a bare null that loses the error code.

## 3. Deliverable: a `.qs` library

- The product is **one bundle**: `build/steam_api.qs` (QuickSilver v2 container,
  magic `QSLIB2` — see `DOCS/222`). It carries minified Silver source +
  metadata (version, description, author, Silver version, copyright).
- Producing project manifest (`steam_api.srp`):

```srp
{
    name: "steam_api",
    version: "0.1.0",
    description: "Steamworks SDK wrapper: presence, overlay, achievements, lobbies",
    author: "Silver",
    copyright: "Copyright 2026 Silver",
    type: "quicksilver",
    entry: "src/steam_api.sr",
    sources: [ "src/steam_api.sr", "src/callbacks.sr", "src/steam.sr", "src/user.sr", "src/friends.sr", "src/stats.sr", "src/lobby.sr", "src/utils.sr" ],
    output: "build/steam_api.qs",
    nativeModules: [
        { module: "steam", windows: "steam_api64.dll", linux: "libsteam_api.so" },
        { module: "steamlibc", windows: "ucrtbase.dll", linux: "libc.so.6" }
    ]
}
```

(`sources` lists every module file; see S9 for the map. The bundle merges every
listed source flat — section order inside `sources` is the bundle order. The
`steamlibc` module exists only to read callback-struct memory; see S11.3. Its
`memcpy` is reached through aliased `win32.steamlibc` / `linux.steamlibc`
grants, not a bare grant — see S11.10.)

- Consumers do **three** steps (all required):

```srp
{
    imports: ["../../steam_api/build/steam_api.qs"],
    nativeModules: [
        { module: "steam", windows: "steam_api64.dll", linux: "libsteam_api.so" },
        { module: "steamlibc", windows: "ucrtbase.dll", linux: "libc.so.6" }
    ]
}
```

```silver
import * from steam_api;
```

The consumer's own `nativeModules` entry is mandatory (`DOCS/254` v1 rule): a
consumed `.qs` needing a custom module fails compilation naming the missing
declaration otherwise.

- Module name is `steam_api` (`mod export steam_api;` in every `src/*.sr`
  file), so consumers keep writing exactly `import * from steam_api;`. This
  library MUST NOT also declare `mod export steam;` or any other module name.
- The native module logical name is `steam` (NOT `steam_api`): it maps to
  `steam_api64.dll` / `libsteam_api.so`, and the bundle module name stays
  `steam_api`. The two names MUST NOT collide.

**Consumer runtime requirements (the SDK, not this library):**

- The Steamworks redistributable library MUST be next to the executable:
  `steam_api64.dll` on Windows (64-bit), `libsteam_api.so` on Linux. The
  consumer ships it; this library does not embed it.
- A `steam_appid.txt` containing the app id MUST sit next to the executable
  during development, or the game must be launched by Steam.
- The user MUST be running the Steam client and own the app.

## 4. Platform matrix (Steamworks runtime)

| OS      | Redistributable            | Location in SDK                    | Status |
|---------|----------------------------|------------------------------------|--------|
| Windows | `steam_api64.dll` (64-bit) | `redistributable_bin/win64/`       | v1 target |
| Windows | `steam_api.dll` (32-bit)   | `redistributable_bin/`             | 32-bit only; out of scope (this library is 64-bit) |
| Linux   | `libsteam_api.so`          | `redistributable_bin/linux64/`     | v1 target |
| macOS   | `libsteam_api.dylib`       | `redistributable_bin/osx/`         | **BLOCKED — see below** |

Rules:

- One universal wrapper body. The `steam` bare name resolves per `--os` target
  to the mapped file, so NO `#on WINDOWS` / `#on LINUX` regions appear around
  imports or calls in library sources. There are never `*_win.sr` files.
- **macOS is blocked, honestly.** The `nativeModules` schema accepts only
  `windows` and `linux` keys (unknown fields are ignored, so a `macos` key is
  silently dropped), and the compiler has no `--os MACOS` target. macOS support
  therefore requires a compiler change (a `macos` key and a Darwin target) —
  it is NOT a library-side problem, and MUST NOT be faked by mapping the Linux
  value. This spec ships Windows + Linux and records the macOS blocker; see
  S11.5.
- Headless / no-Steam MUST degrade gracefully: `init()` returns false and
  `errorText()` names the cause (no Steam client, no app id, license missing) —
  never a crash, never a shell-out. The game keeps running without Steam.
- The library MUST NOT branch on `os.name()`: it is not target-aware on the
  Linux backend (returns an unpatched address int; see `vulkan-silver` S10.4).
  OS differences are the `nativeModules` map and per-OS DATA constants.

## 5. Dependencies

| Dependency | Use | Rule |
|---|---|---|
| Steamworks SDK redistributable | All Steamworks functionality | Downloaded and shipped by the consumer; never vendored into the repo |
| `steamlibc` native module (`memcpy`) | Copy a manual-dispatch callback struct out of Steam's memory into a Silver buffer | Read-only memory copy; no Steamworks logic |
| `DOCS/254` native modules | The only bridge to `steam_api64.dll` / `libsteam_api.so` | No other bridge exists |

`steam_api.qs` is **standalone**: it does not import `vulkan.qs`, `glib.qs`,
`gui.qs`, or any other library. A game that renders through `vulkan.qs` and
uses `steam_api.qs` simply imports both; the two bundles are independent.

## 6. Architecture (layers — built bottom-up)

```text
Silver game
  └─ steam_api.qs public API (S7: Steam + SteamUser/SteamFriends/SteamStats/
  │     SteamLobby/SteamUtils/SteamCallbacks)
        └─ flat C API (steam_api_flat.h) via bare grants from `steam`
             ├─ WINDOWS target → steam_api64.dll PE imports
             └─ LINUX target   → libsteam_api.so ELF dynamic entries (lazy)
                  └─ manual dispatch reads CallbackMsg_t → memcpy (steamlibc)
```

| Layer | Responsibility | Notes |
|---|---|---|
| `Steam` | Init/shutdown, app id, the pump, sub-facade access | Owns the SDK lifecycle; `pump()` drains callbacks |
| `SteamUser` | Steam ID, persona, level, auth ticket, user data folder | 64-bit ID decode (S11.4) |
| `SteamFriends` | Persona, friend list, presence, overlay, rich presence | `void ()` events only |
| `SteamStats` | Achievements + int/float stats + store | Poll after `store()` |
| `SteamLobby` | Create/join/leave, members, data, chat, invites | `void ()` events only |
| `SteamUtils` | App id, overlay state, image size/RGBA | Avatar fetch |
| `SteamCallbacks` | The manual-dispatch callback registry | Dispatches `void ()` handlers |

**Key decision 1 — flat C API, not C++ interfaces.** The SDK exposes C++ COM
interfaces (`ISteamFriends`, `ISteamUserStats`, …) that Silver cannot call.
The SDK also ships `steam_api_flat.h`, a set of `S_API` functions with plain C
linkage that mirror every interface function, e.g.
`SteamAPI_SteamFriends_v018()` returns the interface pointer and
`SteamAPI_ISteamFriends_SetRichPresence(self, key, value)` calls through it.
The flat API is explicitly designed "for binding layers that expose the
Steamworks SDK to languages other than C++." This library binds ONLY these
`SteamAPI_*` exports.

**Key decision 2 — manual callback dispatch, not C++ callbacks.** Steamworks
delivers events by invoking a registered C function pointer
(`STEAM_CALLBACK` / `CCallback`). Silver cannot pass an indirect function
address with arguments, so the library uses the SDK's manual dispatch loop
instead: `SteamAPI_ManualDispatch_RunFrame` + `SteamAPI_ManualDispatch_GetNextCallback`
drains callbacks into a `CallbackMsg_t`, the library switches on
`m_iCallback`, and fires the matching stored `void ()` handler.
`SteamAPI_RunCallbacks` is never called (manual dispatch forbids it). This is
the only way to receive lobby invites, overlay activations, and
achievement/stats callbacks from pure Silver.

## 7. Public API (proposed v1 — names are normative once accepted)

Conventions used below: `construct(...)` is the constructor; every interactive
facade exposes `void ()` event registration (S8); getters are plain methods;
`destroy()` / `shutdown()` (where present) are null-safe and idempotent. No
union types, no explicit-value enums, no generics anywhere. SteamIDs and
interface handles are 64-bit and travel as `int` (S11.4). `double` returns
are suspect in the current compiler (see `vnl` S10.7) — `getStatFloat`
therefore returns an int-scaled value (`getStatFloatScaled`, millionths) in v1
and the raw `double` form is a later fix.

```silver
// Core lifecycle + pump (steam.sr)
class Steam {
    construct();
    bool init();                 // false: no Steam client / bad app id
    bool ready();
    bool isSteamRunning();
    int appID();
    string errorText();
    void pump();                 // RunFrame + drain callbacks; call every frame
    bool shutdown();
    void destroy();

    SteamUser user();
    SteamFriends friends();
    SteamStats stats();
    SteamLobby lobby();
    SteamUtils utils();
    SteamCallbacks callbacks();
}

// User identity (user.sr)
class SteamUser {
    construct();
    int steamID();               // raw 64-bit CSteamID value
    int accountID();             // low 32 bits
    string accountType();        // "individual", "game", "anon", ...
    string universe();           // "public", "beta", "internal", ...
    string personaName();
    int playerLevel();
    string userDataFolder();
    int authTicket();            // opaque handle (0 when unavailable)
    void destroy();
}

// Friends, presence, overlay (friends.sr)
class SteamFriends {
    construct();
    string personaName();
    int friendCount();
    int friendIDAt(int index);
    string friendNameAt(int index);
    string friendStateAt(int index);    // "online" / "offline" / "ingame"
    string friendGameAt(int index);     // friend's rich-presence value
    void activateOverlay(string dialog);    // "", "Friends", "Community", "Players", ...
    bool overlayActive();
    void setRichPresence(string key, string value);
    void clearRichPresence();
    void onOverlayActive(void () handler);
    void onFriendStateChange(void () handler);
    void destroy();
}

// Achievements + stats (stats.sr)
class SteamStats {
    construct();
    bool request();
    bool requestDone();
    int getStatInt(string statName);
    bool setStatInt(string statName, int value);
    int getStatFloatScaled(string statName);   // millionths
    bool setStatFloatScaled(string statName, int millionths);
    bool getAchievement(string achievementName);
    bool setAchievement(string achievementName);
    bool clearAchievement(string achievementName);
    bool store();
    bool stored();
    string achievementAttribute(string achievementName, string attributeName);
    void onAchievementUnlocked(void () handler);
    void onStatsStored(void () handler);
    void destroy();
}

// Lobbies + invites (lobby.sr)
class SteamLobby {
    construct();
    int createLobby(int lobbyType, int maxMembers); // 0 private, 1 friends-only, 2 public, 3 invisible
    bool join(int lobbyID);
    void leave();
    bool joined();
    int lobbyID();
    int memberCount();
    int memberIDAt(int index);
    int ownerID();
    string lobbyData(string key);
    void setLobbyData(string key, string value);
    string memberData(int memberID, string key);
    void setMemberData(string key, string value);
    bool sendChat(string message);
    string chatAt(int index);
    int chatCount();
    bool inviteUser(int steamID);
    void onLobbyCreated(void () handler);
    void onLobbyEntered(void () handler);
    void onLobbyInvite(void () handler);
    void onChatMessage(void () handler);
    void onMemberJoined(void () handler);
    void onMemberLeft(void () handler);
    void destroy();
}

// Utils + avatar images (utils.sr)
class SteamUtils {
    construct();
    int appID();
    int secondsSinceAppActive();
    bool overlayEnabled();
    bool steamInBigPicture();
    bool getImageSize(int imageHandle, int[] width, int[] height);
    bool getImageRGBA(int imageHandle, byte[] rgba, int size);
    void destroy();
}

// Callback registry (callbacks.sr)
class SteamCallbacks {
    construct();
    void onLobbyInvite(void () handler);
    void onOverlayActive(void () handler);
    void onAchievementUnlocked(void () handler);
    void onStatsStored(void () handler);
    void onSteamShutdown(void () handler);
    void destroy();
}
```

The root `Steam` owns the sub-facades so a consumer writes
`steam.friends().setRichPresence(...)`, mirroring the `VnApp` facade pattern.
Each sub-facade is a thin wrapper over one flat interface; all state is
`private`, clamped, and validated in `construct` and setters.

### 7.1 API added beyond the listing (implemented, same conventions)

Everything above is implemented with the listed signatures. These additions
exist because a handler that takes no payload needs somewhere to read it
from, or because a listed feature was not usable without them:

```silver
// Steam
int initCode();                          // ESteamAPIInitResult (-1 before init, 100 = interface missing)
bool restartIfNecessary(int appID);      // SteamAPI_RestartAppIfNecessary
bool subscribed();  string gameLanguage();
void simulateCallback(int callbackID, int[] payload, int payloadBytes); // offline test hook (S9)
// SteamUser
bool loggedOn();  int authTicketSize();  string authTicketHex();  void cancelAuthTicket();
// SteamFriends
int friendGameIDAt(int index);           // app id the friend runs
string nameOf(int steamID);  string stateOf(int steamID);
string richPresenceOf(int steamID, string key);
bool requestUserInformation(int steamID);
int avatarHandle(int steamID, int avatarSize);   // 0 small, 1 medium, 2 large; -1 loading
bool inviteToGame(int steamID, string connectString);
void onAvatarLoaded(void () handler);
int loadedAvatarUser();  int loadedAvatarHandle();
int lastChangedID();  int lastChangeFlags();
// SteamStats
string errorText();  int receiveResult();  int storeResult();
int achievementCount();  string achievementNameAt(int index);
void onStatsReceived(void () handler);
string lastAchievementName();  int lastAchievementProgress();  int lastAchievementMaxProgress();
// SteamLobby
bool acceptInvite();  void openInviteDialog();  int lastResult();
int inviteLobbyID();  int inviteFromID();  bool inviteAccepted();
int chatSenderAt(int index);  int lastMemberID();
// SteamUtils
int imageByteAt(byte[] rgba, int offset);  // byte[] reads are slot-wide (S11.10)
// SteamCallbacks
int callbackCount();  int lastCallbackID();  bool steamShuttingDown();
// free SteamID decoders (any id)
int steamAccountIDOf(int steamID);  int steamInstanceOf(int steamID);
string steamAccountTypeOf(int steamID);  string steamUniverseOf(int steamID);
```

Facades also carry pump-side hooks (`dispatch(...)` on SteamFriends /
SteamStats / SteamLobby, `noteCallback` / `fireFor` on SteamCallbacks). They
are public only because the language has no package-internal methods; games
never need them.

Semantics worth knowing:

- `createLobby` returns the pending `SteamAPICall_t` (0 = not issued); Steam
  enters the new lobby on success, so `onLobbyCreated` is followed by
  `onLobbyEntered`.
- `onLobbyInvite` fires for both `LobbyInvite_t` (an invite arrived:
  `inviteAccepted()` false, ask the player) and `GameLobbyJoinRequested_t`
  (the player accepted in the Steam UI: `inviteAccepted()` true, call
  `acceptInvite()`).
- `onAchievementUnlocked` fires only for real unlocks; progress
  notifications (`m_nMaxProgress > 0`) update `lastAchievementProgress()`
  silently.
- `shutdown()` clears rich presence, leaves the lobby, and cancels the auth
  ticket before `SteamAPI_Shutdown`.
- `setStatFloatScaled` is blocked (S11.10) and returns false with
  `SteamStats.errorText()` set.

Follow-up milestones extend this shape mechanically (one file, one class,
`void ()` events only): P2P networking (`SteamNetworking`), UGC
(`SteamUGC`), screenshots (`SteamScreenshots`), Steam Input
(`SteamInput`), and the Web API auth ticket.

## 8. Naming, events, and style rules

- Follows `SILVER_REASON_OF_EXISTENCE.md` S4 + `REQUIRED_CODE_STYLE.md`:
  1. Machine state is `private` + short (`hUser`, `hPipe`, `iface`, `buf`,
     `lastCode`, handles). Clamp/validate in `construct` and setters.
  2. Every public signature uses full words **including param names**:
     `construct(string achievementName)`, `setStatInt(string statName, int value)`,
     `activateOverlay(string dialog)`, `friendNameAt(int index)`. Only `x`/`y`
     stay short everywhere.
  3. Internal cross-module helpers get a `steam`-prefixed globally-unique bare
     name (the `.qs` bundle merges flat — bare free-function names MUST NOT
     collide with each other or with the `steamlibc` grants). Method names are
     exempt (receiver-typed dispatch).
  4. `for (int i = 0; i < n; i++)`, `i++`, whole-string `==` checks
     (dialog names, presence keys, achievement names, state strings).
- EVENTS: every handler is `void ()` (`DOCS/252`). A facade STORES the handler
  address and invokes it with zero arguments. Handlers read state
  (`lobbyID()` / `memberCount()` / `overlayActive()`) instead of receiving
  payloads.
- CALLBACK DISPATCH: `init()` calls `SteamAPI_ManualDispatch_Init` exactly
  once, immediately after `SteamAPI_Init` succeeds (SDK rule: before any other
  manual-dispatch call). `pump()` then runs
  `SteamAPI_ManualDispatch_RunFrame` once, loops
  `SteamAPI_ManualDispatch_GetNextCallback` until it returns false, dispatches
  each `m_iCallback` to the matching handler, and calls
  `SteamAPI_ManualDispatch_FreeLastCallback` after each. The loop MUST bound
  itself (a hard cap on iterations per pump) so a pathological queue cannot
  wedge the game.
- FALLIBLE SETUP: `init()` returns false with `errorText()` set — never a
  crash, never a bare null. `Steam` is ALWAYS non-null after `construct`.
- TEARDOWN: `shutdown()` / `destroy()` are null-safe + idempotent so partial
  setup + repeat calls are safe. `clearRichPresence()` before shutdown.
- NAMES: no language-name identifiers, no `steam`-prefixed public class names,
  no invented export spellings. The SDK's own `SteamAPI_*` export spellings are
  the one exception (they are the ABI, not Silver identifiers).
- COORDINATES/CHANNELS: not applicable (no rendering), but `r`/`g`/`b`/`a`
  style short channel names are fine if an image helper is added.

## 9. Layout, style, and testing

- Layout inside this folder (project roots stay clean; binaries -> `build/`):

```text
steam_api/
  SPEC.md                     // this file (normative)
  steam_api.srp               // type: quicksilver manifest (+ nativeModules)
  src/                        // one file per facade, every file `mod export steam_api`
    steam_api.sr              // facade: module decl + all flat grants + notes
    steam.sr                  // Steam lifecycle + pump
    user.sr                   // SteamUser + 64-bit ID decode
    friends.sr                // SteamFriends + presence + overlay
    stats.sr                  // SteamStats
    lobby.sr                  // SteamLobby
    utils.sr                  // SteamUtils + avatar images
    callbacks.sr              // SteamCallbacks + CallbackMsg_t decode
  references/STEAM_API.md     // transcribed flat-API tables (no C source)
  examples/steam_demo/        // consumer: demo.srp (imports + nativeModules) + demo.sr
  build/                      // steam_api.qs + demo binaries (never loose elsewhere)
```

- Module rules (same split model as `vulkan-silver` S8):
  - PUBLIC SURFACE: every `src/*.sr` declares `mod export steam_api`, so
    consumers keep writing exactly `import * from steam_api;`. No sibling
    imports: bundle compilation merges all module items flat, so a free
    function, class, or global in any module is visible in every other module
    and consumer. The facade `steam_api.sr` carries no logic — only the module
    declaration, the flat `steam` grants, and the FFI notes.
  - FLAT DISPATCH: cross-module calls resolve by BARE NAME + arity — every
    top-level free-function name MUST stay globally unique across all modules.
    Method names are exempt. Audit before each release.
  - REGIONS: `#on`/`#off` markers are FORBIDDEN in all `src/*.sr` files
    (bundles lex raw; one marker breaks every consumer build). OS-specific
    roots stay in preprocessed consumer sources.
- Silver style (`REQUIRED_CODE_STYLE.md`): `for (int i = 0; i < n; i++)`, `i++`,
  whole-string `==` checks.
- Memory safety: over-allocate callback/struct buffers by one entry;
  `destroy()`/`shutdown()` null-safe and idempotent; out-params are fresh zeroed
  buffers; uninitialized object locals are null and null-receiver
  `valid()`-style guards are safe, so one unconditional teardown block covers
  partial setup.
- Verification (per milestone, same harness style as `vulkan-silver` S8):
  `steam_api.qs` builds; a headless test (no Steam client, `init()` returns
  false, `errorText()` set) checks the degrade path and exits 0; consumer
  sources compile for BOTH `--os WINDOWS` and `--os LINUX`; a Windows run on
  real Steam proves init, rich presence, overlay, one achievement, a lobby
  round-trip, and a friend-list read. Stanza-less binaries link without the
  Steam library (lazy) until a Steam call is reached.
- How the verification runs today:
  1. `cd steam_api && silverc steam_api.srp` -> `build/steam_api.qs`.
  2. `examples/steam_test` (`silverc test.srp --os WINDOWS`): copy
     `build/steam_test.exe` next to a 1.65 `steam_api64.dll` in a folder
     WITHOUT `steam_appid.txt` and run it. 118 checks: the no-app-id degrade
     path (`init()` false, Steam's own reason in `errorText()`), every
     facade inert and null-safe before init, the SteamID / float / i32 /
     bool decoders, and every decoded callback driven through
     `Steam.simulateCallback` with SDK-exact payloads (both packings for
     `LobbyCreated_t`). Exit code = failed checks.
  3. `examples/steam_demo` (`silverc demo.srp`): with no app id it prints
     the reason and exits 0; with `steam_appid.txt` = 480 and Steam running
     it tours every feature (`--achieve`, `--lobby`, `--overlay`,
     `--seconds N`; see the file header).
  4. The `steam_api64.dll` used for tests stays outside the repo (scratch
     folder); consumers ship their own (S3).
  5. `--os LINUX` builds of both consumers type-check under silverc 0.7.9,
     but that compiler still writes a PE file (S11.10), so no ELF has run.
  6. A missing `steam_api64.dll` cannot degrade gracefully: Windows refuses
     to start a PE with an unresolved import before any Silver code runs.
     The degrade path covers "DLL present, Steam/app id/licence missing".

## 10. Roadmap (v1 definition of done)

Status (2026-10-21, SDK 1.65, silverc 0.7.9). "Code complete" means
implemented, compiled into both consumers, and covered by `steam_test`'s
simulated callbacks, but not yet run against a live Steam client.

- [x] M1: `steam_api.srp` (`type: quicksilver` + `nativeModules`) builds
  `build/steam_api.qs`; `references/STEAM_API.md` holds the transcribed flat
  export spellings and callback ids (71 exports, each checked against the
  signed 1.65 DLL).
- [x] M2: Core lifecycle (`Steam.init` / `shutdown` / `pump` / `isSteamRunning`
  / `appID`) + manual-dispatch loop; headless degrade test green (no Steam):
  `steam_test` 118/118 on Windows.
Live Windows run, 2026-10-21 (`steam_demo --achieve --lobby`, app 480,
1.65 DLL, logged-in client): init, persona/SteamID decode/level/language/
user data folder, auth ticket (234 bytes), 18-friend list with states,
stats received, 5 achievements with display names, int + float stat reads,
the 184x184 large avatar's RGBA, ACH_WIN_ONE_GAME unlock -> stored ->
cleared -> stored (account left as found), and a friends-only lobby:
created -> entered -> lobby + member data round trip -> member list -> chat
echoed back through LobbyChatMsg_t + GetLobbyChatEntry -> leave ->
shutdown. Exit 0.

- [~] M3: Rich presence set/clear runs live (no error; not checked on a
  second account's friend list). `activateOverlay` runs live, but a console
  program has no renderer for the overlay to hook, so the overlay itself and
  `GameOverlayActivated_t` still need a windowed consumer (e.g. a vulkan.qs
  game) to prove.
- [x] M4: Achievements + stats live (unlock/clear/store round trip, int and
  float reads, UserStatsReceived/Stored/AchievementStored callbacks).
  `setStatFloatScaled` blocked by the compiler (S11.10).
- [~] M5: Lobby create/enter/data/members/chat/leave live. Invites
  (`inviteUser`, LobbyInvite_t, GameLobbyJoinRequested_t, joining someone
  else's lobby) need a second Steam account; covered by simulated payloads
  only.
- [x] M6: Friend list + avatars live; PersonaStateChange_t drained live.
- [~] M7: Demo consumer runs live on Windows (exit 0); type-checks
  `--os LINUX` but no ELF produced (S11.10).
- [ ] M8+: P2P networking, UGC, screenshots, Steam Input, Web API auth ticket.

## 11. Open questions and language findings (decided — do not re-probe)

1. **Flat C API only.** The C++ interfaces (`ISteamFriends`, `ISteamUserStats`,
   …) are not callable from Silver. The library binds ONLY the `S_API` flat
   functions from `steam_api_flat.h` (`SteamAPI_SteamFriends_v018`,
   `SteamAPI_ISteamFriends_SetRichPresence`, …). The version suffix on each
   accessor is normative per SDK release; transcribe it from the headers into
   `references/STEAM_API.md`. Do not guess it.
2. **Manual dispatch, not C++ callbacks.** Steamworks' normal callback model
   registers a C function pointer; Silver cannot pass an indirect function
   address with arguments. The library therefore uses
   `SteamAPI_ManualDispatch_Init` / `RunFrame` / `GetNextCallback` /
   `FreeLastCallback` / `GetAPICallResult` and NEVER calls
   `SteamAPI_RunCallbacks` (manual dispatch forbids it). Each callback is
   identified by its `m_iCallback` value, transcribed from the headers.
3. **Reading the callback payload needs a memory copy.**
   `SteamAPI_ManualDispatch_GetNextCallback` fills a `CallbackMsg_t` whose
   `m_pubParam` points at the callback struct in Steam's memory. Silver has no
   raw pointer dereference, so the library copies `m_cubParam` bytes out with
   `memcpy` from the `steamlibc` native module (`ucrtbase.dll` on Windows,
   `libc.so.6` on Linux) into a Silver `byte[]`/`int[]` buffer, then decodes
   the struct by hand (the same pattern `vulkan-silver` uses for Vk structs).
   `memcpy(dest, srcAddress, count)` passes the source address inside an
   `int[]` slot (embedded `int[]` values coerce to addresses, per
   `vulkan-silver` S10.5). The exact `CallbackMsg_t` layout is transcribed from
   the headers.
4. **64-bit IDs and interface pointers travel as `int`.** `CSteamID`,
   `SteamAPICall_t`, `HSteamUser`, and every flat interface pointer are 64-bit.
   The wrapper stores them in `int` (pointer-sized, as `vulkan-silver` does for
   `VkInstance`). The `CSteamID` bitfield (32-bit account id, 20-bit instance,
   4-bit type, 8-bit universe) is decoded with shifts/masks into
   `SteamUser.accountID` / `accountType` / `universe`; transcribe the exact
   bitfield from `steamclientpublic.h`. If a probe ever shows `int` is 32-bit,
   switch the carriers to `int64` and update this finding.
5. **macOS is blocked by the toolchain, not the library.** The `nativeModules`
   schema accepts only `windows` and `linux` keys, and there is no `--os MACOS`
   target. `libsteam_api.dylib` therefore cannot be declared. macOS support
   requires a compiler change (a `macos` key + a Darwin target). Do NOT map the
   Linux value as a workaround — it would silently break. Revisit only if the
   compiler gains macOS.
6. **`SteamAPI_InitFlat`, not `SteamAPI_Init` (CORRECTED 2026-10-21).** The
   older assumption here was wrong. In SDK 1.58+ (verified in 1.65)
   `SteamAPI_Init` and `SteamAPI_InitEx` are header inlines over
   `SteamInternal_SteamAPI_Init(versionList, err)`; neither is exported
   (checked in the 1.65 DLL's export table). The export meant for bindings is
   `ESteamAPIInitResult SteamAPI_InitFlat(SteamErrMsg *err)`: 0 OK,
   1 generic, 2 no Steam client, 3 client too old, plus an English message in
   a 1024-byte buffer. `init()` uses it and `errorText()` carries
   `<reason>: <Steam's message>` (e.g. "No appID found. Either launch the
   game from Steam, or put the file steam_appid.txt ..."). InitFlat skips the
   interface-version check, so `init()` also fails (code 100) if any
   accessor returns 0.
7. **`double` returns are suspect.** `vnl` S10.7 records that `double` method
   results are mangled by silverc while `double` parameters/locals are fine.
   `getStatFloat` therefore returns an int-scaled value (`getStatFloatScaled`,
   millionths) in v1; add the raw `double` getter only after the compiler fix.
8. **Inherited language findings** (from `vulkan-silver` S10, do not re-probe):
   no union types; constants are read-only globals (no explicit-value enums —
   use `int` globals); string-index expressions MUST bind to a local first
   (`string ch = s[i];` then use `ch`); do not branch on `os.name()`; indirect
   calls are `void()`-only; oversized read buffers are preferred over exact
   fits; `fs.listDir` has no backend (walk with `fs.entries` + `fs.isDir`).
9. **Steam client dependency.** Without a running Steam client, `init()` MUST
   return false and the game MUST keep running. The library never blocks on
   Steam, never polls forever, and never assumes `init()` succeeded.
10. **silverc 0.7.9 / silveri 0.7.9 FFI findings (probed 2026-10-21 with
    minimal programs against ucrtbase.dll, then confirmed in the real build).**
    - *Fixed-table hijack.* Bare names in the compiler's fixed msvcrt table
      (`memcpy`, `memset`, `malloc`, `strlen`, `strchr`, ...) cannot come from
      a custom module: `import { memcpy } from steamlibc;` compiles, but the
      call fails with "Win32 function 'memcpy' used without importing its
      module". `X as Y` aliases are rejected on bare custom imports ("only
      allowed on win32/linux/mac imports") but ACCEPTED on the prefixed
      forms, which still resolve through `nativeModules`. Hence
      `import { memcpy as steamMemcpy } from win32.steamlibc;` plus the
      `linux.` twin, both unconditional (no `#on` needed; each target
      registers only its own prefix). The PE import table shows
      `ucrtbase.dll!memcpy`.
    - *Linux alias bug.* On `--os LINUX` the alias is recorded, but
      `linuxAllowed()` only accepts plain grants, so the call errors. A plain
      `import { memcpy } from linux.libc;` grant (same `libc.so.6`) fixes it
      and is inert on Windows. Remove it when the compiler counts alias grants.
    - *char\* returns.* `string s = nativeCall(...)` reads a returned
      `const char*` in place, and `"" + s` makes a real copy (verified by
      overwriting and freeing the source afterwards). `steamStr` does this.
    - *No float arguments, no double results.* A `double` argument is never
      loaded into an XMM register (`_fpclass(4.0)` / `(-2.5)` all report +0),
      and a double result is read from RAX (garbage). So
      `SetStatFloat(self, name, float)` cannot be called correctly:
      `setStatFloatScaled` is BLOCKED and returns false rather than storing
      garbage. Float reads work through `float*` out-params
      (`steamFloatMillionths` decodes IEEE-754 single bits). Needs a compiler
      change: classify float/double native arguments into XMM0-3 (Win64)
      or XMM0-7 (SysV).
    - *Returns.* i32 results are zero-extended (`steamI32`), C++ bool
      results only define AL (`steamBool` masks `& 0xFF`).
    - *byte[].* A `byte[]` passes to native code as a dense byte pointer, but
      `b[i]` reads an 8-byte slot at byte offset `8*i` (same as
      vulkan-silver S10.8), so single bytes come from
      `(b[o/8] >> ((o%8)*8)) & 0xFF` (`SteamUtils.imageByteAt`).
    - *Handlers.* Anonymous `void ()` handlers do not capture locals
      ("Undefined variable"). Consumers keep handler state in global boxes
      (`int[] HITS = new int[24];`, `Steam[] DEMO_STEAM = [null];`).
    - *silveri cannot run this library.* Its custom-native calls return
      `null` (`strnlen` from a declared module printed `(null)`), braced bare
      grants are misread as whole-module imports, and `as` aliases do not
      parse. Real Steam calls are therefore impossible under silveri, and the
      S2 "run under both" rule is blocked by the interpreter, not the library.
    - *No ELF from silverc 0.7.9.* `--os LINUX` project builds run the Linux
      import checks (that is how the alias bug surfaced) but still write a PE
      (`MZ`). An actual Linux run needs silverc-rs or a fixed silverc.
    - *Ternary in concatenation.* `"x" + (cond ? "yes" : "no")` printed an
      address; use if/else (or a helper returning string).
    - *`null` in a stack argument is not 0.* Found live:
      `GetAuthSessionTicket(self, buf, 1024, len, null)` returned handle 0
      until the 5th argument (first stack slot on Win64) became a literal
      `0`; then it returned a 234-byte ticket. Pass `0`, never `null`, for
      native pointer arguments past the 4th. (Register arguments were not
      re-probed; the library passes no `null` to native calls at all now.)
    - *Duplicate delivery.* Steam posts `LobbyCreated_t` both as a broadcast
      callback and as the `CreateLobby` call result (`onLobbyCreated` fired
      twice live). SteamLobby drops a repeat of the same outcome for
      `LobbyCreated_t` and `LobbyEnter_t`. `UserStatsStored_t` can also
      arrive more than once per `store()`; `onStatsStored` passes repeats
      through because each one reports a real store result.
11. **Callback struct packing.** Windows uses `#pragma pack(8)`, Linux uses
    `pack(4)`, and `CSteamID` is `pack(1)`. Among the decoded structs only
    `LobbyCreated_t` moves a field (lobby id @8 vs @4), and its size differs
    (16 vs 12), so the decoder chooses by `m_cubParam` and never by OS.
    `CallbackMsg_t` offsets are identical on both (`m_pubParam` @8,
    `m_cubParam` @16). API call results (`SteamAPICallCompleted_t`) are
    copied into our buffer by `GetAPICallResult` with the size Steam
    reported, so they need no memcpy.

## 12. References

- `../SILVER_REASON_OF_EXISTENCE.md`, `../REQUIRED_CODE_STYLE.md`
- `../DOCS/222. qs lib files.md`, `../DOCS/223. spinners library.md`
- `../DOCS/254. native modules.md`, `../DOCS/252. anonymous function parameters.md`,
  `../DOCS/253. preprocessor.md`, `../DOCS/161. ffi imports.md`
- `../vulkan-silver/SPEC.md` — S0/S3/S10 (the `.qs` shape, native modules, and
  the inherited language findings)
- `references/STEAM_API.md` — the transcribed flat-API tables (SDK 1.65)
- Steamworks SDK headers (`public/steam/steam_api.h`,
  `public/steam/steam_api_flat.h`, `public/steam/isteamfriends.h`,
  `public/steam/isteamuserstats.h`, `public/steam/isteammatchmaking.h`,
  `public/steam/isteamutils.h`, `public/steam/steamclientpublic.h`) — read-only
  probe material; grep for values/layouts, transcribe by hand. NEVER write any
  header content into the repo.
- Steamworks documentation:
  https://partner.steamgames.com/doc/sdk/api (flat API, manual dispatch,
  callbacks) and https://partner.steamgames.com/doc/sdk/uploading (shipping the
  redistributable).
