# Warp Field for Hórus Design

Formerly **Dobra**. Install version 1.0.1 over the previous package to update it.

Bend an image with a texture, a photo or another layer. Turn a map into its own layer, or push the result into high-contrast ink with Melt.

<p align="center">
  <a href="https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.1/Warp-Field.horusaddon"><img src="images/download.svg" width="328" alt="Download Warp-Field.horusaddon"></a>
</p>

<p align="center"><strong>Android · Requires Hórus Design build 201 or later</strong><br>
<a href="https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.209">Get Hórus Design</a> · <a href="https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.1/Warp-Field-Preview.html">Compare all 12 presets</a> · <a href="LEIA-ME.md">Português</a></p>

| [![Original · Warp Field](images/original.png)](images/original.png) | [![Satin · Warp Field](images/satin.png)](images/satin.png) | [![Lava · Warp Field](images/lava.png)](images/lava.png) | [![Melted · Warp Field](images/melted.png)](images/melted.png) |
| :---: | :---: | :---: | :---: |
| **Original** | **Satin** | **Lava** | **Melted** |

Select any image to see the full render. For a before-and-after slider, download the [offline preview](https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.1/Warp-Field-Preview.html) and open it in a browser. These samples were rendered by Hórus using the same practice photo.

## The same presets on a poster

| [![Warp Field · Original · poster](images/examples/poster-00.png)](images/examples/poster-00.png) | [![Warp Field · Crystal · poster](images/examples/poster-04.png)](images/examples/poster-04.png) | [![Warp Field · Fabric · poster](images/examples/poster-07.png)](images/examples/poster-07.png) | [![Warp Field · Charcoal · poster](images/examples/poster-12.png)](images/examples/poster-12.png) |
| :---: | :---: | :---: | :---: |
| **Original** | **Crystal** | **Fabric** | **Charcoal** |

Compare the edge of the sun with the letters. Crystal breaks both into ripples, while Fabric bends the lettering along folds. Use a smaller displacement when type needs to stay legible.

**[Browse all 24 results side by side](GALLERY.md)** · [Download the interactive preview](https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.1/Warp-Field-Preview.html)

## Install

1. [Install or update Hórus Design](https://github.com/LuanCF4/Horus-Design-Android/releases/tag/v1.0.7-beta.209) on Android 10 or later.
2. Download [Warp-Field.horusaddon](https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.1/Warp-Field.horusaddon) to your device.
3. Open **Settings → Addons → Install addon**, select the file and review the requested access.
4. Open an image and choose **Filters → Distort → Warp Field**.

### Start with a texture

Choose **Satin** for broad folds or **Lava** for fluid curves. Under **Map**, scroll through eight textures. Press and hold a thumbnail to pin it to the front. **Tiling** repeats the map. Contrast and softening control how strongly small details pull the image.

### Make your own displacement map

Choose **Layer** to use pixels from the project or **From image…** to select a reference in the file browser. Mid-gray is neutral. Light and dark areas push in opposite directions. Turn on **Map output** and apply to put the grayscale map on a new layer above the original. A selection becomes the new layer’s mask.

### Tune the distortion

Open **Warp** for horizontal and vertical displacement up to 256 px in either direction. Choose how to fill the edges. Try **Melted** or **Ink** to combine noise, blur and threshold. To use Melt alone, set both displacement axes to zero.

The output keeps the document dimensions. Image and layer references are sampled at up to 1,536 px on the longest side. The texture library works offline.

To save your settings, open **Options → Save preset**. Press and hold a saved preset to remove it.

## Access and verification

Warp Field asks for **Edit project**. It uses the editor’s built-in displacement operation. When you save a preset that references an imported image or another layer, Hórus keeps a local grayscale copy on the device.

[Release notes](https://github.com/LuanCF4/Horus-Dobra/releases/tag/v1.0.1) · [SHA-256 checksum](https://github.com/LuanCF4/Horus-Dobra/releases/download/v1.0.1/Warp-Field.horusaddon.sha256) · [Report an issue](https://github.com/LuanCF4/Horus-Dobra/issues) · [Try Dot Crush](https://github.com/LuanCF4/Horus-Reticula)
