# NitroLearn replays

21,983 Rocket League replays from the very top of ranked, to teach a bot with or to study: 10,211 1v1 games and
11,772 2v2 games from 2024 or newer. Every player in them was Supersonic Legend (SSL). They are ordinary `.replay`
files, in the folder [replays](replays).

## Download them

**[Everything in one zip](https://github.com/AverageCoderx/NitroLearn-replays/archive/refs/heads/main.zip)** (about 20 GB). It is the same as the green **Code** button and **Download ZIP**.

A download this big can stop halfway, and then it starts over. These smaller zips hold the same games:

| Zip | Games | Size |
| --- | --- | --- |
| [1v1, part 1](https://github.com/AverageCoderx/NitroLearn-replays/archive/refs/heads/1v1-part-1.zip) | 5,000 games | 3.5 GB |
| [1v1, part 2](https://github.com/AverageCoderx/NitroLearn-replays/archive/refs/heads/1v1-part-2.zip) | 5,211 games | 3.6 GB |
| [2v2, part 1](https://github.com/AverageCoderx/NitroLearn-replays/archive/refs/heads/2v2-part-1.zip) | 3,000 games | 3.2 GB |
| [2v2, part 2](https://github.com/AverageCoderx/NitroLearn-replays/archive/refs/heads/2v2-part-2.zip) | 3,000 games | 3.2 GB |
| [2v2, part 3](https://github.com/AverageCoderx/NitroLearn-replays/archive/refs/heads/2v2-part-3.zip) | 3,000 games | 3.2 GB |
| [2v2, part 4](https://github.com/AverageCoderx/NitroLearn-replays/archive/refs/heads/2v2-part-4.zip) | 2,772 games | 3.0 GB |

When a zip is done, right-click it and choose **Extract All**. You need no account and no other program.

[NitroLearn](https://github.com/AverageCoderx/NitroLearn), the free program these were sorted for, can also get them for
you and make them ready to teach a bot: open **Resources**, then **Download replays**. There a download that stops
carries on where it was.

- **Names:** each file is named after its ballchasing id, so `https://ballchasing.com/replay/<id>` shows the game.
- **Order:** the games with a skill score (from Rolv Arild's dataset) come first, the best ones at the front. The others
  have no score, so they come after, newest first.
- **The list:** [replays.csv](replays/replays.csv) has every game's id, size, day, playlist and source (`high_level` is
  Rolv Arild's dataset, `ssl` is Auro's sets). It opens in Excel.

These games are also here already replayed through a simulator, which saves days of work on a big set:
[converted](converted/README.md) says what is in them and how to get them.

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

## Player names

A replay file holds the names and platform account ids of the players in it, the same as when you download it from
ballchasing.com. We added nothing about anyone, and `replays.csv` has no names in it.

## Rights

We claim no rights over these replays and give no licence for them: the games belong to the people who played and
shared them, and finding and sorting them was Rolv Arild's and Auro's work. They are shared for free, for fun and for
learning. This is a fan project. It is not made, endorsed or supported by Epic Games, Psyonix or ballchasing.com.
