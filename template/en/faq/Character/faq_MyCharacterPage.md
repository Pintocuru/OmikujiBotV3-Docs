## Q. I want to add my own character images

![](../../../../images/22_Character-1792766239245.webp)

Customization with your own original character images is welcome. By following the steps below, you can easily add your own characters.

### 1. Create new character data

1. Open **"Characters"** in the **OmikujiBOT Editor**
2. Press **"+ Add"** to create a new character data set
3. In the tabs at the top, enter the following basic information:
   - **key**: Alphanumeric characters. The name set here becomes the **basis of the image file name**
   - **Setting name**: A name for management (something easy to identify)
   - **Description**: A note for management
   - **Display name in the generator**: The name shown on screen (may be left blank)
4. Adjust **Speech Bubble Color Settings** and **BOT Comment Style Settings** as needed
5. Open **"Generator Image Settings"** and assign images

### 2. Place the image files

1. Place the image files in advance in the `Characters/[character ID]` folder
   - Example: `Characters/reimu/default.webp`
   - Because local image references are used, **drag and drop is not supported**
2. The usable file names are fixed, such as `default.png`, `happy.png`, and `laughing.png`, for a total of **12 kinds**
   - Supported formats: png / jpg / jpeg / gif / webp
3. Clicking each item's **image toggle button** cycles the extension in order, like `[character ID]/[emotion].png -> .gif -> .webp ...`
   - Keep clicking until you reach the extension you want

### About the layer feature

- Each emotion can have **multiple images stacked**
- Array index **0 is the frontmost**; larger numbers appear further back

### About image sizes (recommended)

- Character images should ideally be **1:1 (square)**
  - Rectangular images can also be used, but **the center part is cropped automatically**
- Character images are supported up to about **320 px**
- The recommended size is **320 x 320 px**
  - Larger images will load, but **an unnecessarily large size may increase memory usage or slow down loading**
- Since images can be scaled in OBS, keeping them at a **moderate size on the app side** makes them easier to handle
