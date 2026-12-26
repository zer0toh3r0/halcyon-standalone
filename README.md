# GRIDLOCK '02 / HALCYON

**Island edition 2087 + The Archive 2002**  
Windows 10 / 11 · x86-64 · OpenGL 4.1

[Download for Windows](https://github.com/zer0toh3r0/halcyon/releases/download/v1.2.2/GRIDLOCK-02-Halcyon-v1.2.2-Windows.zip) · [Live site](https://zer0toh3r0.github.io/halcyon/) · [Play guide](README.txt) · [Technical notes](HALCYON.md)

![Lantern Row at night](docs/assets/hero-lantern.jpg)

A neon open-world night city and a second open city from 2002, in one executable.

**GRIDLOCK '02 / HALCYON** is a HALCYON edition of the public-domain GRIDLOCK '02. Halcyon stays dark: the clock runs from 8 PM to 4:59 AM, with rain, fog, the night market and midnight turnover still moving. The Archive is a second city with its own day and night, jobs, traffic, garage, turf and subway. Cross the teal Archive Line on foot to travel between them; your character, money, equipment, phone, crew, Hustle stock, reputation and global records come with you.

## What’s in the night

- **A city after dark.** Twelve districts, twelve public doorways, a working subway and fast travel from the map. Open the map with **M** (the comma key on AZERTY), press **T**, choose a stop and travel on foot. Look for star markers and lit door frames.
- **Two cities, shared and local state.** The two cities share your character, money, equipment, phone, crew, reputation and global records; story progress, garages, stunts, race records, map pins, damage, clocks and weather stay with their own city.
- **Crews and turf wars.** Rival crews can contest a corner while you watch. Each side calls a backup car; police can respond, and traffic, damage and surviving members change what arrives.
- **Quay 87 flight deck.** Take the lit ramp on the carrier off Blackwater’s south shore. Board any of seven jets with **F** and launch from the deck. Fly free or press **R** for a guided return.
- **The Halcyon Night Loop.** Seventeen street entrances, HEADHUNT contracts on the IFONE, waves and trains. Pick up paid work after dark, clear a wave and catch the next train to keep going.
- **Nightlife and venues.** Step through a lit doorway into Pulse, Velvet, Night Owl, Nest, Eden, Ironworks and more. Dance, rest, eat, train or play the arcade.
- **Cars, bikes, skateboards and weapons.** Drive, ride, kick the skateboard on with **G**, or go first-person on foot in Halcyon. Street weapons run from fists to the rail gun.

## Run the game

1. Download the Windows ZIP and extract it.
2. Run `gridlock.exe` from the Halcyon folder. The game itself needs only this executable.
3. The first launch compiles shaders and builds the procedural city — give it time. No installer, account or extra assets are needed.
4. Requires Windows 10/11 (x86-64) and a graphics driver with **OpenGL 4.1**. For a lighter render, try **Performance** in Options.

The save profile is at `%APPDATA%\GRIDLOCK 02 Halcyon\save.txt`. See [README.txt](README.txt) for the full play guide and controls.

![Needle tower over Spire Core](docs/assets/spire-needle.jpg)

## Build from source

The source is `gridlock.cpp`. To rebuild with MinGW-w64 POSIX, run this in the Halcyon folder:

```sh
g++ -std=c++17 -O2 --param=ggc-min-expand=32 -Wa,-mbig-obj gridlock.cpp -o gridlock.exe -static -mwindows -Wl,--stack,16777216 -lopengl32 -lgdi32 -lgdiplus -lole32 -lavrt -lwinmm -ld3d11 -ldxgi
```

See [HALCYON.md](HALCYON.md) for the city survey, technical notes and known limitations.

## Screenshots

![The Archive, Midtown 2002](docs/assets/archive-42.jpg)

![Kite 09 over Halcyon at night](docs/assets/quay87-kite.jpg)

![Night Loop platform](docs/assets/night-loop.jpg)

## License and credits

The original GRIDLOCK '02 is public domain under the Unlicense, as are the additions in this HALCYON edition. Original game by Bijan Bowen ([OminousIndustries](https://github.com/OminousIndustries/gridlock-02)); HALCYON edition additions by choom.

Some port code and third-party components have their own terms. See [NOTICE.md](NOTICE.md) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for credits and applicable terms.
