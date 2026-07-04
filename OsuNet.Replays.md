OsuNet.Replays is an add-on package for OsuNet that enables working with replays, build .osr files, and decoding replays.


## Installation

### via NuGet Package Manager

```powershell
PM> Install-Package OsuNet.Replays
```

### via .NET CLI

```bash
dotnet add package OsuNet.Replays
```


## Usage Example

> [!IMPORTANT]
> To use OsuNet.Replays, you must include `OsuNet.Replays.Extensions` namespace:
> ```cs
> using OsuNet.Replays.Extensions;
> ```


### Replay decode:

```cs
using OsuNet;
using OsuNet.Replays.Extensions;


// Get Replay
OsuApi api = new OsuApi("YOUR_TOKEN");

Replay replay = await api.GetReplayAsync(new GetReplayOptions() {
    BeatmapId = 75,
    User = "WhiteCat0834"
});

// Decode Replay
ReplayData data = await replay.DecodeAsync();

Console.WriteLine($"Count of frames: {data.ReplayFrames.Count}");
Console.WriteLine($"Seed: {data.Seed}");

foreach (var frame in data.ReplayFrames.Take(10)) {
    Console.WriteLine($"Time: {frame.Time}ms, Position: ({frame.X}, {frame.Y})");
}
```


### Build .osr file:

There are two ways to build an .osr file. They differ very little, but I recommend using the first method.

#### First ways:

```cs
using OsuNet;
using OsuNet.Replays.Extensions;

OsuApi api = new OsuApi("YOUR_TOKEN");
IOsuOsrService osrService = api.CreateOsuOsrService();

byte[] osrBytes = await osrService.GetOsrByteAsync(new GetReplayOptions()
{
    BeatmapId = 75,
    User = "WhiteCat0834"
});

// Save as file
await File.WriteAllBytesAsync("replay.osr", osrBytes);
```
This ways is recommended.


#### Second way:

```cs
using OsuNet;
using OsuNet.Replays.Extensions;

OsuApi api = new OsuApi("YOUR_TOKEN");

byte[] osrBytes = await api.GetOsrByteAsync(new GetReplayOptions()
{
    BeatmapId = 75,
    User = "WhiteCat0834"
});

// Save as file
await File.WriteAllBytesAsync("replay.osr", osrBytes);
```


> [!CAUTION]
> Keep in mind the request limit for replays! (maximum of 10 replays per minute)  
> If you need more requests, please pay attention to this [message](https://github.com/ppy/osu-api/wiki#terms-of-use)

