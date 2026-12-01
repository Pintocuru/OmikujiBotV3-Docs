# OmikujiBOT Plugin V3 ManagerPlugin

Last Updated: 2026/12/01

A companion plugin for "OmikujiBOT" that works with the comment app for streamers "OneComme".

## Intro

- This software is based on the features of [OneComme](https://onecomme.com/).
- Use this software at your own risk.
- Specifications are subject to change without notice.

## Features

![](../../images/ManagerPlugin-1796022336253.webp)

### Dedicated OmikujiBOT plugin supporting omikuji creation and management

- **OmikujiBOT Plugin** is a dedicated plugin that uses OneComme's plugin system to manage OmikujiBOT configuration data via a server.
- You can load and save configuration data and manage presets from the OmikujiBOT Editor.
- It is also used by server-linked features such as LiveConsole.

### Manage configuration data in one place

- Load and edit configuration data saved on the server.
- Save multiple configurations as presets and switch between them.
- Manage presets with duplicate, rename, and delete operations.
- Save edited configuration data to the server for use in generators and other tools.

## Installation

- [Install the plugin in OneComme](../../template/jp/installation/installation_PluginPage.md)

## Usage

### Loading configuration data

![](../../images/ManagerPlugin-1796022161292.webp)

- Once the plugin starts properly, you can manage configuration data via the server from the OmikujiBOT Editor.
- From "Open" in the editor, you can load configuration data in the following ways:
  - **Open from Local**: Loads a local `omikujiData.js`.
  - **Open from Generator**: Loads configuration data saved in the generator.
  - **Open from Preset**: Loads a preset saved on the server.

### Preset management

- Select and load presets saved on the server from a list.
- Organize presets into folders, with search and sorting support.
- Duplicate, rename, and delete presets.
- Save edited configuration data as a new preset or overwrite an existing preset.

### Generator data management

![](../../images/ManagerPlugin-1796022231921.webp)

- Also provides a feature to receive saved data sent from the generator and store it on the server.
  - Saved data can be loaded from the corresponding Console.
- Select and load saved data from the list.
- Delete unnecessary data from the list.

### LiveConsole server integration

- This plugin is also used by features that require server integration, such as LiveConsole.
- When using these features, make sure this plugin is running properly in OneComme.

## FAQ

For OneComme features, see the [FAQ](https://onecomme.com/docs/faq) or the [Setup Guide](https://onecomme.com/docs/guide).

### Q. Where is the data saved with "Save to Generator" stored?

- It is saved as managed data by the plugin.
- The saved file name is based on the `id` in OmikujiBOT's **App Info > Basic Info**.
  - Example: If the id is `abc123`, it is saved as `abc123.json`.
- You can load or delete this saved data from the "Package" tab in the editor.

### Q. Where is preset data managed?

- It is saved as presets managed by the plugin.
- Select the "Presets" tab under "Open" in the editor to view and manage saved presets from a list.

### Q. Can it be used alongside the old version (OmikenBOT Plugin)?

- It is not compatible with the old version, [OmikujiBOT Plugin OmikenBOT Plugin](https://pintocuru.booth.pm/items/6499304 "View product page"). Please use only the new plugin.

## Troubleshooting

For OneComme features, see the official [Troubleshooting](https://onecomme.com/docs/trouble-shooting) page or the [Setup Guide](https://onecomme.com/docs/guide).

### Q. No announcement appears even after installing the plugin

![](../../images/EditorPlugin-1792768531599.webp)

- Check that the plugin folder location is correct.
- Make sure you placed the extracted folder **as-is** into the plugins folder. Also check that you didn't move only the contents or create a nested folder.

### Q. Package management is not displayed

- Check that the plugin is **turned ON**. When started properly, OneComme displays the message `【おみくじBOT プラグイン】を起動しました`.
- Restarting OneComme may make it appear.
- If it still does not appear, try reloading the plugins.
- Also check that you placed the extracted folder **as-is** into the plugins folder.

### Q. The generator does not load the edited data

![](../../images/EditorPlugin-1795670577307.webp)

- Check that "OmikujiBOT Plugin" is properly installed and **turned ON**.
- Configuration data saved on the generator side can be loaded from the editor via "Open from Generator" or the "Package" tab.
- If saved data is not reflected, re-select the data to load in the editor and verify that the correct configuration data is open.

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
