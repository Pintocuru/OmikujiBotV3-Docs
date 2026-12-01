# OmikujiBOT Console LiveConsole

Last Updated: <% tp.date.now('YYYY/MM/DD') %>

An application for "OmikujiBOT" (used with the comment app for streamers "OneComme") to perform live stream operations, view records, and play browser games.

## Intro

![intro_Disclaimer](../../template/en/intro/intro_Disclaimer.md)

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

![faq_OneComme](../../template/en/faq/faq_OneComme.md)

### Q. Can it be used at the same time as the Editor?

- Yes. The Console is a separate app from the Editor.
- However, while the Editor can work without the plugin, the Console requires the plugin.

### Q. What happens when I press "Clear" in OneComme?

- The user list held by the plugin is also reset.

## Troubleshooting

![troubleshooting_OneComme](../../template/en/troubleshooting/troubleshooting_OneComme.md)

### Q. It stays on "Loading..." and nothing is displayed

- The plugin may **not be turned ON**. Check the plugin status in OneComme.
- Restart OneComme, then reopen the Console.

### Q. It displays "No records yet"

- An omikuji or game may not have been run yet.
- Try running an omikuji once using the comment tester.

## License

### Application (Generator, Editor, Plugins)

![license_App](../../template/en/license/license_App.md)

### Sound Effects

![license_SoundEffect](../../template/en/license/license_SoundEffect.md)

### Package Data

![license_PackageGeneric](../../template/en/license/license_PackageGeneric.md)

## Version

![version_ReleasesLink](../../template/en/version/version_ReleasesLink.md)

![contact_Author](../../template/en/contact/contact_Author.md)

<%* await tp.user.expandEmbeds(tp) %>
