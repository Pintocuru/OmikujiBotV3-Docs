# LifeHourglass

Last Updated: <% tp.date.now('YYYY/MM/DD') %>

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

![installation_Package](../../template/en/installation/installation_Package.md)

## Customization

### Changing colors with "OmikujiBOT Editor"

![](../../images/LifeHourglass-1796019329378.webp)

- The paid version includes **OmikujiBOT Editor** (an app for editing omikuji data).
- You can launch it by opening **`editor.html`** in the same folder as the app.
- For details, see the [OmikujiBOT Editor README](/core/ConfigEditor/README.md).

![faq_OmikujiBotSection](../../template/en/faq/faq_OmikujiBotSection.md)

### Q. Is there a "version that leaks personal information"?

Of course not.

![troubleshooting_OmikujiBotSection](../../template/en/troubleshooting/troubleshooting_OmikujiBotSection.md)

## License

### JSON Data

![license_PackageJson](../../template/en/license/license_PackageJson.md)

### Images & Illustrations

![license_PackageImage](../../template/en/license/license_PackageImage.md)

![](../../images/LifeHourglass-1796019531059.webp)

It really has become a tough era for handling personal information, hasn't it...

### Application (Generator, Editor, Plugins)

![license_App](../../template/en/license/license_App.md)

### Sound Effects

![license_SoundEffect](../../template/en/license/license_SoundEffect.md)

## Version

### ver.261130

- **OmikujiBOT Version**: v3.0.0-beta5
- Initial release

![contact_Author](../../template/en/contact/contact_Author.md)

<%* await tp.user.expandEmbeds(tp) %>
