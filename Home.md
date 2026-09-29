[OsuNet][osunet] is a C# library for interacting with the [osu!api v1][osuapi]. It provides convenient, type-safe access to osu! game data, including information on beatmaps, users, scores, multiplayer matches, and replays.


## Key Features

- Retrieving beatmap information
- Retrieving user information
- Retrieving a user's top scores
- Retrieving a user's recent plays
- Retrieving score information for a beatmap
- Retrieving multiplayer match information
- Retrieving replay information 
- Decode replays (needs [OsuNet.Replays][osunet.replays])
- Build .osr files from API data (needs [OsuNet.Replays][osunet.replays])


## Project structure

```
src/
├── Directory.Build.props          # General build settings
├── OsuNet/                        # Core API library
│   ├── Abstractions/
│   │   ├── IApiRequester.cs
│   │   ├── IBeatmapModule.cs
│   │   ├── IMultiplayerModule.cs
│   │   ├── IReplayModule.cs
│   │   ├── IScoresModule.cs
│   │   ├── IUserModule.cs
│   │   └── IOsuApi.cs
│   ├── Converters/                # JSON converters
│   │   ├── MatchInfoConverter.cs
│   │   ├── OsuBoolConverter.cs
│   │   └── OsuDateTimeConverter.cs
│   ├── Enums/
│   │   ├── ApproveStatus.cs
│   │   ├── BeatmapMode.cs
│   │   ├── Genre.cs
│   │   ├── Language.cs
│   │   ├── Mods.cs
│   │   ├── Scoring.cs
│   │   ├── Team.cs
│   │   └── TeamType.cs
│   ├── Extensions/
│   │   ├── BeatmapExtension.cs
│   │   ├── ScoreExtension.cs
│   │   ├── ScoreInfoExtension.cs
│   │   ├── UserBestExtension.cs
│   │   ├── UserExtension.cs
│   │   └── UserRecentExtension.cs
│   ├── Models/
│   │   ├── Info/
│   │   │   ├── EventInfo.cs
│   │   │   ├── GameInfo.cs
│   │   │   ├── MatchInfo.cs
│   │   │   └── ScoreInfo.cs
│   │   ├── Options/                    # Query options
│   │   │   ├── GetBeatmapsOptions.cs
│   │   │   ├── GetMatchOptions.cs
│   │   │   ├── GetReplayOptions.cs
│   │   │   ├── GetScoresOptions.cs
│   │   │   ├── GetUserBestOptions.cs
│   │   │   ├── GetUserOptions.cs
│   │   │   └── GetUserRecentOptions.cs
│   │   ├── Beatmap.cs
│   │   ├── Match.cs
│   │   ├── Replay.cs
│   │   ├── Score.cs
│   │   ├── User.cs
│   │   ├── UserBest.cs
│   │   └── UserRecent.cs
│   ├── Modules/
│   │   ├── BeatmapsModule.cs
│   │   ├── MultiplayerModule.cs
│   │   ├── ReplayModule.cs
│   │   ├── ScoresModule.cs
│   │   └── UserModule.cs
│   ├── Utils/
│   │   └── QueryBuilder.cs
│   ├── OsuApi.cs                  # Main API class
│   ├── OsuApiRequester.cs
│   └── OsuNet.csproj
└── OsuNet.Replays/                # Additional library for working with replays
    ├── Abstractions/
    │   └── IOsuOsrService.cs
    ├── Enums/                     # Keys for different gamemodes
    │   ├── CatchKeys.cs
    │   ├── ManiaKeys.cs
    │   ├── OsuKeys.cs
    │   └── TaikoKeys.cs
    ├── Extensions/
    │   ├── OsuApiExtensions.cs
    │   └── ReplayExtensions.cs
    ├── Models/
    │   ├── ReplayData.cs
    │   └── ReplayFrame.cs
    ├── Services/
    │   └── OsuOsrService.cs
    ├── Utils/
    │   ├── CryptoHelper.cs
    │   ├── SerializationWriter.cs
    │   ├── Enums/
    │   └── SevenZip/
    └── OsuNet.Replays.csproj
```

[osuapi]: https://github.com/ppy/osu-api/wiki
[osunet]: https://github.com/WhiteCat0834/OsuNet
[osunet.replays]: https://github.com/WhiteCat0834/OsuNet/wiki/OsuNet.Replays