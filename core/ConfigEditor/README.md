# OmikujiBOT Editor ConfigEditor

Last Updated: 2026/12/01

An application for editing data for the generator bot "OmikujiBOT", used with the comment app for streamers "OneComme".

This README is the manual for "OmikujiBOT Editor" bundled with OmikujiBOT packages distributed on BOOTH or GitHub.

- [おみくじBOT ストロベリーショコラ StrawberryChocolate](https://pintocuru.booth.pm/items/7733810)
- [おみくじBOT 命の砂時計 LifeHourglass](https://pintocuru.booth.pm/items/9219010)

## Intro

- This software is based on the features of [OneComme](https://onecomme.com/).
- Use this software at your own risk.
- Specifications are subject to change without notice.

## Features

![](../../images/ConfigEditor-1792763358075.webp)

### Dedicated editor to customize OmikujiBOT to your liking

**OmikujiBOT Editor** is a dedicated editor for [OmikujiBOT](/core/OmikujiBot/README.md). You can intuitively customize omikuji contents and effects.

1. **Freely configure omikuji probabilities, trigger conditions, and draw limits**
   - Freely change omikuji contents and effect timing
   - Freely set appearance probabilities, even rare odds like 1/65536
   - Freely set trigger conditions such as "Members only" or "Gifts"
   - Limit the number of draws (e.g., once per day, spam prevention)
2. **"Placeholder" feature supporting diverse omikuji results**
   - Supports everything from simple weighted draws to advanced omikuji using placeholders
   - Easily create complex omikuji with over 1,000 variations
   - Easily input large amounts of data using "Text Mode" in placeholder settings
3. **Change speech bubble colors and styles**
   - Preview speech bubble color and animation changes directly in the editor
4. **Customize character display and text-to-speech**
   - Use character images, including your own custom images!
   - Customize text-to-speech voices per character
5. **Make it even easier with the plugin**
   - Use the plugin to manage multiple datasets

## Installation

- OmikujiBOT Editor is included with select OmikujiBOT packages.
  - It is paid, except for [StrawberryChocolate](https://pintocuru.booth.pm/items/7733810).

## Usage

![](../../images/ConfigEditor-1792763482877.webp)

Descriptions for each setting are provided inside the editor. Because of the wide range of features, this README does not cover every setting.

**Basic usage tips**:

- When you open the editor, tooltips and descriptions are displayed for each item
- Settings are designed to be operated intuitively

### [Important] How to save settings

- Installing the OmikujiBOT Plugin allows you to save your work in progress. It's free to install!
- See the [OmikujiBOT Plugin README](/core/EditorPlugin/README.md) for installation instructions.

Without the OmikujiBOT Plugin, you cannot save work in progress. Please note that closing the editor or reloading the page will discard your unsaved changes.

**How to apply settings**

1. Click the "Export Settings (js)" button to download a file named `omikujiData.js` from your browser.
2. Overwrite the existing `omikujiData.js` in the same folder as OmikujiBOT Editor with the downloaded file.

## Frequently Asked Questions (FAQ)

> For OneComme features, see the [FAQ](https://onecomme.com/docs/faq) or the [Setup Guide](https://onecomme.com/docs/guide).

### Trigger conditions and limit settings

- [Q. I want it to trigger only when I receive a gift or super chat](/template/en/faq/LimitEdit/faq_GiftPage.md)
- [Q. I want it to trigger for members only](/template/en/faq/LimitEdit/faq_MemberPage.md)
- [Q. I want to limit it to once per day per user](/template/en/faq/LimitEdit/faq_DailyLimitPage.md)
- [Q. How do I exclude the streamer from the omikuji?](/template/en/faq/LimitEdit/faq_OwnerPage.md)
- [Q. I want to temporarily turn off a specific omikuji](/template/en/faq/LimitEdit/faq_OffOmikujiPage.md)
- [Q. I want to restrict specific users](/template/en/faq/LimitEdit/faq_BlockUsersPage.md)

### Speech bubbles and character display

> Character handling differs for each package.

- [Q. I want to adjust the size of text and characters](/template/en/faq/Character/faq_FontSizePage.md)
- [Q. I want to add my own character images](/template/en/faq/Character/faq_MyCharacterPage.md)
- [Q. I want to change the characters/icons shown in the omikuji results](/template/en/faq/Character/faq_CharacterChangePage.md)
- [Q. Changing the character shown in the generator](/template/en/faq/Character/faq_AlwaysCharacterPage.md)

### Omikuji content and probability settings (content editing)

- [Q. I want to change the omikuji content](/template/en/faq/OmikujiEdit/faq_OmikujiValuePage.md)
- [Q. I want to change the probability of each omikuji](/template/en/faq/OmikujiEdit/faq_OmikujiLotteryPage.md)
- [Q. How do I check the omikuji behavior in the Editor?](/template/en/faq/OmikujiEdit/faq_OmikujiConfirmationPage.md)
- [Q. Increase omikuji variations with placeholders](/core/ConfigEditor/sub/ContentPlaceholder.md)
- [Q. Placeholder cheat sheet](/core/ConfigEditor/sub/ContentPlaceholderCheatSheet.md)
- [Q. What is an evaluation block?](/core/ConfigEditor/sub/VariablePlaceholder.md)
- [Q. Evaluation block cheat sheet](/core/ConfigEditor/sub/VariablePlaceholderCheatSheet.md)
- [Q. How do I play my own sound when an omikuji is displayed?](/template/en/faq/OmikujiEdit/faq_OmikujiSoundPage.md)
- [Q. Playing WordParty when an omikuji is displayed](/template/en/faq/OmikujiEdit/faq_OmikujiWordPartyPage.md)

### Editor-related

#### Q. Can I undo changes?

A. There is no Undo feature. We recommend saving frequently.

#### Q. Can I share the data I created with others?

A. Redistributing the distributed data as-is is prohibited. You may be able to distribute JSON data if you edit the contents and add elements not present in the distributed data. Please read the Readme for details.

#### Q. Can I load files created with older versions?

- The latest v2 files can be loaded, but some data has changed and will require adjustments.
- Older data is not compatible and cannot be loaded.

## Troubleshooting

### Q. I entered data, but it's not reflected in the generator

- OmikujiBOT Editor does not auto-save.
- You must click "Export Settings (js)" and overwrite the original file with the exported file.
  - For details, see "[Important] How to save settings" under "Usage".
- Using the dedicated "OmikujiBOT Plugin" greatly simplifies saving.
  - [OmikujiBOT ManagerPlugin README](../../core/ManagerPlugin/README.md)

## Credits / License

### Design & Coloring

- TailwindCSS <https://tailwindcss.com/> - MIT License
- DaisyUI <https://daisyui.com/> - MIT License

### UI Icons

- Lucide Icons <https://lucide.dev/> - MIT License

### Preview Icons

- DiceBear <https://www.dicebear.com/>
  - [Thumbs](https://www.dicebear.com/styles/thumbs/) - CC0 1.0
  - [Bottts](https://www.dicebear.com/styles/bottts/) - "Free for personal and commercial use"
  - [Lorelei](https://www.dicebear.com/styles/lorelei/) - CC0 1.0
  - [Notionists](https://www.dicebear.com/styles/notionists/) - CC0 1.0
  - [Open Peeps](https://www.dicebear.com/styles/open-peeps/) - CC0 1.0
  - [Pixel Art](https://www.dicebear.com/styles/pixel-art/) - CC0 1.0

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
