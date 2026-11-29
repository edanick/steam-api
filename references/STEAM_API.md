# Steamworks flat API -- transcribed tables (SDK 1.65)

Hand-checked transcription for `steam_api.qs` (SPEC S0.7). Source: the
Steamworks SDK 1.65 headers and `steam_api.json` (`public/steam/`),
read as probe material only; no header content lives in this repo. Every
name below was also verified as an export of the signed 1.65
`redistributable_bin/win64/steam_api64.dll` (Valve Corp. Authenticode).

Older redistributables lack some accessors (the installed Brawlhalla copy has no
`SteamFriends_v018` / `SteamUtils_v011` / `SteamUserStats_v013` /
`SteamApps_v009`; the CS2 build has no `SteamUtils_v011` / `SteamApps_v009`).
On Windows a missing import stops the executable from starting, so ship the
DLL from the 1.65 SDK; re-check this table when moving to a newer SDK.

## S1. Interface versions (accessor suffixes)

| Interface | Accessor export | Version string |
|---|---|---|
| ISteamUser | `SteamAPI_SteamUser_v023` | `SteamUser023` |
| ISteamFriends | `SteamAPI_SteamFriends_v018` | `SteamFriends018` |
| ISteamUtils | `SteamAPI_SteamUtils_v011` | `SteamUtils011` |
| ISteamUserStats | `SteamAPI_SteamUserStats_v013` | `STEAMUSERSTATS_INTERFACE_VERSION013` |
| ISteamMatchmaking | `SteamAPI_SteamMatchmaking_v009` | `SteamMatchMaking009` |
| ISteamApps | `SteamAPI_SteamApps_v009` | `STEAMAPPS_INTERFACE_VERSION009` |

`SteamAPI_Init` is NOT an export since SDK 1.58: it is a header inline over
`SteamInternal_SteamAPI_Init(versions, err)`. Flat bindings use
`SteamAPI_InitFlat` (no interface-version check; the accessors above return
0 when the client lacks a version, which `Steam.init()` reports).

## S2. Bound exports (71)

`self` is the interface pointer from the accessor. `CSteamID` / `uint64`
parameters and returns travel by value as one 64-bit integer.
`const char *` returns point into Steam-owned memory (copy immediately).

