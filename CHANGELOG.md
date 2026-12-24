# $tockBurn changelog

Every published build of $tockBurn (https://elanx.github.io/burn/), newest first. Each entry is dated and keyed to the build's in-app stamp; older entries also carry the git commit hash. Going forward, an entry is added in the same commit as the build it describes. Infrastructure-only commits (deployment retries, plumbing) are not listed.
## December 24, 2026 · build 20261224T1555000Z
- Fixed inconsistent borders in the within-% filtered view: the pill count, the pill filter, and the tile drawing each classified marks differently, so a stock that made a new high today and is currently within the % (Anthropic's case) counted as near and passed the near filter, but the drawing pass treated it as a true mark and skipped it whenever the new high/low toggle was off, while pure-near names drew their border. The pill tap is now the opt-in for its filtered view: the near filter uses the same ungated test as the pill count, pill filters are no longer auto-cleared by the Appearance toggles, and every admitted name draws in a filtered view (both-names get the near border-only treatment in the near view when true marks are toggled off, and the full border plus glow in the trophy view), with a dark underlay under the 1px border in filtered views so it reads on pale tiles. The unfiltered map is unchanged.

## December 24, 2026 · build 20261224T1541000Z
- Fixed the near-mark exclusion: outside the premarket window, the near (within-%) classification is now judged independently, from the current price's distance to the pinned 52-week extreme. A stock that printed a new high or low today but currently sits within the % of its extreme now counts in the near pill as well as the trophy pill, and passes the near filter. Before, crossing the extreme removed a name from the near class entirely. Tile treatment is unchanged (the true mark's border plus glow still wins on the tile), the today-mark persistence and trophy count are untouched, and premarket classification is exactly as before.

## December 24, 2026 · build 20261224T1535000Z
- The new high/low trophy pill and the near ("~") pill in both map headings are now always shown whenever their count is above zero, regardless of the Appearance checkboxes. Previously the trophy pill hid when the marks checkbox was off, and the near count zeroed when the Near checkbox was off. The checkboxes still control only the tile marks, rendering, and filtering. Zero counts still hide both pills.

## December 24, 2026 · build 20261224T1436000Z
- Restored the two different mark treatments from the original design: true new 52W high/low marks get the border plus the glow (with the lightened, strengthened glow kept at full strength), while Near (within-%) marks are back to border only with no glow. An earlier fix today had given Near marks a 70%-strength glow, erasing the distinction between the classes; that is removed. Toggle independence and the premarket classification (crossed names count as true marks) are unchanged.

## December 24, 2026 · build 20261224T1427000Z
- Fixed the swapped-feeling 52W toggles: true new high/low detection is session-gated off before the 9:30 AM open, but the Near test is not gated, and its "within %" check also matched prices that had crossed the 52W extreme outright, so premarket every mark was classified as "near." The top checkbox then had nothing to control, Near appeared to control both, and a setup with new high/low on and Near off showed nothing. In the premarket window only, a price beyond the pinned 52W high/low now classifies as a true mark governed by the top checkbox, and Near keeps only names within the % that have not crossed. Regular-hours and weekend behavior are unchanged. One known quirk: the extremes count pill still follows the session gate, so premarket it can read 0 while crossed tiles show true marks.

## December 24, 2026 · build 20261224T1402000Z
- Second pass on the missing inner glow, after the first fix still showed nothing on device: (1) the whole marks drawing pass sat behind the "52W new high/low marks" checkbox alone, so turning that check off suppressed the Near marks too even though their own checkbox stayed on and their pill kept counting; Near marks now follow their own checkbox. (2) The glow itself was effectively invisible: the pure green/red signal color at low alpha over tiles already painted green or red matched the tile's own brightness (measured difference of about zero on a pale tile). The inner glow is now drawn in the signal color lightened toward white, at near double the edge strength (full for true marks, 70% for near marks), fading over a wider rim.

## December 24, 2026 · build 20261224T1351000Z
- Fixed the missing inner glow on 52-week marks: "near 52W high/low" proximity marks drew only their border and skipped the glow entirely, and before the 9:30 AM open every mark on screen is a proximity mark (true new high/low marks start with the regular session), so a premarket map showed borders with no glow anywhere. Proximity marks now glow too, at 70% strength, so a true new high or low still stands out at full strength.

## December 21, 2026 · build 20261221T2115000Z
- Fixed the opening session default in the evening: the overnight session added December 8 made fresh loads anywhere from 8 PM to 4 AM open on Extended, overriding the long-standing rule that opens after the 4 PM close (and on weekends) land on Combined. The overnight override now applies only after midnight; 8 PM to midnight opens land on Combined again, and the morning Extended and regular-hours Regular defaults are unchanged.

## December 20, 2026 · build 20261220T2316000Z
- Fixed a misleading session label: on a Sunday night (or any night the overnight session is live after a non-trading day), Extended and Combined took their weekday from the anchor close, so live overnight trading measured since Friday's close read "Ext · Fri". While the overnight session is actually trading, Extended and Combined now carry no prior-day suffix; Regular keeps "· Fri" because it shows Friday's completed session, and quiet times (Saturday, Sunday before the overnight start) still label Friday's final prints as Friday's. No numbers changed.

## December 18, 2026 · build 20261218T2320000Z
- Fixed stale 1-week (and other period) tile percentages: the saved period-performance map was treated as fresh no matter how old it was, and a 1D open never refetched it, so tapping 1W painted a days-old snapshot under current prices while the header indexes, fetched fresh on the tap, stayed correct. Period taps now refetch from TradingView whenever the saved map is older than 10 minutes, and a completed refetch also repaints the second map in split view.

## December 16, 2026 · build 20261216T0910000Z
- Slow full pulls no longer sit out the whole backfill cap when CNBC is struggling: CNBC-led scopes are watched while they run, a 90% complete build ends the wait at once, and distress (a batch timeout, thin coverage at 10 seconds, or still incomplete at 15 seconds) starts the TradingView blanket scan in parallel with a short CNBC grace, then skips same-host retries. Healthy pulls are unchanged, and the event log now names the slow scope, its coverage, and the hedge.

## December 8, 2026 · build 20261208T0525000Z
- Overnight Extended now measures from the regular close, like every other extended hour: from 8 PM to 4 AM it shows the postmarket plus overnight move since the 4 PM close instead of rebasing at the 8 PM postmarket close, so percentages no longer jump at 8 PM. The detail sheet still shows the 8 PM close and lists the overnight-only move alongside the full after-hours move.

## December 8, 2026 · build 20261208T0515000Z
- Overnight sizing no longer borrows yesterday's volume: a previous pull's volume is carried forward only when it belongs to the current or immediately preceding session, names whose rolled overnight quote reports no volume get TradingView's frozen same-day volume fetched for them, and a name with no current-session volume from any feed leaves the Price x Vol map instead of ranking on a prior day's numbers.
- Fixed Combined overnight: it was showing only the move since the regular close for many stocks (Tesla showed +0.32% after a -10.36% regular session), because CNBC types overnight prints in a way that skipped the compounding. Combined now folds the regular session and the overnight segment together for every stock (Tesla reads about -10.07%).
- Fixed the overnight anchor for names whose postmarket close was first captured as an echo of the regular close (NVIDIA's anchor was its $130.87 close instead of the $130.32 postmarket close); a verified postmarket close now replaces an echo pin.

## December 7, 2026 · build 20261208T0200000Z
- Fixed the regular-session map breaking overnight: once CNBC rolls its quotes into the overnight session, its volume field becomes the new session's tiny running count instead of the regular session's volume, which collapsed most large stocks out of the Price x Vol ranking and left a few merged names (like Berkshire) swallowing the map. Rolled quotes are now detected and their volume treated as not reported, so regular-session sizes stay intact all night.

## December 7, 2026 · build 20261208T0100000Z
- Overnight trading is now covered: from 8 PM to 4 AM ET, the Extended view shows each stock's move since its 8 PM close, and Combined shows the full move since the regular close with after-hours and overnight folded in.
- Overnight quotes come from the CNBC extended feed; tile sizes stay based on the regular session while prices, moves, and colors update live through the night.
- A stock that has not traded overnight holds its 8 PM value instead of dropping out or reading as stale.
- The app opens on the overnight view while the session is running, and the stock detail sheet now shows the 8 PM close and the overnight move.

## December 3, 2026 · build 20261203T0100000Z
- When the CNBC script feed fails, it now sits out the rest of the day instead of being retried as a fallback, and a stalled pull can no longer hold up the first screen when the app opens.

## November 27, 2026 · build 20261127T0100000Z
- Combined share-class tiles (like Berkshire) now take their session and 52-week ranges from the same class as the displayed price (BRK.B), so the range positions and near-high/low marks are right instead of mixing in the other class's prices.

## November 23, 2026 · build 20261123T0100000Z
- Bad-print guard: a quote wildly out of line with its own previous close (like this morning's x100 prints on SNDK, LITE, and STX) is now corrected when it is a cents-scaled value, or held at its last good value and cross-checked against the other feed, so one bad print can no longer blow up a tile or the index header.

## November 20, 2026 · build 20261120T0400000Z
- Group header abbreviations now go much shorter (Integrated Oil Companies down to Oil, Health Care down to HC, Real Estate down to RE, Telecommunications down to Tele), leaning on the group emoji, so narrow bars keep a readable name and their % move.

## November 20, 2026 · build 20261120T0300000Z
- Group headers now step down through curated abbreviations (Semiconductors to Semis, Electronic Components to Elec Comp) before truncating, so the group name stays readable and its % move stays visible in more bars.
- The detail sheet's quote card is now filled with the same color as the stock's map tile, with text that stays readable on pale and saturated tiles alike.

## November 20, 2026 · build 20261120T0200000Z
- Sector and industry group headers now show the group's % move (cap-weighted across the whole group in the current view) where the full label fits.
- Drilling into one sector or industry now shows the whole group instead of stopping at the Top tiles count, and an export of a single group is titled with the group's emoji, name, and %.

## November 19, 2026 · build 20261119T1600000Z
- Added stocks no longer carry a "+" badge on their map tiles; they render exactly like native tiles.

## November 19, 2026 · build 20261119T1500000Z
- Filters reworked: the "Add to view" checkbox is gone and Search is a plain filter again. A new "Add ticker" field adds a stock to the current view as soon as you pick it, and an "Added" list shows the tickers added to the current view, each with an × to remove it.
- "Grey within" now defaults to Off, so tiles take their real color at any nonzero move.

## November 19, 2026 · build 20261119T1300000Z
- Reworked "Add to view" search: the search box is no longer cleared on OK, and while the box is checked the search text never narrows the map, so the full index always shows. When the searched ticker is one you added, a "Remove from this view" button appears in Filters next to the checkbox.

## November 19, 2026 · build 20261119T1200000Z
- Fixed "Add to view" getting stuck when re-adding a ticker that was already added: the search text stayed as a filter and collapsed the map to one tile. In add mode the search now always clears on confirm, and closing Filters clears a leftover search for tickers already in the view.

## November 19, 2026 · build 20261119T1100000Z
- Fixed "Add to view" collapsing the map to just the added ticker: the search text stayed active as a filter after adding. A confirmed add now clears the search in the same tap, so the full index view renders with the added ticker in it.

## November 19, 2026 · build 20261119T1000000Z
- New "Add to view" checkbox in Filters, under Search: with it on, searching a ticker that is not in the selected index adds it to that view, including ETFs and brand-new listings that are not in the stock universe yet. Added tickers get a + badge, quote and rank like regular members, and can be removed from their detail sheet.

## November 17, 2026 · build 20261117T1040000Z
- Found and fixed the real cause of the slow open: drawing the map was recomputing the market session for every stock from scratch, which took over ten seconds before the first frame could appear. The map now draws in well under a second, and the debug log adds a step-by-step boot timeline so any future slowdown names the exact step.

## November 17, 2026 · build 20261117T1030000Z
- Fixed the slow evening open properly: the map's first frame no longer waits behind startup chores. Logo loading and other background setup now begin only after the first frame is on screen, and the logo work runs in small batches so it can never hold the screen up again.

## November 17, 2026 · build 20261117T1020000Z
- Fixed a slow first draw on evening opens: the map now paints before anything else loads, instead of waiting behind the app's logo data and other startup work, and the debug panel's first-paint time now measures the frame actually seen on screen.
- The evening index-futures refresh is faster and no longer holds up the header: each index updates as its numbers land, and the refresh gives up within a few seconds if the feed hangs.

## November 17, 2026 · build 20261117T1010000Z
- Opens and view changes are fast again: every quote request now has a hard time limit, and a download that stalls is cut and restarted instead of hanging until the next open.
- TradingView now leads the quote pulls while CNBC is having problems, with CNBC as the backup; once CNBC responds cleanly twice in a row it automatically takes the lead again.

## November 16, 2026 · build 20261116T1000000Z
- Fixed the last bottom-alignment gap: when a stock in the map is exactly flat, it now forms its own full-height column beside Gainers and Losers instead of a thin strip underneath them, so every group fills the whole height of the map and no pale band appears along the bottom.

## November 16, 2026 · build 20261116T990000Z
- Fixed the bottom edges of the Gainers and Losers groups not lining up: the gainers side no longer runs lower than the losers side, and both groups now end at the same bottom edge of the map.

## November 16, 2026 · build 20261116T980000Z
- Fixed the Gainers and Losers tile tops not lining up: both sides now start their tiles at exactly the same height, whether the gainers side is a narrow column or half the map.
- A group label that cannot fit in full in its header bar now shows as much of the word as fits (GAIN, GAI, ...) instead of disappearing.

## November 16, 2026 · build 20261116T970000Z
- The Gainers header bar no longer disappears when the gainers side of the map is narrow: the bar stays in place so its tiles line up with the Losers side, and only the label is left out when the word itself cannot fit.
- The Gainers label no longer shortens to "G..." on wide screens when the full word fits in its bar.

## November 16, 2026 · build 20261116T960000Z
- Session buttons now show the day they are displaying when it is not today: Regular reads "Regular · Fri" on a Monday morning before the open, and on weekends all three sessions carry the day.
- Combined is unavailable before the 9:30 open, when it would only duplicate Extended; if Combined was selected, Extended is shown in its place until the open.
- Fresh installs and resets now start with pinch zoom off, prices shown on tiles, and flat movers in grey.

## November 13, 2026 · build 20261113T950000Z
- The "browser storage is full or unavailable" message now appears only when a save truly cannot be written: saves are written one at a time, and a failed save is retried once before anything is reported.
- Storage write failures in the debug log now name the actual error, so a transient hiccup can be told apart from a real problem.

## November 13, 2026 · build 20261113T940000Z
- Quotes for the stocks on screen now refresh first on every open, including the first load of the day, so the numbers in front of you go live before anything else is pulled.
- The traded-value pull now goes deeper on its own when a move filter discards many names, and the first full redraw happens as soon as enough qualifying stocks have landed instead of waiting for a later stage.
- The market-cap top-up now runs after the first redraw, so it can no longer delay the first live paint on large views.

## November 13, 2026 · build 20261113T930000Z
- The live received count shown while quotes load now counts quotes for tracked stocks only, so it can no longer run past the real stock count.
- The fallback market-wide quote scan now covers stocks only, which makes degraded pulls faster and keeps funds and other instruments out of the results.
- The market-cap top-up step is now aware of the active move and direction filters: it pulls a larger pool when a filter discards many names, and it no longer runs when the pool is already close to the target.
- Every run of the fallback scan is now recorded in the debug log with its size.

## November 13, 2026 · build 20261113T920000Z
- The debug page now shows storage numbers per storage type (origin usage and quota where the browser reports them, local storage broken down by key, the larger store by item), and a failed save now logs exactly which store and item failed, so a storage-full message can be pinned to its cause.

## November 13, 2026 · build 20261113T910000Z
- Fixed the early repaint on reopen: reopening now redraws once the first traded-value slice lands, instead of waiting for all ~6,000 quotes.
- A new day's first open shows nothing stale: the prior set is fetched first behind the loading screen and the first paint arrives with fresh numbers.
- Pull order finished out: after the top 400 by traded value, a market-cap top-up runs only when the volume pool falls short, then the 3x set, then the rest of the selected index, then the full market. The debug log now records every repaint and redraw with its reason.

## November 13, 2026 · build 20261113T900000Z
- Pulls now run in strict phases with no repeats: the visible stocks first, then today's top traded-value names in two slices, then the 3x predicted set, then the rest of the market. A stock already fetched in a pull is never fetched again in that same pull.
- With fewer than 300 stocks displayed, the first re-ranked paint now lands after the first traded-value slice, about 150 to 200 quotes for a Top 100, instead of waiting for the full priority set.

## November 12, 2026 · build 20261112T890000Z
- All displayed times are New York time: the heading quote time and the feed alert now read "8:23 PM ET", and the debug panel uses ET too, so the app reads the same in any time zone. Market decisions (session hours, holidays, the closed-stretch check) already ran on New York time and were re-verified in other zones.

## November 12, 2026 · build 20261112T880000Z
- Late-night opens no longer re-pull stock quotes when the evening's final set already pulled successfully and no session has run since; there is nothing newer to fetch. The index futures still refresh on every open, at any hour.
- If that final set had only partially landed, opening the app pulls quotes as usual.

## November 12, 2026 · build 20261112T860000Z
- Pulls now refresh the stocks on screen first and update them in place, so stale quotes leave the screen within seconds; the full pull and its re-rank paint follow behind.
- If a pull is cut short while the app is in the background, coming back to the app starts a fresh pull immediately instead of waiting out the retry delay.
- The CNBC script feed (down at CNBC's end today) is no longer tried on every pull; it runs only as a fallback when the main feed falls short.
 Faster starts: the first pull now begins while the app is still opening, the traded-value seed is reused between pulls instead of refetched, and connections to the feed hosts warm up during load.

## November 12, 2026 · build 20261112T850000Z
- The app's two big saved items, the quote cache and the stock list, moved to the browser's larger storage system, so the "Browser storage is full or unavailable" message should stop appearing in normal use. Saved data already on a device migrates automatically on first open.

## November 12, 2026 · build 20261112T840000Z
- Quote status moved into the map's heading row, between the trophy button and the fullscreen button: the time the on-screen quotes are from and how many there are, or the live received count while a pull is running. The flat count and the period/session label came out of that row to make room.
- If the quote feed cannot be reached, a small floating alert now appears over the map ("Can't reach quote feed · retrying · showing 7:20 AM") so the failure is visible without scrolling; it clears on the next successful pull.

## November 12, 2026 · build 20261112T830000Z
- Debug panel honesty fix: the first-paint figure now reports the first paint of any kind, labeled (for example "first paint 0.4s · saved cache · first live paint 17m 16s") instead of quietly measuring only the first live paint, and durations that span the app being suspended now show the split, such as "1013s wall · 95s active · 918s suspended", instead of one misleading total.

## November 12, 2026 · build 20261112T820000Z
- Morning quote pulls fixed: a slow pre-market feed could never finish inside the pull's time budget, so every pull failed and retried. The first feed to deliver now completes the pull, finished results are kept instead of discarded, the time budget tracks the real clock even when iOS suspends the app, and automatic retries back off (60 seconds, doubling to 10 minutes) instead of hammering. Tapping Refresh still tries right away.
- Debug log: pulls now record which stage they reached, and a pull cut short by the app closing is marked interrupted on the next open.

## November 12, 2026 · build 20261112T810000Z
- First open of the day fixed: the overnight map now paints within seconds, honestly labeled with its real fetched time, instead of a long blank wait. Stocks that traded last session keep their move before the open instead of showing dashes, and a morning quote pull can no longer spiral: it has a hard 90 second total budget, with anything left over finishing in the background.
- Debug panel: added a short event log (opens, paints, pull starts and ends) that is included in Copy, and the first-paint line now plainly says how many stocks it waited for.

## November 11, 2026 · build 20261111T800000Z
- Share and Refresh no longer stay greyed out during a long quote pull: they come back as soon as the first results paint, a stuck pull is force-cleared after 30 seconds, and Refresh can interrupt a pull still running in the background instead of sitting disabled.
- Export images now follow the same index rules as the app: the Nasdaq Composite box is left out whenever the app hides it (for example when it shows the regular close while everything else is extended), so the tags in an image always match the screen.
- Portrait is now the default export shape.

## November 11, 2026 · build 20261111T790000Z
- New debug panel: press and hold the $tockBurn logo to see the running build, how the page loaded, quote pull timing, cache age, and recent errors, with a Copy button for sharing them. The build code also shows at the bottom of the Appearance panel.
- Fixed a stall on a brand-new install opened after 4 PM or on a non-trading day, where the first screen could hang before any data loaded.

## November 11, 2026 · build 20261111T770000Z
- Refresh is faster and quotes-only: it no longer downloads the stock list or index lists, just new quotes.
- Tiles now paint as soon as the first quote feed delivers the viewed stocks, instead of waiting for every feed to finish; the rest completes in the background.
- Warm opens paint the saved quotes immediately without re-reading the full stock list first.

## November 11, 2026 · build 20261111T760000Z
- Removed the built-in snapshot entirely: the app now only shows live quotes or a saved cache of them, so it can never paint an old day as if it were current.
- The stock universe and the S&P 500 and Nasdaq 100 membership lists are now fetched live and saved on the device, refreshed about once a day.
- Fixed quote loading getting stuck: a stalled download could hang a refresh forever and make later Refresh taps do nothing. Pulls now time out properly and either complete or retry.

## November 11, 2026 · build 20261111T750000Z
- New hard reset: press and hold the Refresh button to clear all saved settings and cached data, then load the newest version fresh. A normal tap still just refreshes quotes.

 ## November 11, 2026 · build 20261111T740000Z
- Fixed a freeze when picking a custom color: the color pickers no longer run a full page update for every tiny change while picking, so the page stays responsive and the final color applies as before. The same fix covers the 52-week mark colors.

 ## November 11, 2026 · build 20261111T730000Z
- Fixed the second headlines source: the detail sheet now asks Nasdaq directly instead of relying on a redirect, and a source that fails to load is retried on the next open instead of being cached as empty.
- Headlines are now limited to the last 2 days in both sources; if nothing is that fresh, no Latest section shows.
## November 11, 2026 · build 20261111T720000Z
- Faster loading: the first pull now covers the stocks the current view actually needs (3x the displayed count within the selected index, seeded with today's top dollar-volume names), paints as soon they arrive, and backfills the rest of the universe in the background, redrawing only if the visible set changes.
- Quotes now come from CNBC first, with TradingView fetched only for stocks CNBC did not cover, and the full TradingView pull still switches on automatically if CNBC coverage drops.

## November 11, 2026 · build 20261111T710000Z
- Stock detail headlines now come from two sources: Nasdaq's article feed joins CNBC, filtered to stories where the stock is the main subject, deduped and sorted newest first, up to five under Latest.


## November 11, 2026 · build 20261111T700000Z
- Cold open fix: the first quote pull no longer stops early, so the same group of stocks can no longer lose its extended quotes on a fresh open, and a superseded saved quote cache is cleared at open before it can be used.
- Fullscreen entered after rotating from portrait to landscape now fills to the top of the screen on every orientation path.

## November 11, 2026 · build 20261111T690000Z
- Smarter startup: the map paints saved quotes only when they are under an hour old, skips checking for new data when the market has been closed since the save, and shows theme-colored LOADING tiles instead of yesterday's map on the first open of a trading day.
- Export image: the bottom strip is now a single line close under the map with the time, view info, and legend together; the delayed quotes and source line is gone.
- Export size is a 1x to 5x slider, defaulting to 3x; the export page drops its Save PNG button and gains a close button on the actions row.

## November 11, 2026 · build 20261111T680000Z
- Overnight quote handling: the app now accepts the finished after-hours segment CNBC serves overnight, and a degraded pull can no longer erase good quotes or be cached as if it were good.
- Fullscreen fill now reaches the physical edges of the screen in the Home Screen app; the black band at the top is gone.

## November 11, 2026 · build 20261111T660000Z
- The stock detail sheet now shows the stock's 2 latest CNBC headlines (headline, source, age), fetched only when the sheet opens; tapping one opens the article.
- Fill mode now fills the whole screen edge to edge; the brand-strip space reserved at the top no longer leaves a black band in fullscreen.

## November 11, 2026 · build 20261111T630000Z
- The stats counts no longer reserve blank space: every count sizes to its own digits, in the direction, near, and new high/low pills on both maps.

## November 11, 2026 · build 20261111T620000Z
- The up and down count pills now lead with 📈 and 📉, filling the blank space left of the number.

## November 11, 2026 · build 20261111T610000Z
- Overnight, the map no longer empties out at midnight: names that traded in the most recent regular session stay on the map until pre-market begins at 4 AM, while names that missed that session entirely stay off.
- Tile sizing now matches the session: Extended sizes by dollar volume traded since the close, Combined adds regular and extended volume together, and Regular is unchanged.
  ## November 11, 2026 · build 20261111T600000Z
- The Nasdaq Composite header box now hides when it would show the regular-session move while the S&P box shows extended or futures, so the header never mixes bases.
## November 10, 2026 · build 20261110T580000Z
- Berkshire Hathaway is classified under Finance (Property-Casualty Insurers) instead of Uncategorized, and its combined tile now reads BRK.

## November 10, 2026 · build 20261110T570000Z
- The small-group name labels drawn over tiles are gone.
- Under Sector and Industry grouping, groups too small for their own header now fold into a single OTHER group; every stock keeps its own tile.

## November 10, 2026 · build 20261110T560000Z
- The Robinhood button is back to the plain direct link in every mode; the middle page detour was removed.
## November 11, 2026 · build 20261111T630000Z
- In a Safari tab on the folded phone, the page no longer settles on the narrow launch width, and in folded portrait the control rows keep clear of the floating widget while the map stays full width.

## November 10, 2026 · build 20261110T550000Z
- The Robinhood button in Home Screen mode now goes through a small middle page with a big Open in Robinhood button, giving iOS the real tap it needs to hand you to the app; the earlier direct app-scheme attempt was removed.

## November 10, 2026 · build 20261110T540000Z
- In a Safari tab on the folded phone, the page no longer parks at a narrowed width with dead space on the right; it waits for Safari's true width at first paint, and the map runs closer to edge to edge at folded widths.
## November 10, 2026 · build 20261110T530000Z
- The Robinhood button now opens the Robinhood app directly in Home Screen mode instead of showing the stock's web page in an overlay; if the app is unavailable, it falls back to the web page as before.
## November 10, 2026 · build 20261110T510000Z
- Small groups on the map now show their name as a tag even when they are too small for a full header, so grouped views no longer show large unlabeled areas that look like one big Uncategorized group.
## November 10, 2026 · build 20261110T500000Z
- The first load of each new day now opens on the 1D period, whatever period was left selected the day before; later loads the same day keep your chosen period.
## November 10, 2026 · build 20261110T490000Z
- Pinching back out to the full map no longer leaves it short of the bottom of the screen: the map now measures its fit cleanly when a zoom ends, and re-checks its size for a few seconds afterward.
## November 10, 2026 · build 20261110T480000Z
- Rotating to landscape after loading in portrait no longer leaves a blank band at the top: the portrait brand strip now releases its space the moment the phone turns, and the map resizes to match.

## November 10, 2026 · build 20261110T470000Z
- The map no longer stops short of the bottom of the screen after rotating the phone or switching back to the app: it re-fits itself as the screen size settles.
## November 10, 2026 · build 20261110T460000Z
- The map now spans the full width of the screen on every device. The controls above it keep their current width.
- A cold open now lands on the correct layout right away: the first paint waits for the true screen size instead of trusting the size reported at launch.
- The index boxes at the top are wider, so the session tag fits inside the box next to the value.
- After hours, the S&P and Nasdaq 100 boxes always show a session tag, like the Nasdaq box already did.

## November 10, 2026 · build 20261110T450000Z
- Full width restored at phone and foldable widths: the side gutters are a flat 6 px again, no longer floored by the reported safe-area insets, which on some launches inset the whole app by roughly 80 px and left the right side of the map unfilled.

## November 10, 2026 · build 20261110T440000Z
- First paint now waits for the screen size to settle: on foldable launches that begin with the wrong posture's size, the app holds on the black boot screen for a fraction of a second and then paints once, at the correct size, instead of painting wrong and snapping.
- The brand strip at the top is decided by that same settled size, so its space is never reserved when the strip itself is off.

## November 10, 2026 · build 20261110T430000Z
- Cold open, third pass: the layout freeze is reverted, so map size is derived from the live screen on every render, as in the morning builds, instead of being pinned before data loads. A wrong-size launch now corrects on the next render instead of locking in.
- No reload can fire after the app has booted: the automatic reload refuses once boot completes, and a new version found during an active session now applies between viewings instead of blanking the page mid-view.
- At phone and foldable widths the side gutters shrink from 13/28 px to 6 px, so controls and map run essentially edge to edge. Desktop keeps its wider margins.

## November 10, 2026 · build 20261110T410000Z
- Quote card in the detail sheet now displays at its fitted width, centered, instead of stretching to the sheet's width.
- Quote card polish: "Today" now sits tight under the % move as a caption and renders in 50% grey, and the $tockBurn lockup tucks into the bottom-right corner at 50% opacity.

## November 10, 2026 · build 20261110T400000Z
- Quote card: the % move now stands alone on its line, with "Today" on its own smaller line underneath and the price below that, all centered on one axis.
- Quote card: the width now fits the card's content instead of a fixed size, so typical cards are narrower and a little taller. Type sizes are unchanged.

## November 10, 2026 · build 20261110T390000Z
- Cold-open recovery rebuilt: a small guardian at the very top of the page now watches the boot, and every automatic reload shares one budget of two per session, so the app can never reload in a loop. If a boot still cannot finish, the page shows a plain message with a Reload button instead of hanging silently.
- The wrong-size launch fix no longer rewrites the viewport setting while the page runs (that rewrite is what pulled the layout in from the screen edges). A stuck-size launch now spends one of the budgeted reloads instead, and the layout runs edge to edge again.

## November 10, 2026 · build 20261110T370000Z
- Fix for a cold open that could come up squeezed to part of the screen with nothing loaded: when the phone hands the app the wrong screen size at launch, the app now spots the mismatch and corrects it, re-applying the viewport and reloading once if it persists.
- If the first paint ever stalls, the app now reloads itself once instead of sitting on "Fetching the latest delayed quotes" forever, and says so in plain text if it still cannot load.

## November 10, 2026 · build 20261110T360000Z
- Lighter boot: quotes from a cache less than 5 minutes old are used as-is with no new pull (reload, the Refresh button, and pull-to-refresh still force a fresh pull).
- 52-week data: the same-day saved baseline is used directly, and any new 52-week fetch now covers only the stocks in the current view instead of the whole market.
- The daily check for newly listed stocks runs at most once a day, a few seconds after the map paints, and never during a first-ever session.
- Searching Filters for a stock that is not on the map yet now looks it up live and offers to add it, so a brand-new listing can join the map the day it starts trading.

## November 10, 2026 · build 20261110T350000Z

- The page now lays out at its final size before any data loads: controls, stats, and the map no longer change height or width as quotes arrive.
- Quote card: everything is centered, "Today" is small, the corners outside the rounded border are transparent for pasting on any background, and a small $tockBurn logo sits at the bottom right.

## November 10, 2026 · build 20261110T340000Z

- Quote card redesigned: the ticker and the % move are now the same size, only the % number is colored (Today is white), the card height fits its content, and the whole card gets a green or red border matching the day's direction.

## November 10, 2026 · build 20261110T330000Z

- Stock and index details now open with a shareable quote card (logo, ticker, company, the % move as the headline, price), with Share and Copy buttons that send just that card as an image.
- A Robinhood app icon on the detail page opens the stock in Robinhood; the S&P 500 opens VOO and the Nasdaq 100 opens QQQ.
- Fixed the map rendering shorter for a moment after a pinch zoom; its height now stays put while zoomed.

## November 10, 2026 · build 20261110T320000Z

- While pinch-zoomed, a floating 1x button (same style as the fullscreen exit button) appears on the map; tapping it returns to the full view.

## November 10, 2026 · build 20261110T310000Z

- Pinch zoom now goes to 20x (was 6x), so the smallest tiles can be opened up to full readable size.

## November 10, 2026 · build 20261110T300000Z

- The Gradient grouping is now named "Gradient AX". Label only; the layout and saved settings are unchanged.

## November 10, 2026 · build 20261110T290000Z

- Fixed pinch zoom snapping back to the full view on its own: refreshes and small layout shifts no longer reset a zoom, stray clicks after a pan can no longer be misread as a double-tap, and a new build arriving no longer reloads the page out from under an active zoom.

## November 10, 2026 · build 20261110T280000Z

- Pinch zoom is smooth now: no more shaking, ghosting, or the map flashing tiny during zoom. The sharp layout swaps in invisibly once your fingers lift, and panning glides without redrawing until you reach an edge.

## November 10, 2026 · build 20261110T270000Z

- Roku fix, second pass: the quote feed was dating its after-hours placeholder with the current day, which let a delisted name's final session pass as a live trade. The extended date now counts only when that quote is actually live, and symbols the feed explicitly reports as having no quote are marked not traded, so delisted names reliably go inert.

## November 10, 2026 · build 20261110T260000Z

- Pinch to zoom on the map (touch devices): pinch 1x to 6x and the map re-lays out sharply at the new size, drag to pan while zoomed, double-tap toggles 1x / 2.5x. New Appearance toggle "Pinch zoom" (on by default) turns it off and resets any zoom.

## November 10, 2026 · build 20261110T250000Z

- Delisted or halted stocks whose quote feed still serves their last session (Roku was the visible case) are now treated like names that did not trade today: no daily move, no 52-week marks, and no place in the map under Price x Vol sizing, judged by the quote's own last-trade date against the most recent trading day.

## November 10, 2026 · build 20261110T240000Z

- Loads are instant now: every open paints immediately from the newest quotes saved on the device, whatever their age, then fresh quotes update the map in place. No more black, empty map while waiting.
- The 52-week highlights, tile borders, and the near/trophy pills are there from the first paint on a same-day reload, using today's saved 52-week baseline until the live pull confirms it. A previous day's baseline is never reused.

## November 10, 2026 · build 20261110T230000Z

- Fixed the near and new-extreme pills and tile borders going missing on loads served from the 5-minute quote cache: those loads now also pull the 52-week baseline so the marks can be judged, instead of waiting for the next full refresh.

## November 10, 2026 · build 20261110T220000Z

- Fixed the near-52-week pill (and the trophy pill) going missing on desktop: the stats row's space-trimming pass could hide them even when there was room. The trimming now only applies at phone widths.

## November 10, 2026 · build 20261110T210000Z

- The stats line's flat count no longer carries the "/ unknown" wording; it reads just "N flat" again. Counts are unchanged.

## November 10, 2026 · build 20261110T200000Z

- Tapping or clicking anywhere on the detail panel besides its buttons now closes it (a drag or scroll on the panel does not).
- The Show dropdown gains Top 250 and Top 1000.
- Zero-volume guard: a stock that has not traded today (no volume and no extended-hours print in the live quotes) no longer earns 52-week high/low marks, no longer appears on the map under Price × Vol sizing, and no longer shows a daily move. Names that traded, including premarket, are unaffected.

## November 10, 2026 · build 20261110T170000Z

- Stock detail layout: Daily move is now top-left, Market cap top-right, and Price sits bottom-left directly under the move.
- The Daily move value is colored neon green when up and fire truck red when down (grey only at exactly 0%); the index detail's Move value uses the same coloring.
- Fixed the detail header alignment: the logo no longer inherits the tile logo nudge, so it lines up exactly with the ticker and company name.

## November 10, 2026 · build 20261110T160000Z

- In the stock detail, the session range and 52-week range scales now stack as full-width rows of the same width (the session scale no longer sits squeezed in a half-width column), and the price label on each scale can no longer overlap the "% of range" text at any position.
- The index detail view (S&P, Nasdaq Composite, Nasdaq 100) now shows the same two range scales: a session range from the day's low and high, and a 52-week range wired from the quote feed, shown when the feed supplies it.

## November 10, 2026 · build 20261110T140000Z

- Tapping a stock now opens its full details directly. The old first panel still exists as a hover preview on computers with a mouse; on touch devices a tap goes straight to details.
- The detail sheet is smaller and cleaner: it fits its content with no blank space at the top, the close button floats in the corner, there is no heading, no blur or dim over the map behind it, and the delayed-quotes disclaimer line is gone (the Quotes fetched row stays).
- Session low and high are now a line scale with the current price marked, in the same style as the 52-week range. The Price × Vol and Volume rows were removed.
- The index detail view (S&P, Nasdaq Composite, Nasdaq 100) now uses the same sheet and layout as the stock detail.
- 52-week high/low marks are judged against the quote feed's own 52-week range, captured fresh each session, instead of stored data that could go stale. A stock that set its extreme yesterday no longer shows a false "new high today", and the detail view's range scale uses the same feed range.
- An open detail view now refreshes itself when live quotes arrive, so the range scales appear as soon as the first quote pull lands.

## November 10, 2026 · build 20261110T120000Z

- The Nasdaq Composite header figure now calculates its own extended-hours move from its constituent stocks (weighted by market value, the same construction the index itself uses), so it no longer sits on the previous day's move while the S&P and Nasdaq 100 show extended quotes. It is tagged EXT when calculated, and REG when it falls back to the regular close: very early premarket, after 8 PM, and on weekends.
- The map now keeps its own stock list current with no outside help: in the background (first open each day, hourly while open, and on pull to refresh) it checks the full exchange listings and adds anything new, so an IPO joins the map the same day it starts trading. New Nasdaq listings also join the Composite calculation automatically once they trade.
- A short line in the Nasdaq Composite detail view shows when the figure is calculated from constituents and how much of the index the calculation covers.

## November 9, 2026 · build 20261110T100000Z

- SpaceX (SPCX) now uses the official SpaceX X logo in white on black, drawn large so it stays recognizable on small tiles.
- Industry emoji updates: Semiconductors now 🖲️, Electronic Components 🔩, Natural Gas Distribution ⛽. The fire emoji no longer marks any group.
## November 9, 2026 · build 20261110T090000Z

- Tiles never show a % move by itself anymore: the ticker outlasts the %, and wide flat tiles put logo, ticker, and % on one line.
- Treemap layout caps tile shapes at about 4:1, so tall unreadable slivers get readable width from their neighbors; group totals and areas are unchanged.
- New Appearance option: a Price tile toggle (off by default) that shows the stock price under the ticker on tiles with room for it.
- Sector and industry group headers now start with an emoji. Industries without a good match stay plain.
- The near 52W high/low filter pill now shows the Within % it filters by, and updates live when the setting changes.
- SpaceX has a new logo, a big white X on black. The Apple, Tesla, and Nvidia logos are recentered in their circles.
- On desktop, the fill button now fills the browser window instead of taking over the whole monitor.
- Starting defaults: marks glow set to Inner, Near 52W marks on with Within 3%, marks border 1px.
- Control dropdowns line up evenly with the other controls; labels now read Price × Vol, % Move, and All Moves.
## Nov 9, 2026 · stamp 20261110T040000Z
- Quick Moves gains a ±0.5%+ option (All moves, ±0.5%+, ±1%+, ±2%+, ±5%+).
- The index dropdown's All US option now reads "🇺🇸 All US".
- New starting defaults: 52-week marks glow starts at Inner, and Near 52W starts on with Within at 5%. Settings you already saved on a device are unchanged.

## Nov 9, 2026 · stamp 20261110T030000Z
- The ~ on the near filter button is sized up to match the trophy, so the two buttons read as a pair.
- Dropdown text is centered in every closed dropdown.
- The header fits on one row when there is room: on the folded phone, the brand, the three index cells, and the share and refresh buttons share a single row instead of the buttons dropping to their own line. On narrow phones that cannot fit it, the buttons keep their own row.

## Nov 9, 2026 · stamp 20261110T010000Z
- Marks filter buttons are always combined, at every screen width: one near button (~ counts) and one trophy button (new highs/lows counts). The four separate pills are gone. Filters saved as a single side (near highs only, for example) load converted to the combined filter.
- Control rows stretch to the full width evenly: no more blank space trailing off on the right of the control groups, on wide screens or phones.
- NAS 100 in the header no longer hides at a fixed screen width. It hides only when the header row genuinely overflows, so it stays visible on the folded phone; it never hides while Nasdaq 100 is the selected index.
- The brand strip now appears only on the Duo unfolded in portrait, which is the one pose it protects. It no longer appears when the phone is folded; there the brand sits on the header row like everywhere else.

## Nov 9, 2026 · stamp 20261109T230000Z
- The Within % control is a dropdown now (1%, 3%, 5%, 10%, 20%, 50%); no more fighting a text field that reformatted while typing.
- Every stats pill is a filter: tap new highs, new lows, near highs, or near lows to filter the map to just those tiles. Counts always describe the full set, filters stack with the up/down filter, and tapping the total pill clears everything. Near buttons come before the new-extremes button, which always carries a 🏆 and shrinks to 🏆 plus a total count when space is tight.
- The map heading is one line: index flag or name, the pills, the period as a short code (1D, 1D EXT, 1D COM), and the full-screen button. All US listings shows as 🇺🇸. Wordy text removed: no grouping caption, no "USD", no descriptive notes in the Appearance panel.
- Controls take less room, so more map shows on load (about 87px more at phone width): shorter dropdown labels (Sector, Gradient, Mkt cap, From 52W high), the view dropdowns share one row, session buttons read Reg / Ext / Com on small screens, the All US dropdown moved into the Filters/Appearance row, session buttons hide when the period is not 1D, and row spacing is tighter.
- On narrow screens: the Solo/Duo toggle hides (Duo comes back on wider screens), the "by @ELAN" byline hides, and the NAS 100 header cell hides unless Nasdaq 100 is the selected index.

## Nov 9, 2026 · stamp 20261109T150000Z
- 52-week marks are now session-gated: on a trading day they only ever describe that day's session, and only once it opens. Before the bell, the previous session's marks no longer show (this morning's map would have carried Friday's extremes into Monday). On weekends and holidays the last session's marks stay visible, and the detail tag names the day ("New 52W low Fri") instead of saying "today".
- Detail panel gains Session low / Session high rows, dated when they are not from today, so the number behind a mark is right there to check.
- New proximity marks (off by default): a "Near 52W high/low" toggle with an adjustable "Within %" (default 1%) in the marks group. Stocks within the threshold of their 52-week high or low get a border only (never glow), outline count pills in the stats line, and a detail tag with the exact distance ("Within 0.4% of 52W high"). A true new extreme always wins over proximity. Open question: whether proximity should be exclusive with the new-extreme marks (one or the other) rather than stacking.

## Nov 7, 2026 · stamp 20261109T023000Z · bd71e00
- 52-week marks get their own colors: "New high color" and "New low color" pickers in the marks group (defaults fluorescent green #2BFF5E and fire truck red #FF2A1E), driving tile borders and glow, the stats-line count pills, and the detail panel tag.
- Appearance dock reorganized: most-used controls on top (Map size + Color by, then Full color at + Grey within). No control sits alone on a full-width row; % move cap pairs with Tile text just above the themes.
- Stats total pill fixed: it always shows the full direction-neutral count (it is the tap-to-clear-filter button) and reads "Top N" when the screen is wide enough.

## Nov 8, 2026 · cfff2f2
- 52-week marks defaults settled: master toggle on, glow None (border only), border width 0.5px.

## Nov 7, 2026 · d22af2d
- Opening session rule refined: before the 9:30 AM open the app opens on Extended (just the extended-hours move), not Combined. Combined remains the default after the close and on non-trading days.

## Nov 7, 2026 · a968062
- Closing the stock detail panel now clears the tile's white selection border.
- (Superseded the same day by d22af2d: opening session before the bell changed from Combined to Extended.)

## Nov 7, 2026 · d2c2685
- 52-week new high / low marks added: tiles that print an intraday new 52-week high or low get an edge treatment, with counts in the stats line and a range line plus tag in the detail panel. Appearance gains a marks group (toggle, glow mode, border width).

## Nov 7, 2026 · a03f955
- Split view renamed Solo / Duo.
- New grouping: "Gainers top, Losers bottom" as a loose flowing layout (an earlier rigid-rows version was scrapped), plus "Green to Red gradient".
- New Size by option: Equal size. New Color by option: distance from 52-week high.
- App opens on the current trading session.

## Nov 6, 2026 · 3d781cb (with 0c22320)
- Tile % move restored during Regular session (it had been hidden by session gating) and put behind the "% move" Appearance toggle, default on.
- Appearance tile toggles: Logo, Ticker, Company, % move.
- Fit screen map sizing now ignores the text below the map.
- Pages deployment jam cleared (two infra commits, not listed).

## Nov 6, 2026 · stamp 20261106T230000Z · 69f24f2
- Three header index cells: S&P, NAS (Nasdaq Composite), NAS 100, all following the Period control.
- Nasdaq Composite added as an index option (membership from the feeds' exchange data).
- Appearance and Filters become half-height docks: the page scrolls behind them, changes apply live, OK closes, no map redraw.
- Orange accents replace lavender everywhere.
- Stats line becomes tappable pill buttons (up / down / total) with active fills.
- Gainers / Losers grouping added.
- Map size gains Square and percentage heights; Full color becomes a dropdown with Custom; font ranges widened.
- Fill mode group zoom gains a back button.
- Export Text size becomes a three-position control: Min, As-is, Max-fit.
- Data and Import removed entirely.

## Nov 5, 2026 · stamp 20261106T041500Z · d9f0338
- Header cells follow the Period control for 1W and longer: they show the cash index's period move, no EXT or FUT tags. 1D behavior unchanged.

## Nov 5, 2026 · stamp 20261106T030000Z · 1c3e401
- Header basis fix: Extended and Combined now use the SPY/QQQ extended-hours segment move (EXT tag), with futures only as the overnight and weekend fallback (FUT tag). Fixes Combined double-counting the day's move.
- Themes cleaned to 12: Vivid, Acid, Jewel, Deep removed (devices on them fall back to Classic), Ember renamed Forge, Ultraviolet's negative extreme deepened to navy.
- Tile text default becomes Contrast.

## Nov 5, 2026 · de79477
- Auto color scale: saturation point follows the 98th percentile of the moves actually on screen.
- Eight new themes plus a Custom theme from two picked colors; theme rows get example strips.
- Tile text setting added (Contrast, White, Black, Negative).
- Second tap on the selected header cell opens the index detail popup.

## Nov 5, 2026 · 76aa645
- % move sizing becomes linear with an optional cap in Appearance (default 25%, scaled per period, can be off).
- Direction filter now applies after the Top N cut.

## Nov 5, 2026 · 876273e
- Tappable up/down direction filter added.
- % move sizing introduced (square-root form; made linear later the same day).
- Folded portrait: Export and Refresh move to the index row, clear of the floating status widget.

## Nov 5, 2026 · the Duo fixes (06e63f4, 6d253cc, 3f98bb1, 84fa669, 168a180, 7c89062, d11c921)
- iOS Home Screen app mode in unfolded portrait reserves a dead strip at the top that swallows taps. Fix: in exactly that mode, an 82px brand strip holds the $tockBurn lockup and clears the dead zone; sheets start below it.
- Fill-screen mode restructured as a layer over the intact page so the map reaches the physical bottom edge; scroll held by guards instead of a lock.
- Duo verdict from Elan: "Much better"; fill confirmed working in both orientations. A copy of that morning's build lives at /old/ for comparison.

## Nov 5, 2026 · e006aa8, a7773e2, 2766711, b9c5af5
- Fill-screen map mode added; group sectors checkbox removed.
- S&P and NAS header cells become tappable index selectors.
- Pull-to-refresh added.
- Early attempts at the Duo dead-zone fix (header inset and stacking hardening), later bisected and replaced by the brand strip above.

## Nov 5, 2026 · af41475, c6f8290
- Self-update check added: the page notices a newer published build and swaps to it once.
- Export header redesigned as a three-zone band (counts, brand lockup, index boxes).
- Header index cells added (S&P and NAS first), futures-aware with the FUT tag.

## Nov 4, 2026 · 067d335, 7ea165b, 9f3d552
- Three session modes added: Regular, Extended, Combined (compounded, not added).
- Tile text overhaul: all three elements on small tiles, scaled padding, one-decimal percents on small tiles, font and padding sliders.
- Flaming-$ favicon and apple-touch icon.

## Nov 4, 2026 · ae847bf
- Renamed from MarketHeat to $tockBurn: fire branding, "$tockBurn by @ELAN", tagline "Stocks on fire", repo renamed to ElanX/burn (URL elanx.github.io/burn). Artifact slug and on-device settings keys intentionally unchanged so settings survive.

## Nov 3 to 4, 2026 · beginnings
- First MarketHeat builds published to GitHub Pages (repo ElanX/heat) through a browser upload plus Actions rename flow, after the web editor proved unable to handle the 3 MB single file. The deploy-key git flow replaced it on Nov 4 and is the publish path ever since.
