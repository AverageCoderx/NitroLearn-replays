# Converted replays

21,983 of the games from the [main page](../README.md), already replayed through a simulator.

A `.replay` file only holds what the game's server sent, about 30 times a second, and it leaves out some of what the
players pressed, such as how they turned in the air and the exact moment of a jump. These files were made by playing each
game again in a simulator of Rocket League's physics. They say where every car and the ball were, how fast they went and
which buttons were pressed, 120 times a second. What the replay leaves out is worked out from how the cars moved, so it
can be a little off.

They are for teaching a bot to play like the players did, or for studying the games, without converting anything
first.

| Game size | Games | Download | For 1,000 games |
| --- | --- | --- | --- |
| 1v1 | 10,211 | 56.3 GB | 5.5 GB |
| 2v2 | 11,772 | 116.1 GB | 9.9 GB |

## How to get them

Open [NitroLearn](https://github.com/AverageCoderx/NitroLearn) (free), go to **Resources**, and find **Download replays**.
Choose 1v1 or 2v2 and how many games you want, choose **Already converted**, then press **Download**. It shows how big the
download is and how much room your disk has. There is nothing left to convert. If it stops halfway, press Download again and
it carries on. This needs NitroLearn 1.0.10 or newer.

They were made with replicar 2.2.1 and timing fit 1. If your NitroLearn converts replays in another way, that choice is greyed out
and says why.

Without NitroLearn, download the zips from the [release page](https://github.com/AverageCoderx/NitroLearn-replays/releases/tag/converted-v1).

- `games.csv` in this folder lists every game: its id, size, day, playlist, source and the zip it is in.
- `manifest.json` in this folder has each zip's size, SHA-256 and games, with their skill scores (0 means it has none).
- The games are in the same order as on the main page.

## No player names

The players' names and account ids are not in these files. A car only has its number, its team, its hitbox and its
player's stats at the end of the game (goals, saves and so on). The files are named after their
[ballchasing.com](https://ballchasing.com) ids, and the page of a game there does show who played.

## What is in a file

Each game is one file, `<ballchasing id>.nrpl.zst`: 8 bytes with the unpacked size (a little-endian unsigned number),
then the game, packed with [Zstandard](https://facebook.github.io/zstd/). Unpacked, everything is little-endian and comes
in this order, with nothing in between:

| Part | Type | Size | What it is |
| --- | --- | --- | --- |
| mark | 4 bytes | | `NRPL` |
| version | uint32 | | 1 |
| length | uint32 | | how many bytes the header takes |
| header | JSON | `length` bytes | see below |
| tick | int64 | rows | the number of the row's physics tick, 120 a second |
| ball | float32 | rows x 13 | position (3), velocity (3), angular velocity (3), rotation (4) |
| cars | float32 | rows x cars x 24 | see below |
| flags | int8 | rows x cars x 15 | see below |
| jump_ticks | int64 | rows x cars | how many ticks the car's jump has lasted |

There is one row per tick, only while the ball is in play. The tick goes up by 1 from row to row. Where it does not, play
was interrupted: when the same number comes twice, the second row is the next kickoff.

Positions are in Unreal units (the ball's radius is about 92), velocities in units per second, angular velocities in
radians per second. Rotations are quaternions (x, y, z, w). A value that is not known is NaN in the float parts and -1 in
the others.

**The header:** `rows`, `cars`, `players` (each with `index`, `team`, `hitbox` and `final_stats`; `index` is the car's
place in the arrays, team 0 is blue and 1 is orange) and `status_names`. `timing_fit` is there when the moment of each
jump and button change was fitted to the replay after converting, with how much that moved.

**The 24 numbers of a car:** position (3), velocity (3), angular velocity (3), rotation (4), flip torque (3), flip time
(seconds), air time since the jump (seconds), boost (0 to 100), then the controls: throttle, steer, pitch, yaw and roll
(-1 to 1).

**The 15 flags of a car:** status (its place in `status_names`), then 0 or 1 for: on the ground, has jumped, has double
jumped, has flipped, is flipping, is jumping, is demolished, each of the four wheels touching something, and the buttons
jump, boost and handbrake.

## Read one with Python

This needs `pip install numpy zstandard` and one of the zips.

```python
import json
import struct
import zipfile

import numpy as np
import zstandard


def read_game(data):
    raw = zstandard.ZstdDecompressor().decompress(data[8:])
    mark, version, length = struct.unpack_from("<4sII", raw)
    assert mark == b"NRPL" and version == 1
    header = json.loads(raw[12 : 12 + length])
    rows, cars, at = header["rows"], header["cars"], 12 + length
    arrays = {}
    for name, kind, shape in [
        ("tick", "<i8", (rows,)),
        ("ball", "<f4", (rows, 13)),
        ("cars", "<f4", (rows, cars, 24)),
        ("flags", "<i1", (rows, cars, 15)),
        ("jump_ticks", "<i8", (rows, cars)),
    ]:
        count = int(np.prod(shape))
        arrays[name] = np.frombuffer(raw, kind, count, at).reshape(shape)
        at += arrays[name].nbytes
    return header, arrays


with zipfile.ZipFile("1v1-converted-0001.zip") as games:
    header, arrays = read_game(games.read(games.namelist()[0]))

for player in header["players"]:
    car = arrays["cars"][:, player["index"]]
    speed = np.linalg.norm(car[:, 3:6], axis=1)
    print(
        "blue" if player["team"] == 0 else "orange",
        player["hitbox"],
        "average speed",
        np.nanmean(speed).round(),
    )
print(len(arrays["tick"]) / 120, "seconds of play")
```

## Thank you, Rolv and Auro

The converter is [replicar](https://github.com/Rolv-Arild/replicar) by **Rolv Arild** (MIT licence), and the simulator in
it is [RocketSim](https://github.com/ZealanL/RocketSim) by **ZealanL**. The games:

- **Rolv Arild** made the [High-Level Rocket League Replay Dataset](https://www.kaggle.com/datasets/rolvarild/high-level-rocket-league-replay-dataset). 16,202 of these games were picked from it (6,671 1v1, 9,531 2v2).
- **Auro** collected the SSL duels and doubles sets. 5,781 of these games come from them (3,540 1v1, 2,241 2v2).

They come from [ballchasing.com](https://ballchasing.com), where players share their replays. What the main page says
under [Rights](../README.md#rights) is true for these files too.