| Export | Returns | Parameters | Async result |
|---|---|---|---|
| `SteamAPI_GetHSteamPipe` | `HSteamPipe (int32)` | -- |  |
| `SteamAPI_GetHSteamUser` | `HSteamUser (int32)` | -- |  |
| `SteamAPI_ISteamApps_BIsSubscribed` | `bool` | `self` |  |
| `SteamAPI_ISteamApps_GetCurrentGameLanguage` | `const char *` | `self` |  |
| `SteamAPI_ISteamFriends_ActivateGameOverlay` | `void` | `self, const char * pchDialog` |  |
| `SteamAPI_ISteamFriends_ActivateGameOverlayInviteDialog` | `void` | `self, CSteamID steamIDLobby` |  |
| `SteamAPI_ISteamFriends_ClearRichPresence` | `void` | `self` |  |
| `SteamAPI_ISteamFriends_GetFriendByIndex` | `CSteamID` | `self, int iFriend, int iFriendFlags` |  |
| `SteamAPI_ISteamFriends_GetFriendCount` | `int` | `self, int iFriendFlags` |  |
| `SteamAPI_ISteamFriends_GetFriendGamePlayed` | `bool` | `self, CSteamID steamIDFriend, FriendGameInfo_t * pFriendGameInfo` |  |
| `SteamAPI_ISteamFriends_GetFriendPersonaName` | `const char *` | `self, CSteamID steamIDFriend` |  |
| `SteamAPI_ISteamFriends_GetFriendPersonaState` | `EPersonaState` | `self, CSteamID steamIDFriend` |  |
| `SteamAPI_ISteamFriends_GetFriendRichPresence` | `const char *` | `self, CSteamID steamIDFriend, const char * pchKey` |  |
| `SteamAPI_ISteamFriends_GetLargeFriendAvatar` | `int` | `self, CSteamID steamIDFriend` |  |
| `SteamAPI_ISteamFriends_GetMediumFriendAvatar` | `int` | `self, CSteamID steamIDFriend` |  |
| `SteamAPI_ISteamFriends_GetPersonaName` | `const char *` | `self` |  |
| `SteamAPI_ISteamFriends_GetSmallFriendAvatar` | `int` | `self, CSteamID steamIDFriend` |  |
| `SteamAPI_ISteamFriends_InviteUserToGame` | `bool` | `self, CSteamID steamIDFriend, const char * pchConnectString` |  |
| `SteamAPI_ISteamFriends_RequestUserInformation` | `bool` | `self, CSteamID steamIDUser, bool bRequireNameOnly` |  |
| `SteamAPI_ISteamFriends_SetRichPresence` | `bool` | `self, const char * pchKey, const char * pchValue` |  |
| `SteamAPI_ISteamMatchmaking_CreateLobby` | `SteamAPICall_t` | `self, ELobbyType eLobbyType, int cMaxMembers` | LobbyCreated_t |
| `SteamAPI_ISteamMatchmaking_GetLobbyChatEntry` | `int` | `self, CSteamID steamIDLobby, int iChatID, CSteamID * pSteamIDUser, void * pvData, int cubData, EChatEntryType * peChatEntryType` |  |
| `SteamAPI_ISteamMatchmaking_GetLobbyData` | `const char *` | `self, CSteamID steamIDLobby, const char * pchKey` |  |
| `SteamAPI_ISteamMatchmaking_GetLobbyMemberByIndex` | `CSteamID` | `self, CSteamID steamIDLobby, int iMember` |  |
| `SteamAPI_ISteamMatchmaking_GetLobbyMemberData` | `const char *` | `self, CSteamID steamIDLobby, CSteamID steamIDUser, const char * pchKey` |  |
| `SteamAPI_ISteamMatchmaking_GetLobbyOwner` | `CSteamID` | `self, CSteamID steamIDLobby` |  |
| `SteamAPI_ISteamMatchmaking_GetNumLobbyMembers` | `int` | `self, CSteamID steamIDLobby` |  |
| `SteamAPI_ISteamMatchmaking_InviteUserToLobby` | `bool` | `self, CSteamID steamIDLobby, CSteamID steamIDInvitee` |  |
| `SteamAPI_ISteamMatchmaking_JoinLobby` | `SteamAPICall_t` | `self, CSteamID steamIDLobby` | LobbyEnter_t |
| `SteamAPI_ISteamMatchmaking_LeaveLobby` | `void` | `self, CSteamID steamIDLobby` |  |
| `SteamAPI_ISteamMatchmaking_SendLobbyChatMsg` | `bool` | `self, CSteamID steamIDLobby, const void * pvMsgBody, int cubMsgBody` |  |
| `SteamAPI_ISteamMatchmaking_SetLobbyData` | `bool` | `self, CSteamID steamIDLobby, const char * pchKey, const char * pchValue` |  |
| `SteamAPI_ISteamMatchmaking_SetLobbyMemberData` | `void` | `self, CSteamID steamIDLobby, const char * pchKey, const char * pchValue` |  |
| `SteamAPI_ISteamUserStats_ClearAchievement` | `bool` | `self, const char * pchName` |  |
| `SteamAPI_ISteamUserStats_GetAchievement` | `bool` | `self, const char * pchName, bool * pbAchieved` |  |
| `SteamAPI_ISteamUserStats_GetAchievementDisplayAttribute` | `const char *` | `self, const char * pchName, const char * pchKey` |  |
| `SteamAPI_ISteamUserStats_GetAchievementName` | `const char *` | `self, uint32 iAchievement` |  |
| `SteamAPI_ISteamUserStats_GetNumAchievements` | `uint32` | `self` |  |
| `SteamAPI_ISteamUserStats_GetStatFloat` | `bool` | `self, const char * pchName, float * pData` |  |
| `SteamAPI_ISteamUserStats_GetStatInt32` | `bool` | `self, const char * pchName, int32 * pData` |  |
| `SteamAPI_ISteamUserStats_RequestUserStats` | `SteamAPICall_t` | `self, CSteamID steamIDUser` | UserStatsReceived_t |
| `SteamAPI_ISteamUserStats_SetAchievement` | `bool` | `self, const char * pchName` |  |
| `SteamAPI_ISteamUserStats_SetStatInt32` | `bool` | `self, const char * pchName, int32 nData` |  |
| `SteamAPI_ISteamUserStats_StoreStats` | `bool` | `self` |  |
| `SteamAPI_ISteamUser_BLoggedOn` | `bool` | `self` |  |
| `SteamAPI_ISteamUser_CancelAuthTicket` | `void` | `self, HAuthTicket hAuthTicket` |  |
| `SteamAPI_ISteamUser_GetAuthSessionTicket` | `HAuthTicket` | `self, void * pTicket, int cbMaxTicket, uint32 * pcbTicket, const SteamNetworkingIdentity * pSteamNetworkingIdentity` |  |
| `SteamAPI_ISteamUser_GetPlayerSteamLevel` | `int` | `self` |  |
| `SteamAPI_ISteamUser_GetSteamID` | `CSteamID` | `self` |  |
| `SteamAPI_ISteamUser_GetUserDataFolder` | `bool` | `self, char * pchBuffer, int cubBuffer` |  |
| `SteamAPI_ISteamUtils_GetAppID` | `uint32` | `self` |  |
| `SteamAPI_ISteamUtils_GetImageRGBA` | `bool` | `self, int iImage, uint8 * pubDest, int nDestBufferSize` |  |
| `SteamAPI_ISteamUtils_GetImageSize` | `bool` | `self, int iImage, uint32 * pnWidth, uint32 * pnHeight` |  |
| `SteamAPI_ISteamUtils_GetSecondsSinceAppActive` | `uint32` | `self` |  |
| `SteamAPI_ISteamUtils_IsOverlayEnabled` | `bool` | `self` |  |
| `SteamAPI_ISteamUtils_IsSteamInBigPictureMode` | `bool` | `self` |  |
| `SteamAPI_InitFlat` | `ESteamAPIInitResult` | `SteamErrMsg *pOutErrMsg (char[1024])` |  |
| `SteamAPI_IsSteamRunning` | `bool` | -- |  |
| `SteamAPI_ManualDispatch_FreeLastCallback` | `void` | `HSteamPipe hSteamPipe` |  |
| `SteamAPI_ManualDispatch_GetAPICallResult` | `bool` | `HSteamPipe hSteamPipe, SteamAPICall_t hSteamAPICall, void *pCallback, int cubCallback, int iCallbackExpected, bool *pbFailed` |  |
| `SteamAPI_ManualDispatch_GetNextCallback` | `bool` | `HSteamPipe hSteamPipe, CallbackMsg_t *pCallbackMsg` |  |
| `SteamAPI_ManualDispatch_Init` | `void` | -- |  |
| `SteamAPI_ManualDispatch_RunFrame` | `void` | `HSteamPipe hSteamPipe` |  |
| `SteamAPI_RestartAppIfNecessary` | `bool` | `uint32 unOwnAppID` |  |
| `SteamAPI_Shutdown` | `void` | -- |  |
| `SteamAPI_SteamApps_v009` | `ISteamApps *` | -- |  |
| `SteamAPI_SteamFriends_v018` | `ISteamFriends *` | -- |  |
| `SteamAPI_SteamMatchmaking_v009` | `ISteamMatchmaking *` | -- |  |
| `SteamAPI_SteamUserStats_v013` | `ISteamUserStats *` | -- |  |
| `SteamAPI_SteamUser_v023` | `ISteamUser *` | -- |  |
| `SteamAPI_SteamUtils_v011` | `ISteamUtils *` | -- |  |

