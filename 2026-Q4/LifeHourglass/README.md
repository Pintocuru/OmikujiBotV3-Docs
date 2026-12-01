# LifeHourglass

Last Updated: 2026/12/01

![](../../images/LifeHourglass-1796020325734.webp)

## What is this template? (Features)

### Crystallizing your viewers' watch time

- An hourglass generator that quantifies the watch time (in seconds) of active viewers as "sand grains".
- Calculates seconds from the concurrent viewer count, stacking sand grains together with your viewers.
- When you receive a gift, sand grains corresponding to the gift amount are also added.
- This is the version that does not leak personal information.

### How sand grains are added

- Watch time: Adds 1 sand grain per second per viewer.
- Gifts: Adds sand grains based on the amount (equivalent to 10 JPY = 60 grains, 100 JPY = 600 grains).

Sand grains from watch time and gifts are added to the same counter.

### Display details

- Main display: Number of accumulated sand grains
- Sub display: Number of hourglass vessel icons

## Usage

When you start streaming, the count begins at 0, and sand grains increase according to the concurrent viewer count and elapsed time. If you receive a gift, sand grains corresponding to the amount are also added.

## Installation

> **[Important] If you are using OBS 33 or later**
>
> In OBS 33 and later, due to security specification changes, OneComme communication may not work with the previous installation method.
> Be sure to check the installation instructions below (especially step 2).

1. [Installing a OneComme custom template](/template/en/installation/installation_TemplateInstall.md)
2. [Adding the template to OBS](/core/OmikujiBot/sub/obs33_Installation.md)

## Customization

### Changing colors with "OmikujiBOT Editor"

![](../../images/LifeHourglass-1796019329378.webp)

- The paid version includes **OmikujiBOT Editor** (an app for editing omikuji data).
- You can launch it by opening **`editor.html`** in the same folder as the app.
- For details, see the [OmikujiBOT Editor README](/core/ConfigEditor/README.md).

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

### Q. Is there a "version that leaks personal information"?

Of course not.

## Troubleshooting

For OneComme features, see the official [Troubleshooting](https://onecomme.com/docs/trouble-shooting) page or the [Setup Guide](https://onecomme.com/docs/guide).

### Settings, display, and audio

- [Q. The BOT comments move on their own even when hidden on the OBS side](/template/en/troubleshooting/OmikujiBot/troubleshooting_ObsSoundPage.md)
- [Q. I want to add character images](/template/en/troubleshooting/OmikujiBot/troubleshooting_CharacterImagePage.md)
- [Q. WordParty audio does not come through the stream](/template/en/troubleshooting/OmikujiBot/troubleshooting_WordPartyPage.md)

### Omikuji

- [Q. The omikuji does not react to comments](/template/en/troubleshooting/OmikujiBot/troubleshooting_CommentOmikujiPage.md)
- [Q. The omikuji is not reflected in the YouTube comments](/template/en/troubleshooting/OmikujiBot/troubleshooting_OmikujiPlatformPage.md)

## License

### JSON Data

- The JSON data included in this package is provided for use within the app.
- Some of the content was created or refined using generative AI.
- Use of the data is at your own responsibility.

### Images & Illustrations

- Images, illustrations, etc. included in packages are bundled with the permission of each rights holder, and are limited to use within the app.
- Extraction, redistribution, and standalone use are prohibited.

![](../../images/LifeHourglass-1796019531059.webp)

It really has become a tough era for handling personal information, hasn't it...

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

## Version

### ver.261130

- **OmikujiBOT Version**: v3.0.0-beta5
- Initial release

***

Author: Pintocuru @pintocuru

[Twitter](https://twitter.com/pintocuru) | [YouTube](https://www.youtube.com/@pintocuru) | [GitHub](https://github.com/pintocuru)
