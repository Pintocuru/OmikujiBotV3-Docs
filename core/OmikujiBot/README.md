# OmikujiBOT OmikujiBot

Last Updated: 2026/12/01

OmikujiBot is software for building applications that run on "OneComme", a comment app for streamers. The shared OmikujiBot engine consists of components such as Generator, Console, and Plugin, and the included features and usage vary depending on the distribution package.

Generator can be used without the Plugin. On the other hand, Console is a general-purpose operation and management environment providing user management, Generator information viewing, and more, and requires both the Plugin and a server. Plugin is a dedicated OneComme plugin for OmikujiBot that handles engine extensions and integration with Console.

This template includes the contents of the following packages.

- [おみくじBOT ストロベリーショコラ StrawberryChocolate](https://pintocuru.booth.pm/items/7733810)
- [おみくじBOT 命の砂時計 LifeHourglass](https://pintocuru.booth.pm/items/9219010)

## Intro

- This software is based on the features of [OneComme](https://onecomme.com/).
- Use this software at your own risk.
- Specifications are subject to change without notice.

## Features

![](../../images/OmikujiBot-1792770376331.webp)

### 🎯 OmikujiBot Engine

The OmikujiBot engine provides the following features and mechanisms depending on the purpose of the distribution package:

- **Generator**: Processes events such as comments and generates content to display on the stream screen. Can be used without the Plugin.
- **Console**: A general-purpose operation and management environment providing user management, Generator information viewing, games, and more. Requires the Plugin and a server.
- **Plugin**: A dedicated OneComme plugin for OmikujiBot. Provides a server API, feature extensions, and integration with Console.
- **Editor**: In supported packages, you can edit configuration data to customize features and display.

### ✨ Package-specific Features

Included features vary by package. For the actual available features and how to use each package—such as omikuji, counters, games, and user management—please refer to each package's README.

## Installation

> Please refer to the "Installation" section in each package.

### Display "Width" when showing the Generator in OBS

![](../../images/OmikujiBot-1792770445579.webp)

- The display size is flexible and supports both compact and wide layouts.
- The maximum width is `2xl = 42rem` (672px) and the minimum width is `10rem` (160px).
  - Going outside this range may cause layout issues such as overflow.

## Usage

> Use cases vary by package, such as bots, counters, and mini-games. For details, please refer to the Readme below.

- [おみくじBOT ストロベリーショコラ StrawberryChocolate README](/common/StrawberryChocolate/README.ja.md)
- [おみくじBOT 命の砂時計 LifeHourglass README](/2026-Q4/LifeHourglass/README.ja.md)

## Customization

### Freely edit omikuji with "OmikujiBOT Editor"

![](../../images/customization-1795668624968.webp)

- Some distribution packages include the **OmikujiBOT Editor** (an app for editing omikuji data).
- You can launch it by opening **`editor.html`** located in the same folder as the app.
- For details, see the [OmikujiBOT Editor README](/core/ConfigEditor/README.md).

## FAQ

For OneComme features, see the [FAQ](https://onecomme.com/docs/faq) or the [Setup Guide](https://onecomme.com/docs/guide).

> For details on omikuji contents and editor-related topics, see the [FAQ](/core/ConfigEditor/README.md#faq) in the [OmikujiBOT Editor README](/core/ConfigEditor/README.md).

## Troubleshooting

For OneComme features, see the official [Troubleshooting](https://onecomme.com/docs/trouble-shooting) page or the [Setup Guide](https://onecomme.com/docs/guide).

### Settings, display, and audio

- [Q. The BOT comments move on their own even when hidden on the OBS side](/template/en/troubleshooting/OmikujiBot/troubleshooting_ObsSoundPage.md)
- [Q. I want to add character images](/template/en/troubleshooting/OmikujiBot/troubleshooting_CharacterImagePage.md)
- [Q. WordParty audio does not come through the stream](/template/en/troubleshooting/OmikujiBot/troubleshooting_WordPartyPage.md)

### Omikuji

- [Q. The omikuji does not react to comments](/template/en/troubleshooting/OmikujiBot/troubleshooting_CommentOmikujiPage.md)
- [Q. The omikuji is not reflected in the YouTube comments](/template/en/troubleshooting/OmikujiBot/troubleshooting_OmikujiPlatformPage.md)

## Credits

### ♫ Sound Effects & Jingles

- Summarized in [Sound Effects & Jingles License](sub/sounds.md).
  - All sound effect data included in this app is [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Each package uses various illustration assets. For details, please refer to the Readme below.

- [おみくじBOT ストロベリーショコラ StrawberryChocolate README](/common/StrawberryChocolate/README.ja.md)
- [おみくじBOT 命の砂時計 LifeHourglass README](/2026-Q4/LifeHourglass/README.ja.md)

## License

### Application (Generator, Editor, Plugins)

- Copyright © 2023-2027 Pintocuru
- This software (OmikujiBOT) is provided under the Apache License 2.0.
- As long as you follow the license terms, you may use, copy, modify, redistribute, and commercially exploit this software.
- The official distribution locations are GitHub and the individual packages provided on BOOTH.
- Data, illustrations, and sounds included in packages are outside the scope of this license. Please check the license of each package.
- This software is provided "AS IS", without warranty of any kind, express or implied.

## Version

> For a detailed change history, see the [Releases](https://github.com/Pintocuru/OmikujiBot-Docs/releases) page.

***

Author: Pintocuru @pintocuru

[Twitter](https://twitter.com/pintocuru) | [YouTube](https://www.youtube.com/@pintocuru) | [GitHub](https://github.com/pintocuru)
