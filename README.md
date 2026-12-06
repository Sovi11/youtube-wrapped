# YouTube Wrapped

YouTube never gives you a Wrapped, so this makes one. Drop in your YouTube watch history from Google Takeout and get a tap-through story of your year: top channels, top songs, your binge records, your late nights and a viewer personality. It ends with a share card sized for Instagram stories.

It's a single HTML file with no build step, no server and no dependencies. **Your history never leaves your browser.** Nothing is uploaded anywhere.

## Quick start

1. Download or clone this repo.
2. Open `index.html` in Chrome, Safari, Edge or Firefox.
3. Drag your `watch-history.json` onto the page and pick a year.

Want a preview first? Click **Try with demo data** to see it with made-up history.

## Getting your data from Google Takeout

1. Go to [takeout.google.com](https://takeout.google.com) and sign in with the account you watch YouTube on.
2. Click **Deselect all**.
3. Scroll down to **YouTube and YouTube Music** and tick it.
4. Click **Multiple formats**. Find **history** in the list, set it to **JSON**, then click **OK**.
5. Click **All YouTube data included**. Untick everything except **history**, then click **OK**. Skipping your uploaded videos keeps the export small, usually under 1 MB.
6. Click **Next step**. Keep **Send download link via email**, **Export once** and **.zip**, then click **Create export**.
7. Wait for the "Your Google data is ready to download" email. For history alone this usually takes a few minutes. You'll get a separate "archive requested" security email first, which is a different email.
8. Download the zip. Google may ask you to confirm with your password or passkey. Unzip it and open:

   ```
   Takeout/YouTube and YouTube Music/history/watch-history.json
   ```

   If `search-history.json` is in the same folder, drop that in too to get a "top searches" slide.

The HTML version of the history works too, but JSON loads much faster for big histories.

## What's in your Wrapped

| Slide | What it shows |
|---|---|
| The total | Videos and songs played, plus estimated hours |
| Channels | How many different channels you watched, and how many only once |
| #1 channel and top 5 | Who you watched most |
| Videos you kept coming back to | Your most rewatched videos |
| What your videos were about | The most common words in the titles you watched |
| Most replayed | Your most replayed video or song, with its thumbnail |
| YouTube Music | Songs played, top artists, top songs, and your longest daily streak on one song |
| Prime time | Plays by hour of day, as a chart |
| Two different yous | Your peak hour for music compared with your peak hour for videos |
| Biggest month | Plays by month, as a chart |
| Records | Biggest day, longest daily streak, active days, average per day |
| Longest binge | Your longest run of plays with no gap over 30 minutes, plus your 2am–5am plays |
| Where it started | The oldest entry in your history for that year |
| Top searches | Only shown if you add `search-history.json` |
| Personality | Night Owl, Superfan, Explorer, Binge Machine or Daily Regular |
| Share card | A 1080×1920 PNG to download |

Use the arrow keys or tap to move through the slides. Click the left side or press ← to go back.

## Things to know about the data

- **Watch time is an estimate.** Takeout records when you started each video, not how long you watched it. Hours are estimated from the gap to the next play, capped at 20 minutes per play.
- **Your history might only go back 3 months.** If YouTube's auto-delete is on, older history is already gone and Takeout can't recover it. The Wrapped detects this and shows the real date range. To keep a full year for next time, go to [myactivity.google.com](https://myactivity.google.com), open **YouTube History**, and set auto-delete to 36 months or off. As far as we can tell, the same setting can also stop YouTube Music's own Recap from appearing.
- **Paused history means missing plays.** Anything you watched while watch history was paused, or in incognito mode, isn't in the export.
- **Downloaded or offline plays:** Google doesn't document whether they sync into watch history, and the export doesn't mark which plays were offline.
- **What's excluded:** ads, community posts you viewed ("Viewed …" entries) and tool usage aren't counted. Videos that were later removed still count toward your totals, but Takeout has no title for them, so they're left out of the top lists.
- **Times use your computer's time zone.**

## Running it from a local server (optional)

Opening `index.html` directly works. If your browser blocks something on `file://`, serve the folder instead:

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Privacy

Everything is parsed in the page with plain JavaScript. The only network request is the thumbnail for your most replayed video, which loads from YouTube's image server (`i.ytimg.com`). The `.gitignore` keeps `data/`, `Takeout/` and any `watch-history.*` files out of git, so you can keep your export inside the project folder safely.
