# Luma Glow Studio for Photoshop

[繁體中文](./README.md) · **English** · [日本語](./README.ja.md)

Soften the light along a portrait’s hairline or turn distant streetlights into starbursts. Luma uses the visible composite of your Photoshop document as the light source, processes it locally and writes the effect to a separate layer. Toggle the layer’s visibility to compare the result with the original.

**[Download installer · v1.8.9 (.ccx)](https://github.com/amobaozi/luma-glow-studio-photoshop/releases/download/v1.8.9/Luma-Glow-Studio-Photoshop-2025-1.8.9.ccx)** · [Release notes](https://github.com/amobaozi/luma-glow-studio-photoshop/releases/tag/v1.8.9)

[Install](#install) · [Your first glow](#first-glow) · [Limit the light source](#mask) · [Troubleshooting](#faq)

| Original | Soft Glow | Cross Star |
| :---: | :---: | :---: |
| ![Backlit hair and sleeve in the original portrait](./images/original.png) | ![Soft halos around the hair and sleeve](./images/soft-glow.png) | ![Four rays extending from bright points](./images/cross-star.png) |

One photo, two built-in presets. Open any image to compare the highlights along the hair and sleeve.

<a name="install"></a>

## Download and install

You’ll need **Photoshop 2025 (26.0) or later for desktop** and the **Adobe Creative Cloud desktop app**. Windows and macOS share one UXP installer. This release has not been tested on Mac hardware.

1. Open [**Releases → v1.8.9 → Assets**](https://github.com/amobaozi/luma-glow-studio-photoshop/releases/tag/v1.8.9) in this repository. Download **`Luma-Glow-Studio-Photoshop-2025-1.8.9.ccx`**. You can skip both `Source code` archives.
2. Double-click the `.ccx` file to open Creative Cloud. If you see a warning about a plugin from outside Marketplace, review the source and permissions. Choose **Install** if you trust the package. No extraction, manual folder selection or separate Luma desktop app is required.
3. In Photoshop, open **Plugins → Luma Glow Studio**. If Photoshop was running during installation and the menu hasn’t updated, restart Photoshop.
4. Choose **English, 繁體中文 or 日本語** at the bottom of the panel. Open an **RGB document with 8 or 16 bits per channel** and at least one visible image layer.

[Adobe’s .ccx installation guide](https://developer.adobe.com/uxp/guides/how-to/distribution/install/) · [Find plugins in Photoshop](https://helpx.adobe.com/photoshop/desktop/app-integrations/install-and-manage-marketplace-plugins.html)

<a name="first-glow"></a>

## Your first glow on a backlit portrait

1. Open a backlit portrait, click **Generate** and choose **Soft Glow** from the preset menu.
2. Turn on **Affected Area**. Brighter greens show which parts of the image contribute more light. If the cheeks turn green too, raise **Threshold** until the green mostly follows the rim of the hair.
3. Switch to **Preview**. Set the spread with **Radius** and the brightness with **Intensity**. Click **Original** to check that the glow still leaves detail in the face.
4. Click **Save**, enter a layer name such as “Hair light” and choose **Create Layer**. Back in Photoshop, save a layered PSD to keep the effect on its own layer when you reopen the file.

![English editor with Soft Glow selected and the intensity, radius and threshold controls visible](./images/en-editor.png)

### Choose the look

| Goal | Controls to try |
| --- | --- |
| Keep the glow on the brightest highlights | Raise **Threshold**. If the glow disappears, lower it again, then increase **Intensity** or **Exposure**. |
| Soften a backlit edge | Choose **Glow** and increase **Radius** and **Diffusion**. Reduce diffusion first if the image looks washed out. |
| Add a starburst to a streetlight | Choose **Cross Star**, or switch to **Streaks** and select 2, 4 or 6 rays. Use **Rotation** to aim them and **Detail** to add finer streaks. |
| Match the scene’s color | Turn on **Colorize** and use the eyedropper to sample the photo. Fine-tune **Hue**, **Saturation** and **Brightness**. Increase **Dispersion** for a subtle separation of colors along bright edges. |

Double-click a slider to reset just that control. **Save Preset** stores up to 100 custom sets of glow settings locally. Presets exclude selections and painted masks.

<a name="mask"></a>

## Light the hair and keep detail in the sleeve

If Soft Glow makes the white sleeve too bright, narrow the light source. The left image shows the highlights before masking. The right shows the result after painting along the hair.

| Affected Area · Green marks light sources | Masked glow · The sleeve retains its detail |
| :---: | :---: |
| ![Green highlights on the hair, sleeve and background](./images/affected-area.png) | ![Glow from the hair with the sleeve left alone](./images/masked-glow.png) |

1. Click **Edit** next to **Mask**. Use the **Brush** to trace the bright rim of the hair. Purple shows where highlights can emit light. Painting over dark pixels alone won’t make them glow.
2. Use the **Eraser** to refine the edges. Click **Apply** to preview your mask, then **Save** to finish creating or updating the layer.

![Purple mask along the hair with brush size, feather and opacity controls](./images/en-mask.png)

You can also make a selection in Photoshop **before** clicking **Generate**, then enable **Use Photoshop selection as light source**. When you combine a selection and a painted mask, only their overlap emits light. The glow can still spread beyond that boundary.

To import a mask, click **Load** and choose a JPG or PNG up to 50 MB. White lets highlights emit light, black excludes them, and gray or partial transparency reduces their contribution. **Invert** swaps light and dark. **Clear** removes the painted or imported mask.

| Editor shortcut | Action |
| --- | --- |
| `B` / `E` | Brush / Eraser |
| `[` / `]` or the mouse wheel over the image | Decrease / increase brush size |
| `Ctrl + I` / `⌘ + I` | Invert the mask |
| Hold Space and drag | Pan the zoomed preview |

## Adjust an existing glow

While the same document is open and the plugin is still loaded, choose **Edit Elements**. A single element opens directly. If there are several, choose the layer to adjust. Click **Save → Update Layer** to replace the effect on that layer.

> **Before you close the document**　A layered PSD keeps the rendered pixel layer. In v1.8.9 the plugin remembers each layer’s settings and mask only for the current session. **Edit Elements** can’t restore them after you reopen the file. Save a preset first if you want to reuse the settings.

<a name="faq"></a>

## Troubleshooting

- **The installer doesn’t open or the plugin is missing.** Launch Photoshop at least once and make sure Creative Cloud desktop is running. In **Manage Plugins**, check that Luma is installed and enabled. Restart Photoshop. If installation failed, open **Details** in the error message.
- **Generate is disabled.** Open a document and check **Image → Mode** for RGB and 8 or 16 bits per channel. Save a copy first if you need to convert the image.
- **Little or no glow appears.** Check layer visibility, the selection and the mask. If **Affected Area** is nearly black, lower the threshold. Finish mask editing with **Apply** before saving.

The plugin code is available under the [MIT License](./LICENSE). The sample portrait and the effect previews based on it have separate usage permissions.
