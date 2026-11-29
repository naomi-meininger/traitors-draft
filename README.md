# The Traitors Draft League

A fantasy draft league website for **The Traitors US, Season 5** (Peacock, premieres Thursday, Jan 14, 2027 at 9pm ET).

- **Google sign-in**: friends sign in, name their team and join.
- **Round table snake draft**: the commissioner shuffles the order, and each team picks on its turn, live for everyone.
- **Live standings**: after each episode, each player logs what happened to their own picks (shields, murders, banishments, Traitor reveals). The commissioner can log for anyone and delete mistakes. Every entry shows who logged it, and everyone's points update instantly.
- **Editable scoring** and a **portrait gallery**: the commissioner can upload a photo for each player. Without one, the player shows as a hooded cloak.

It's a static site (`index.html`) hosted on GitHub Pages, with Firebase (free Spark plan) for sign-in and the shared database.

## Links

- **Live site:** <https://naomi-meininger.github.io/traitors-draft/>
- **Firebase project (`traitors-fantasy-draft`):** <https://console.firebase.google.com/project/traitors-fantasy-draft/overview>
  - [Web app config](https://console.firebase.google.com/project/traitors-fantasy-draft/settings/general/web:NDI3MzU4N2ItOGI2ZS00NjI1LTlkMDEtZTkxNDdlYTY2OWI3) (values live in [`firebase-config.js`](firebase-config.js))
  - [Authentication: users and authorized domains](https://console.firebase.google.com/project/traitors-fantasy-draft/authentication/users)
  - [Firestore data](https://console.firebase.google.com/project/traitors-fantasy-draft/firestore/databases/-default-/data)
  - [Firestore rules](https://console.firebase.google.com/project/traitors-fantasy-draft/firestore/databases/-default-/rules) (keep in sync with [`firestore.rules`](firestore.rules))

## One-time setup (about 10 minutes)

1. **Create a Firebase project.** Go to <https://console.firebase.google.com>, click **Add project**, give it a name (e.g. `traitors-draft`) and turn Google Analytics off. No billing is needed.
2. **Turn on Google sign-in.** Go to **Build → Authentication → Get started → Sign-in method → Google → Enable**, choose a support email and save.
3. **Allow your site's domain.** In **Authentication → Settings → Authorized domains**, click **Add domain** and enter `naomi-meininger.github.io`.
4. **Create the database.** Go to **Build → Firestore Database → Create database**, pick a location near you and start in **production mode**.
5. **Paste the security rules.** In Firestore, open the **Rules** tab, replace everything with the contents of [`firestore.rules`](firestore.rules) and click **Publish**.
6. **Get your web config.** Go to **Project settings** (gear icon) → **Your apps** → the **</>** (Web) icon, register an app (no hosting needed) and copy the `firebaseConfig` values.
7. **Paste the config.** Edit [`firebase-config.js`](firebase-config.js) in this repo (the pencil icon on GitHub works), replace each `PASTE_…` value, and commit. The web config is meant to be public; the rules protect the data.
8. **Open the site** at <https://naomi-meininger.github.io/traitors-draft/>. Sign in, then click **Create the league**. Whoever creates the league becomes the commissioner. The commissioner can still join and play, and can hand the role to any player who has joined (**Hand the commissioner role to…** under Teams).

## Running the league

1. Send friends the link. They sign in with Google and name their team.
2. As commissioner, set the league name and press **Start the draft** once everyone has joined. The site splits the 23 players evenly: each team gets 23 ÷ teams players, rounded down. Everyone is drafted when it divides evenly; otherwise the last few go undrafted so no team has more players than another.
3. Teams pick on their turn. You can pick for an absent team, undo the last pick or reset the draft.
4. After each episode, everyone logs events for their own picks in the **Scoring log**. **My players still in survived this episode** gives survival points in one click (the commissioner's version covers everyone).

## Troubleshooting sign-in

The sign-in message ends with a Firebase error code in brackets.

- `auth/unauthorized-domain`: add `naomi-meininger.github.io` under **Authentication → Settings → Authorized domains**.
- `auth/operation-not-allowed`: enable **Google** under **Authentication → Sign-in method**.
- `auth/configuration-not-found`: the API key in `firebase-config.js` can't find this project's sign-in setup.
  1. Compare every value in `firebase-config.js` with **Project settings → General → Your apps → SDK setup and configuration → Config**, then re-paste.
  2. In [Google Cloud → APIs & Services → Credentials](https://console.cloud.google.com/apis/credentials?project=traitors-fantasy-draft), open **Browser key (auto created by Firebase)**. Under API restrictions, either choose **Don't restrict key** or make sure **Identity Toolkit API** is in the list. Under website restrictions, either set none or include `naomi-meininger.github.io/*`.
  3. In [Google Cloud → Identity Toolkit API](https://console.cloud.google.com/apis/library/identitytoolkit.googleapis.com?project=traitors-fantasy-draft), make sure it says **API Enabled**.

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

## Data layout (Firestore)

| Path | Contents | Who can write |
|---|---|---|
| `league/main` | name, roster size, status, draft order, point overrides, commissioner uid | commissioner |
| `teams/{uid}` | team name, owner's display name | that player |
| `picks/{playerId}` | pick number, team, player | that team during the draft, or the commissioner |
| `events/{id}` | player, event type, episode, who logged it | the team that drafted that player, or the commissioner |
| `photos/{playerId}` | resized JPEG as a data URL | commissioner |

Cast list from Peacock's Season 5 announcement (Nov 17, 2026). Not affiliated with Peacock or NBCUniversal.
