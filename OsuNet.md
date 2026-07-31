OsuNet is the core library that allows you to send API requests to the [osu!api v1][osuapi].


## Installation

### via NuGet Package Manager

```powershell
PM> Install-Package OsuNet
```


### via .NET CLI

```bash
dotnet add package OsuNet
```


## Usage Example

Before you can start using the library, you must obtain a [token](https://osu.ppy.sh/p/api/). You can also log in to your Osu account in advance.

**Example:**
```cs
using System;
using System.Linq;
using System.Net.Http;
using OsuNet;
using OsuNet.Models;
using OsuNet.Models.Options;

public class Program {
    private static readonly OsuApi api = new OsuApi("YOUR_TOKEN");

    static async Task Main(string[] args) {
        Console.Write("Enter BeatmapId: ");
        string input = Console.ReadLine();

        if (!ulong.TryParse(input, out ulong beatmapId)) {
            Console.WriteLine("Error: Invalid BeatmapId. Please enter a valid positive integer.");
            return;
        }

        Beatmap beatmap = (await api.Beatmaps.GetBeatmapsAsync(new GetBeatmapsOptions() {
            BeatmapId = beatmapId
        })).FirstOrDefault();

        if (beatmap is null) {
            Console.WriteLine("Beatmap not found.");
            return;
        }

        Console.WriteLine(beatmap.Title);
        Console.WriteLine(beatmap.GetThumbnail()); // Returns a link to the thumbnail of the beatmap.
    }
}
```


## Additional information

You might find yourself in a situation where you want to retrieve top scores and map information.  
Since map data isn't included in the score details, you can make a second request, this time to fetch the beatmap itself.

**Example:**

```cs
ulong beatmapId = 1;
BeatmapMode mode = 0;

Score[] scores = await api.Scores.GetScoresAsync(new GetScoresOptions() {
    BeatmapId = beatmapId,
    Mode = mode
});

Beatmap beatmap = (await api.Beatmaps.GetBeatmapsAsync(new GetBeatmapsOptions() {
    BeatmapId = map
})).FirstOrDefault();


Console.WriteLine(beatmap.Title);
Console.WriteLine(scores[0].Username);
Console.WriteLine(scores[0].TotalScore);
```

[osuapi]: https://github.com/ppy/osu-api/wiki