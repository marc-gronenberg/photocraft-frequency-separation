<div align="center">

# Frequency Separation for PhotoCraft

**A free one-click action for beauty retouching in [PhotoCraft](https://github.com/storytold/photocraft), the open-source Photoshop alternative.**

[![Download .atn](https://img.shields.io/badge/%E2%AC%87%20Download%20.atn-000000?style=for-the-badge)](https://github.com/marc-gronenberg/photocraft-frequency-separation/raw/main/Frequency%20Separation.atn) [![Watch tutorial](https://img.shields.io/badge/Watch%20tutorial-000000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=KZFIJ0Z72gk) [![License MIT](https://img.shields.io/badge/License-MIT-000000?style=for-the-badge&labelColor=000000)](LICENSE)

<img src="assets/example.jpg" alt="Example: the Low Frequency layer (colour and light) plus the High Frequency layer (texture) combine back into the original portrait" width="100%">

<sub>The action applied to a real portrait. Photo by <a href="https://unsplash.com/@meiiitip?utm_source=photocraft-frequency-separation&utm_medium=referral">Mahdi Pourarab</a> on <a href="https://unsplash.com/photos/woman-with-blue-eyes-and-freckles-q0Ed7HH0_Mw?utm_source=photocraft-frequency-separation&utm_medium=referral">Unsplash</a>.</sub>

[Video tutorial](#-video-tutorial) · [Install](#-install) · [Use](#-use) · [Retouching workflow](#-retouching-workflow) · [How it works](#how-it-works)

</div>

---

## ✨ What you get

Frequency separation splits your portrait into **two layers**, so you can fix skin tone and skin texture independently, without one ruining the other.

| Layer | Contains | What you fix here | Tool |
|---|---|---|---|
| 🎨 **Low Frequency** | Colour and light | Redness, blotchy skin, uneven tones | Lasso Tool with feather + Gaussian Blur |
| 🔍 **High Frequency** | Texture, pores, fine lines | Wrinkles, blemishes, stray hairs | Healing Brush (*Sample: Current Layer*) |

After you run the action, the Layers panel looks like this:

```text
📁 Frequency Separation
 ├─ 🔍 High Frequency    Linear Light   ← selected, ready to retouch
 └─ 🎨 Low Frequency     Normal
🖼  Your original layer (untouched)
```

---

## 🎬 Video tutorial

See the whole workflow step by step, from setting up the layers to the final before/after:

<div align="center">

[![High-End Beauty Retouching in PhotoCraft – Part 2: Frequency Separation](assets/video-thumbnail.jpg)](https://www.youtube.com/watch?v=KZFIJ0Z72gk)

**[High-End Beauty Retouching in PhotoCraft – [Part 2] Frequency Separation](https://www.youtube.com/watch?v=KZFIJ0Z72gk)**

</div>

| Time | Chapter |
|:-:|---|
| [0:00](https://www.youtube.com/watch?v=KZFIJ0Z72gk&t=0s) | Where we left off |
| [0:19](https://www.youtube.com/watch?v=KZFIJ0Z72gk&t=19s) | How frequency separation works |
| [0:33](https://www.youtube.com/watch?v=KZFIJ0Z72gk&t=33s) | The free one-click action |
| [0:57](https://www.youtube.com/watch?v=KZFIJ0Z72gk&t=57s) | Low frequency: even out the skin tone |
| [1:45](https://www.youtube.com/watch?v=KZFIJ0Z72gk&t=105s) | High frequency: remove wrinkles |
| [2:23](https://www.youtube.com/watch?v=KZFIJ0Z72gk&t=143s) | Soften the pores with Curves |
| [2:49](https://www.youtube.com/watch?v=KZFIJ0Z72gk&t=169s) | Before and after |

<details>
<summary><b>The complete High-End Beauty Retouching series</b></summary>

<br>

| Part | Video |
|:-:|---|
| 0 | [Overview](https://www.youtube.com/watch?v=TzvFGB8f9B0) |
| 1 | [Remove Blemishes](https://www.youtube.com/watch?v=3rN35utPpCo) |
| **2** | **[Frequency Separation](https://www.youtube.com/watch?v=KZFIJ0Z72gk)** ← this action |
| 3 | [Dodge and Burn](https://www.youtube.com/watch?v=1fnWuYUL0yc) |
| 4 | [Remove Redness & Even Skin Tones](https://www.youtube.com/watch?v=kXRH1CwsCcM) |
| 5 | [Brighter Eyes, Contrast & Color Look](https://www.youtube.com/watch?v=cIUzCqDypOM) |

</details>

---

## 📦 Install

1. [**Download** `Frequency Separation.atn`](https://github.com/marc-gronenberg/photocraft-frequency-separation/raw/main/Frequency%20Separation.atn)
2. In PhotoCraft, open **Window › Actions**
3. In the panel menu, choose **Load Actions…** and select `Frequency Separation.atn`

## ▶️ Use

1. Open your portrait and select the image layer
2. Select the action **Frequency Separation** and press **Play**
3. The **Gaussian Blur** dialog opens. Raise the radius until the pores **just** disappear, then click OK

> [!TIP]
> **Choosing the blur radius:** usually **4–10 px**, depending on resolution.
> Use the lower end for small faces or low-resolution images and the higher end for close-up, high-resolution headshots.
> If you still see pores, raise the radius. If larger shapes like the nose or eyes start to blur into the skin, lower it.

---

## 🖌 Retouching workflow

```mermaid
flowchart LR
    A[🖼 Portrait] -->|Play action| B{Frequency<br/>Separation}
    B --> L[🎨 Low Frequency<br/>colour & light]
    B --> H[🔍 High Frequency<br/>texture]
    L -->|Lasso + feather<br/>→ Gaussian Blur| L2[Even skin tone]
    H -->|Healing Brush<br/>Sample: Current Layer| H2[Clean texture]
    L2 --> R[✨ Natural retouch<br/>with real skin texture]
    H2 --> R
```

**Fixing colour (Low Frequency)**
1. Select the *Low Frequency* layer
2. Use the Lasso Tool with a soft feather to select a blotchy area
3. Apply a **Gaussian Blur** to the selection so the tones blend into each other

**Fixing texture (High Frequency)**
1. Select the *High Frequency* layer
2. Use the **Healing Brush** and set *Sample* to **Current Layer**
3. Paint over wrinkles and blemishes. Since this layer has no colour, you won't get colour smudges

> [!NOTE]
> To compare against the original, toggle the visibility of the **Frequency Separation** group.

---

## How it works

<details>
<summary><b>Step by step: what the action does</b></summary>

<br>

| # | Step | Details |
|:-:|---|---|
| 1 | Duplicate the layer twice | Names the copies *Low Frequency* and *High Frequency* |
| 2 | Blur the Low Frequency layer | Gaussian Blur, with the dialog left open so you choose the radius |
| 3 | Extract the High Frequency detail | **Apply Image** from *Low Frequency*: Blending *Add*, *Invert*, Scale **2**, Offset **0** |
| 4 | Set the blend mode | High Frequency → **Linear Light** |
| 5 | Tidy up | Groups both layers as *Frequency Separation* and selects *High Frequency* |

</details>

**Accuracy:** combined, the two layers reproduce the original:

| Bit depth | Difference from original |
|---|---|
| 16-bit | ✅ Identical |
| 8-bit | ✅ At most 1 tonal value |

---

## 🧩 Compatibility

| App | Status |
|---|---|
| PhotoCraft (desktop) | ✅ Tested |
| Adobe Photoshop | ⚠️ Uses the Photoshop action format, but not tested |

## 📄 License

[MIT](LICENSE) © 2026 Marc Gronenberg. Free to use, share and modify.

The example photo is by [Mahdi Pourarab](https://unsplash.com/@meiiitip?utm_source=photocraft-frequency-separation&utm_medium=referral) and is used under the [Unsplash License](https://unsplash.com/license). It is not covered by the MIT license.
