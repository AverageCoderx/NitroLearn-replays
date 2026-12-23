# NitroLearn replays

21,983 Rocket League replays from the very top of ranked, to teach a bot with or to study. Every game is a
ranked 1v1 or 2v2 from 2024 or newer, and every player in it was Supersonic Legend (SSL).

| Game size | Games | Download |
| --- | --- | --- |
| 1v1 | 10,211 | 8.1 GB |
| 2v2 | 11,772 | 13.7 GB |

<!-- replays as files: begin -->
## All replays in one zip

The replays are also here as ordinary files (21,924 of 21,983 so far), in the folder [replays](replays/README.md). To get everything at once, press the green **Code** button at the top of this page, then **Download ZIP**. The replays are 21.8 GB unpacked.
<!-- replays as files: end -->

## Thank you, Rolv and Auro

- **Rolv Arild** made the [High-Level Rocket League Replay Dataset](https://www.kaggle.com/datasets/rolvarild/high-level-rocket-league-replay-dataset). 16,202 of these games were picked from it (6,671 1v1, 9,531 2v2).
- **Auro** collected the SSL duels and doubles sets. 5,781 of these games come from them (3,540 1v1, 2,241 2v2).

The games come from [ballchasing.com](https://ballchasing.com), where players share their replays.

## How the games were picked

- No game is in here twice.
- Standard ranked games only: Duel (1v1) and Doubles (2v2).
- Nobody left early, nobody forfeited, and very short games are out.
- Every player was SSL.
- No 2v2 games won by 5 goals or more.
- 2024 or newer.
- Games NitroLearn's simulator could not replay closely enough are out.

## How to get them

With [NitroLearn](https://github.com/AverageCoderx/NitroLearn) (free), one command downloads as many as you want and
gets them ready for teaching a bot:

```
.\nitro get-replays --size 1v1 --count 1000
```

Use `--size 2v2` for 2v2, `--count 0` for all of them, and `--no-convert` if you only want the files. If it stops
halfway, run it again and it carries on. It is also in the app: Resources, Download replays.

Without NitroLearn, download the zips from the [release page](https://github.com/AverageCoderx/NitroLearn-replays/releases/tag/dataset-v1). Each one
is about 500 MB of ordinary `.replay` files.

- **Names:** each file is named after its ballchasing id, so `https://ballchasing.com/replay/<id>` shows the game.
- **Order:** the games with a skill score (from Rolv Arild's dataset) come first, the best ones at the front. The others have no score, so they come after, newest first.
- **The list:** `replays.csv` on the release page has every game's id, size, day, playlist and source
  (`high_level` is Rolv Arild's dataset, `ssl` is Auro's sets).

## Player names

A replay file holds the names and platform account ids of the players in it, the same as when you download it from
ballchasing.com. We added nothing about anyone, and `replays.csv` has no names in it.

## Rights

We claim no rights over these replays and give no licence for them: the games belong to the people who played and
shared them, and finding and sorting them was Rolv Arild's and Auro's work. They are shared for free, for fun and for
learning. This is a fan project. It is not made, endorsed or supported by Epic Games, Psyonix or ballchasing.com.
