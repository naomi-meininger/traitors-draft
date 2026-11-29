# The Traitors Draft League

A fantasy draft league for **The Traitors US, Season 5** (Peacock, premieres Thursday, Jan 14, 2027 at 9pm ET).

- **Round table draft**: a snake draft around a round table with all 23 players. The commissioner shuffles the order and teams pick on their turn.
- **Live standings**: the commissioner logs what happens each episode (shields, murders, banishments, Traitor reveals). Every team's points update right away for everyone.
- **Scoring log and editable rules**: point values can be changed in the page.
- **Portrait gallery**: the commissioner can upload a photo for each player. Without one, the player shows as a hooded cloak. Each portrait links to Peacock's official cast page.

## Default scoring

| Event | Points |
|---|---:|
| Survived an episode | 2 |
| Won a shield | 5 |
| Mission standout | 3 |
| Voted for a Traitor at the round table | 2 |
| Survived a round table with votes against them | 3 |
| Revealed as an original Traitor | 10 |
| Recruited or blackmailed into a Traitor | 8 |
| Got a murder past the castle (per Traitor) | 3 |
| Alan Cumming moment (commissioner's bonus) | 3 |
| Made the final | 10 |
| Won a share of the pot | 25 |
| Murdered / Banished | 0 (stops scoring) |

## Where it runs

`index.html` is one self-contained page. It runs as a Claude artifact on claude.ai and stores shared data through the artifact runtime (`claude.use("db")`, `claude.use("user")`, `claude.use("assets")`), which handles teams, picks, scoring events and photos.

If you open the file anywhere else (locally, or on GitHub Pages), it still shows the table, the cast and the rules. Joining, drafting and scoring need the claude.ai version, because those features need the shared database. To host it on its own, swap the `db` calls for a backend such as Firebase or Supabase.

### Data layout

| Path | Contents | Who can write |
|---|---|---|
| `league/main` | name, roster size, status, draft order, point overrides | commissioner |
| `teams/{userId}` | team name | each player writes their own |
| `picks/pNNN` | pick number, team, player | any contributor (on their turn) |
| `events/{id}` | player, event type, episode | commissioner |
| `photos/main` | map of player id → uploaded asset id | commissioner |

Cast list from Peacock's Season 5 announcement (Nov 17, 2026).