Deliberately NOT bound: `SteamAPI_RunCallbacks` (forbidden with manual
dispatch), `SteamAPI_ISteamUserStats_SetStatFloat` (needs a float in XMM2,
SPEC S11.10), and everything outside the v1 scope (S1 non-goals).

## S3. Callback ids (`k_iCallback`)

Bases: `k_iSteamUserCallbacks` 100, `k_iSteamFriendsCallbacks` 300,
`k_iSteamMatchmakingCallbacks` 500, `k_iSteamUtilsCallbacks` 700,
`k_iSteamUserStatsCallbacks` 1100.

| Id | Struct | Decoded by |
|---|---|---|
| 304 | `PersonaStateChange_t` | SteamFriends (onFriendStateChange) |
| 331 | `GameOverlayActivated_t` | SteamFriends + SteamCallbacks (onOverlayActive) |
| 333 | `GameLobbyJoinRequested_t` | SteamLobby + SteamCallbacks (onLobbyInvite, accepted) |
| 334 | `AvatarImageLoaded_t` | SteamFriends (onAvatarLoaded) |
| 503 | `LobbyInvite_t` | SteamLobby + SteamCallbacks (onLobbyInvite) |
| 504 | `LobbyEnter_t` | SteamLobby (onLobbyEntered); also a JoinLobby call result |
| 505 | `LobbyDataUpdate_t` | counted only |
| 506 | `LobbyChatUpdate_t` | SteamLobby (onMemberJoined / onMemberLeft) |
| 507 | `LobbyChatMsg_t` | SteamLobby (onChatMessage) |
| 513 | `LobbyCreated_t` | SteamLobby (onLobbyCreated); CreateLobby call result |
| 703 | `SteamAPICallCompleted_t` | Steam.pump (resolves call results) |
| 704 | `SteamShutdown_t` | SteamCallbacks (onSteamShutdown) |
| 1101 | `UserStatsReceived_t` | SteamStats (onStatsReceived); RequestUserStats result |
| 1102 | `UserStatsStored_t` | SteamStats + SteamCallbacks (onStatsStored) |
| 1103 | `UserAchievementStored_t` | SteamStats + SteamCallbacks (onAchievementUnlocked) |

