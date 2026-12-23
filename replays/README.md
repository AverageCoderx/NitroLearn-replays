# SSL replays: 1v1 and 2v2

21,502 Rocket League replays from the very top of ranked, as ordinary `.replay` files. Every player in every game was
Supersonic Legend (SSL). Use them to teach a bot, or to study how the best play.

**Still being uploaded: 21,502 of 21,983 replays are here so far.**

## How to download them all

**[Press here to download everything as one zip](https://github.com/AverageCoderx/NitroLearn-replays/archive/refs/heads/main.zip)**

Or, from the top of [this project's page](https://github.com/AverageCoderx/NitroLearn-replays):

1. Press the green **Code** button.
2. Press **Download ZIP**.
3. When it is done, right-click the zip and choose **Extract All**.

You need no account and no other program. The replays are 21.3 GB unpacked, and the zip is a little smaller, so make sure
your disk has room for both. Your browser cannot show how long the download still takes, and if it is cut off it
starts again from the beginning.

## What is inside

- **`replays/1v1` and `replays/2v2`:** the replays, in numbered folders of up to 1,000, starting at `001`. The games with a skill score come first, best first, then the others, newest first.
- **Names:** each file is named after its ballchasing id, so `https://ballchasing.com/replay/<id>` shows the game.
- **`replays/replays.csv`:** every game's id, size, day, playlist and source, in order (`high_level` is Rolv Arild's dataset,
  `ssl` is Auro's sets). It opens in Excel.

[NitroLearn](https://github.com/AverageCoderx/NitroLearn) is the free program these were sorted for: it teaches Rocket
League bots, and can also download these replays for you in smaller pieces.

## Thank you, Rolv and Auro

- **Rolv Arild** made the [High-Level Rocket League Replay Dataset](https://www.kaggle.com/datasets/rolvarild/high-level-rocket-league-replay-dataset). 16,202 of these games were picked from it (6,671 1v1, 9,531 2v2).
- **Auro** collected the SSL duels and doubles sets. 5,300 of these games come from them (3,540 1v1, 1,760 2v2).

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
