# OmikujiBOT OmikujiBot

Last Updated: <% tp.date.now('YYYY/MM/DD') %>

OmikujiBot is software for building applications that run on "OneComme", a comment app for streamers. The shared OmikujiBot engine consists of components such as Generator, Console, and Plugin, and the included features and usage vary depending on the distribution package.

Generator can be used without the Plugin. On the other hand, Console is a general-purpose operation and management environment providing user management, Generator information viewing, and more, and requires both the Plugin and a server. Plugin is a dedicated OneComme plugin for OmikujiBot that handles engine extensions and integration with Console.

This template includes the contents of the following packages.

![common_StrawberryChocolateBooth](../../template/jp/_common/common_StrawberryChocolateBooth.md)

## Intro

![intro_Disclaimer](../../template/en/intro/intro_Disclaimer.md)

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

![common_StrawberryChocolateReadme](../../template/jp/_common/common_StrawberryChocolateReadme.md)

## Customization

### Freely edit omikuji with "OmikujiBOT Editor"

![customization_ConfigEditor](../../template/en/customization/customization_ConfigEditor.md)

## FAQ

![faq_OneComme](../../template/en/faq/faq_OneComme.md)

> For details on omikuji contents and editor-related topics, see the [FAQ](/core/ConfigEditor/README.md#faq) in the [OmikujiBOT Editor README](/core/ConfigEditor/README.md).

![troubleshooting_OmikujiBotSection](../../template/en/troubleshooting/troubleshooting_OmikujiBotSection.md)

## Credits

### ♫ Sound Effects & Jingles

- Summarized in [Sound Effects & Jingles License](sub/sounds.md).
  - All sound effect data included in this app is [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Each package uses various illustration assets. For details, please refer to the Readme below.

![common_StrawberryChocolateReadme](../../template/jp/_common/common_StrawberryChocolateReadme.md)

## License

### Application (Generator, Editor, Plugins)

![license_App](../../template/en/license/license_App.md)

## Version

![version_ReleasesLink](../../template/en/version/version_ReleasesLink.md)

![contact_Author](../../template/en/contact/contact_Author.md)

<%* await tp.user.expandEmbeds(tp) %>
