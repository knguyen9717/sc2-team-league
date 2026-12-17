# SC2 2v2 League — Browser Prototype

Open `index.html` in a modern browser. No installation necessary.

## Included
- All-time and monthly leaderboard, with country flags next to player names.
- Clickable player profiles with alternate Battle.net names and statistics.
- Player entry/editing.
- Game Night with 4+ attendees, one active 2v2 at a time.
- Winner Stays, Split Teams, FIFO challenger rotation and Take a Break.
- Automatic MMR-based teams, plus optional manual team assignment.
- Match history, browser persistence and JSON export/import backup.
- Elo-style team rating (K=32, 2v2 teams treated by average MMR).
- Provisional (<10 games), Diamond (<200 MMR), Master (200+), Grandmaster (500+ and top 10% eligible) are the *planned* ranking rules. Current prototype badge only checks the provisional and MMR thresholds; top-10% eligibility is enforced only when at least 10 eligible players have completed 10 matches.

## Limits (important)
This is a *local testing prototype*, not a published website, authentication solution, secure leaderboard, or shared database. Different browsers have independent records. Anyone with access to the browser can change results. It cannot create StarCraft II games. Game hosts must enter verified results manually.

## Deployment plan
1. Create a separate public GitHub repository called `sc2-team-league`, and upload `index.html`.
2. Enable Pages for the repository's main branch.
3. Add a Supabase project for **shared** players, matches, sessions, and role-based access.
4. Implement invitation-only Supabase Auth with Owner, Host, Player roles. Invitations must be accepted server-side, and only Owner/Hosts can create player profiles and submit results. Keep backend secrets out of client JavaScript.
5. Move match result handling to a server-side transaction to update ratings atomically, enforce winner-stays rules, and block duplicate submissions.
6. Test across devices before representing any leaderboard as live or authoritative.

This starter deliberately uses no account logins or exposed database credentials.

## League badge credits

Diamond, Master, and Grandmaster vector league badge assets in `assets/league/` are from [sc2-pulse/sc2-icons](https://github.com/sc2-pulse/sc2-icons), vector artwork © 2020 Oleksandr Masniuk and contributors, used under the MIT license. StarCraft II and related marks are trademarks of Blizzard Entertainment. League divisions shown by this project are custom and not official Blizzard rankings.