## S4. Struct layouts (byte offsets)

Callback structs are `#pragma pack(8)` on Windows (`VALVE_CALLBACK_PACK_LARGE`)
and `#pragma pack(4)` on Linux/macOS (`VALVE_CALLBACK_PACK_SMALL`).
`CSteamID` itself is `#pragma pack(1)` (alignment 1). Win / Lin columns give
offsets; the size row gives `m_cubParam` per OS.

`CallbackMsg_t` (same on both): `m_hSteamUser` int32 @0, `m_iCallback` int32
@4, `m_pubParam` uint8* @8, `m_cubParam` int32 @16; size 24 (Win) / 20 (Lin).

| Struct | Field | Type | Win | Lin |
|---|---|---|---|---|
| PersonaStateChange_t (16 / 12) | m_ulSteamID | uint64 | 0 | 0 |
| | m_nChangeFlags | int | 8 | 8 |
| GameOverlayActivated_t (12 / 12) | m_bActive | uint8 | 0 | 0 |
| | m_bUserInitiated | bool | 1 | 1 |
| | m_nAppID | AppId_t | 4 | 4 |
| | m_dwOverlayPID | uint32 | 8 | 8 |
| GameLobbyJoinRequested_t (16 / 16) | m_steamIDLobby | CSteamID | 0 | 0 |
| | m_steamIDFriend | CSteamID | 8 | 8 |
| AvatarImageLoaded_t (20 / 20) | m_steamID | CSteamID | 0 | 0 |
| | m_iImage | int | 8 | 8 |
| | m_iWide | int | 12 | 12 |
| | m_iTall | int | 16 | 16 |
| LobbyInvite_t (24 / 24) | m_ulSteamIDUser | uint64 | 0 | 0 |
| | m_ulSteamIDLobby | uint64 | 8 | 8 |
| | m_ulGameID | uint64 | 16 | 16 |
| LobbyEnter_t (24 / 20) | m_ulSteamIDLobby | uint64 | 0 | 0 |
| | m_rgfChatPermissions | uint32 | 8 | 8 |
| | m_bLocked | bool | 12 | 12 |
| | m_EChatRoomEnterResponse | uint32 | 16 | 16 |
| LobbyChatUpdate_t (32 / 28) | m_ulSteamIDLobby | uint64 | 0 | 0 |
| | m_ulSteamIDUserChanged | uint64 | 8 | 8 |
| | m_ulSteamIDMakingChange | uint64 | 16 | 16 |
| | m_rgfChatMemberStateChange | uint32 | 24 | 24 |
| LobbyChatMsg_t (24 / 24) | m_ulSteamIDLobby | uint64 | 0 | 0 |
| | m_ulSteamIDUser | uint64 | 8 | 8 |
| | m_eChatEntryType | uint8 | 16 | 16 |
| | m_iChatID | uint32 | 20 | 20 |
| **LobbyCreated_t (16 / 12)** | m_eResult | EResult | 0 | 0 |
| | **m_ulSteamIDLobby** | uint64 | **8** | **4** |
| SteamAPICallCompleted_t (16 / 16) | m_hAsyncCall | SteamAPICall_t | 0 | 0 |
| | m_iCallback | int | 8 | 8 |
| | m_cubParam | uint32 | 12 | 12 |
| UserStatsReceived_t (24 / 20) | m_nGameID | uint64 | 0 | 0 |
| | m_eResult | EResult | 8 | 8 |
| | m_steamIDUser | CSteamID | 12 | 12 |
| UserStatsStored_t (16 / 12) | m_nGameID | uint64 | 0 | 0 |
| | m_eResult | EResult | 8 | 8 |
| UserAchievementStored_t (152 / 148) | m_nGameID | uint64 | 0 | 0 |
| | m_bGroupAchievement | bool | 8 | 8 |
| | m_rgchAchievementName | char[128] | 9 | 9 |
| | m_nCurProgress | uint32 | 140 | 140 |
| | m_nMaxProgress | uint32 | 144 | 144 |
| FriendGameInfo_t (out-param) | m_gameID | CGameID (app id = low 24 bits) | 0 | 0 |

