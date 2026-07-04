OsuNet is the core library that allows you to send API requests to the [osu!api v1](https://github.com/ppy/osu-api/wiki).


## Installation

### via NuGet Package Manager

```powershell
PM> Install-Package OsuNet
```


### via .NET CLI

```bash
dotnet add package OsuNet
```


### via PackageReference in .csproj

```xml
<PackageReference Include="OsuNet" Version="3.1.0" />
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

        Beatmap beatmap = (await api.GetBeatmapsAsync(new GetBeatmapsOptions() {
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
