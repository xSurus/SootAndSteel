# Soot & Steel

![Soot & Steel Key Art](Src/Assets/TitleB.png)

**[Watch Gameplay Trailer (YouTube)](https://www.youtube.com/watch?v=7cGiY-7hZrk)** | **[Play on itch.io](https://olliesara.itch.io/soot-steel)** | **[Controls & Gameplay Guide](GameInstructions.md)**

## Overview

**Soot & Steel** is a 1 to 4 player cooperative top-down survival and train defense game built for the **ETH Zurich Game Programming Lab 2026** (Team Snow). Players work together aboard an iron locomotive charging through a frozen wasteland: stoking the coal engine, regulating train speed, forging standard and heavy cannon ammunition at anvils, aiming and firing the cannon against Siberian raiders, and repairing damaged walls before the train freezes or runs out of fuel.

## Awards & Showcase

- **1st Place (Audience Award)** out of 15 teams at the ETH Zurich Game Technology Center Showcase (2026)
- **3rd Place (Jury Award, Studio Gobo)** at the ETH Zurich Game Technology Center Showcase (2026)
- Presented live at **Gamescom, Cologne**

## Architecture & Engineering

- **Stack:** C# (.NET 9.0), MonoGame 3.8 (DesktopGL), Aether.Physics2D, Gum UI, FMOD (`FmodForFoxes`), and NUnit (`Tests/Tests.csproj`)
- **Ownership (Alexander Schlieper):** Game design, core engine systems, and gameplay mechanics across the 6-person team
- **Repository layout:**
  - `Src/`: Core MonoGame game project (`Src/Gamelab.csproj`), entities, stations, AI, UI, and assets
  - `Tests/`: NUnit automated test suite (`Tests/Tests.csproj`)
  - `GameInstructions.md`: Full gamepad/keyboard controls, crafting recipes, station guide, and win/lose rules

## Build, Run & Test

Prerequisites: [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) and [Git LFS](https://git-lfs.com/) (required to fetch game assets and native FMOD audio binaries).

```bash
# Ensure Git LFS assets and audio libraries are checked out
git lfs pull

# Build the solution
dotnet build Gamelab.sln

# Run the game
dotnet run --project Src/Gamelab.csproj

# Run unit tests
dotnet test Tests/Tests.csproj
```

See [GameInstructions.md](GameInstructions.md) for full controls (gamepad primary, keyboard debug supported), crafting recipes, and station mechanics.

## Team Snow

Oliver Saravanja, Alexander Schlieper, Cashen Adkins, Alexander Staikov, Sangbeom Park, and Nicolas Stucki.

## Asset Credits

Frosted screen effect by [ScratchBattles](https://squaremeapixel.itch.io/frosted-screen-effect). All other in-game art, audio, logo work, and trailer footage were created by Team Snow.