`LobbyCreated_t` is the only decoded struct whose field offsets differ; the
decoder picks the layout from the payload size (16 -> Win, 12 -> Lin), so the
library never needs to know the target OS.

## S5. Enums and constants used

| Name | Value |
|---|---|
| ESteamAPIInitResult OK / FailedGeneric / NoSteamClient / VersionMismatch | 0 / 1 / 2 / 3 |
| `k_cchMaxSteamErrMsg` (SteamErrMsg buffer) | 1024 |
| EResult `k_EResultOK` | 1 |
| ELobbyType Private / FriendsOnly / Public / Invisible / PrivateUnique | 0 / 1 / 2 / 3 / 4 |
| EChatRoomEnterResponse Success | 1 |
| EChatMemberStateChange Entered / Left / Disconnected / Kicked / Banned | 0x1 / 0x2 / 0x4 / 0x8 / 0x10 |
| EChatEntryType ChatMsg | 1 |
| EFriendFlags Immediate ("regular" friend) | 0x04 |
| EPersonaState Offline .. Invisible | 0 offline, 1 online, 2 busy, 3 away, 4 snooze, 5 looking to trade, 6 looking to play, 7 invisible |
| EAccountType | 0 invalid, 1 individual, 2 multiseat, 3 gameserver, 4 anon gameserver, 5 pending, 6 content server, 7 clan, 8 chat, 9 console user, 10 anon user |
| EUniverse | 0 invalid, 1 public, 2 beta, 3 internal, 4 dev |

## S6. CSteamID bitfield (little-endian `uint64`)

| Bits | Field |
|---|---|
| 0-31 | m_unAccountID |
| 32-51 | m_unAccountInstance (1 = desktop user) |
| 52-55 | m_EAccountType |
| 56-63 | m_EUniverse |

Check value: `76561197960287930` = account 22202, instance 1, individual,
public.

## S7. Achievement display attributes

`GetAchievementDisplayAttribute(name, key)` keys: `"name"`, `"desc"`,
`"hidden"` ("0"/"1").
