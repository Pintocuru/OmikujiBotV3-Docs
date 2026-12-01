# OmikujiBOT Console LiveConsole

Last Updated: 2026/12/01

An application for "OmikujiBOT" (used with the comment app for streamers "OneComme") to perform live stream operations, view records, and play browser games.

## Intro

- This software is based on the features of [OneComme](https://onecomme.com/).
- Use this software at your own risk.
- Specifications are subject to change without notice.

## Features

![](../../images/ManagerPlugin-1796022231921.webp)

### Console for live stream operations, viewing records, and browser games

- **OmikujiBOT Console** works in conjunction with [OmikujiBOT Plugin](/core/EditorPlugin/README.md) to perform live stream operations, view records, and play browser games.
- It is opened and used in a browser. It is intended to be displayed on a sub-monitor or similar during a stream.

### Main Features

![](../../images/LiveConsole-1796024463022.webp)

1. **View Event Logs**
   - Displays omikuji and game results in chronological order.
   - Check who got what result and when during your stream.
2. **View Rankings**
   - Check rank, user, score, and record time for each game.
   - Displays both the label (e.g., Daikichi) and the score used for comparison.
3. **View User Stats**
   - Check play count, total points, personal best, and last played time for each user.
4. **Control Generator UI**
   - Manually add or adjust scores for each user.
   - Group users into teams (colors) and display total scores per team.
   - Reorder seating positions and reflect them on the user board in OBS.
   - Manually add users who haven't commented.

## Installation

This app requires **OmikujiBOT Plugin** as a prerequisite.

- [Install the plugin in OneComme](../../template/jp/installation/installation_PluginPage.md)

## Usage

### How to launch

1. Launch OneComme and turn **ON** the OmikujiBOT Plugin.
2. Display your stream's OmikujiBOT (generator) in OBS as usual.
3. Open the Console (`console.html`) in your browser.

### Screen overview

- **Refresh**: Reloads the latest data.
- **Events**: View a list of omikuji and game records. If there are no records, "まだ記録がありません" (No records yet) is displayed.
- **Rankings**: Check rank, user, score, and record time.
- **Team Totals**: Displays total scores per team as a bar.
- **User Stats**: Check play count, total points, and personal best per user.
- **Seating**: Edit user seating order, teams, and scores. Manually added users and adjusted scores are also reflected.

### How to manually add a user

- Enter a name in "Add User" and click "Add".
- You can also set scores and teams for viewers who haven't commented (lurkers).

## FAQ

For OneComme features, see the [FAQ](https://onecomme.com/docs/faq) or the [Setup Guide](https://onecomme.com/docs/guide).

### Q. Can it be used at the same time as the Editor?

- Yes. The Console is a separate app from the Editor.
- However, while the Editor can work without the plugin, the Console requires the plugin.

### Q. What happens when I press "Clear" in OneComme?

- The user list held by the plugin is also reset.

## Troubleshooting

For OneComme features, see the official [Troubleshooting](https://onecomme.com/docs/trouble-shooting) page or the [Setup Guide](https://onecomme.com/docs/guide).

### Q. It stays on "Loading..." and nothing is displayed

- The plugin may **not be turned ON**. Check the plugin status in OneComme.
- Restart OneComme, then reopen the Console.

### Q. It displays "No records yet"

- An omikuji or game may not have been run yet.
- Try running an omikuji once using the comment tester.

## License

### Application (Generator, Editor, Plugins)

- Copyright © 2023-2027 Pintocuru
- This software (OmikujiBOT) is provided under the Apache License 2.0.
- As long as you follow the license terms, you may use, copy, modify, redistribute, and commercially exploit this software.
- The official distribution locations are GitHub and the individual packages provided on BOOTH.
- Data, illustrations, and sounds included in packages are outside the scope of this license. Please check the license of each package.
- This software is provided "AS IS", without warranty of any kind, express or implied.

### Sound Effects

- Sound effects use CC0 licensed material.
- For details, see the credits in the OmikujiBOT main app.

### Package Data

License terms (commercial use, modification, etc.) differ for each package. For details, please check each package's README or product page.

## Version

> For a detailed change history, see the [Releases](https://github.com/Pintocuru/OmikujiBot-Docs/releases) page.

***

Author: Pintocuru @pintocuru

[Twitter](https://twitter.com/pintocuru) | [YouTube](https://www.youtube.com/@pintocuru) | [GitHub](https://github.com/pintocuru)
