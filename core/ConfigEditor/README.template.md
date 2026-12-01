# OmikujiBOT Editor ConfigEditor

Last Updated: <% tp.date.now('YYYY/MM/DD') %>

An application for editing data for the generator bot "OmikujiBOT", used with the comment app for streamers "OneComme".

This README is the manual for "OmikujiBOT Editor" bundled with OmikujiBOT packages distributed on BOOTH or GitHub.

![common_StrawberryChocolateBooth](../../template/jp/_common/common_StrawberryChocolateBooth.md)

## Intro

![intro_Disclaimer](../../template/en/intro/intro_Disclaimer.md)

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

![faq_OmikujiBotSection](../../template/en/faq/faq_OmikujiBotSection.md)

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

![license_App](../../template/en/license/license_App.md)

### Sound Effects

![license_SoundEffect](../../template/en/license/license_SoundEffect.md)

### Package Data

![license_PackageGeneric](../../template/en/license/license_PackageGeneric.md)

## Version

![version_ReleasesLink](../../template/en/version/version_ReleasesLink.md)

![contact_Author](../../template/en/contact/contact_Author.md)

<%* await tp.user.expandEmbeds(tp) %>
