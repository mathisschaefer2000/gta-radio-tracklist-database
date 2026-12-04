# GTA Radio Tracklists

*Because someone has to keep records of the soundtrack to all those crimes.*

Congratulations, you found the only place where the music of a questionable lifestyle is properly filed.
**165 stations** from all main Grand Theft Auto games (GTA 1 to GTA VI), **2,670 songs** with start times,
and **699 moments** where a host, the news or an ad interrupts a perfectly good song to sell you something
you should never buy. On the web page, click a time and the recording jumps there faster than you can say "wasted".

*Last updated: 2026-12-04.*

## Where the information comes from

| What | Where it comes from |
|---|---|
| Tracklists of **69 stations** | Taken over from already published tracklists |
| Song titles of **85 stations** | Music recognition with **[audd.io](https://audd.io)** |
| `Host Chatter / News / Commercial Break` | A homemade Python informant (NumPy + ffmpeg): can’t tell news from ads, but it (mostly) knows when somebody is talking |
| A handful of entries | Fixed by hand, like a bad paint job |


## Breaking news: computers make mistakes

In a stunning turn of events, a database built by machines listening to other machines is **not 100% accurate or
complete**. Here is what we know so far:

- Some songs are missing or mixed up. Remixes, alternate versions, original score and heavily mixed sets are tricky.
- Start times can be a few seconds off, mostly where one song fades into the next like a bad getaway.
- The breaks are educated guesses. Rap vocals sometimes pass for a very rhythmic newsreader, and host chatter, news and
  commercials sound the same to a machine, hence the long name.
- There are gaps, partly because the bill at audd.io already reached about **$50**. At that point my bank account
  hit a six-star wanted level, so I stopped spending more of my hard grinded money.
- 11 of 165 stations have no list at all, mostly talk shows and original score.

## What's in the trunk

| File | Content |
|---|---|
| `index.html` | A searchable web page with everything; works offline and via GitHub Pages |
| `tracklists.json` | All data, one object per station (game, station, recording, tracks) |
| `tracklists.csv` | One flat table (UTF-8) |
| `stations/<game>/<station>.md` | A readable table per station |
| `INDEX.md` | The directory of everything |

Track fields: `start` (seconds), `time` (h:mm:ss), `type` (`song` or `break`), `artist`, `title`.
Recording fields: `youtube_id`, `youtube_url`, `length_seconds`, `skipped_ranges`.

## Congratulations, You own a pile of tracklists. What to do now?

- Build a player or fan app with "now playing" and jump-to-song. No heist required.
- Find out which station in which game plays your favorite artist, and then act surprised.
- Turn a station or a whole game into a playlist and enjoy it without a single car chase.
- Compare soundtracks across the years: genres, artists, decades. Very scientific.
- Add chapter markers or overlays to videos and streams.
- Use it as labelled timestamps for audio segmentation or speech/music detection experiments.

## Fine print

- Timestamps refer to the **recordings linked per station** (`recording.youtube_url`). Another upload or edit of the same
  station can have different timings.
- `skipped_ranges` are parts of a recording that are not part of the programme (for example repeated material at the
  end). They have no entries on purpose.
- No audio is included, only titles, artists and times.
- This is a fan project, **not affiliated with or endorsed by Rockstar Games** or any publisher. All game, station and
  song names belong to their respective owners.
