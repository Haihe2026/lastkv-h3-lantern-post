# Lantern Post
**Will the same little star reach the far bank?**

![A folded red boat passes behind two bridge piers. A rabbit waits under an unlit lantern.](preview.gif)

[Watch the 20-second film](demo.mp4) · [中文](README.zh-CN.md) · [Shot prompts](prompts.md)

## A continuity exercise for LastKV-H3

Download the [source ZIP](https://github.com/Haihe2026/lastkv-h3-lantern-post/archive/refs/heads/main.zip), unzip it and open **index.html** in a browser. Everything in the film is drawn locally. There is no build step. Press **Play** if your browser prefers reduced motion.

1. Stop at **First arch**. Hide the arches. Look for the star, the fork in the teal pennant and the crease in the bow.
2. Change **Star** to **Heart**. Turn the arches back on, then play past the second crossing. Look for the heart on both the sail and the lantern at the end.
3. Compare the river before and after docking. The wake fades as the boat slows. The light that leaves the seal reaches the pier before the row of lanterns switches on.

The two occlusions are a blind test. A single time value controls the position of the city, the bridge piers, the boat and the changing light. Turning off the foreground reveals the exact same instant. The HTML redraws the whole scene after a seek. It does not rely on a stored video or a generative model.

## Make a pair

Download [Arrival](before.png) and [Lights on](after.png), or save your own pair with **Save frame**. Choose both pictures in [Teruns Before & After](https://teruns.com/before-after-studio?utm_source=github&utm_medium=lantern_post&utm_campaign=before-after-studio). Pick **Side by side**, open **Adjust individual images**, fit both images and export a PNG. The online tool compares two stills. For the moving boat and the hidden layer, use the local scene.

## Why this shot?

The [LastKV-H3 model card](https://huggingface.co/ZefanCai/LastKV-H3) describes an autoregressive video transformer whose attention layers share one layer’s historical keys and values. The [authors’ article](https://zefancai.com/en/blog/lastkv/) and [implementation](https://github.com/Zefan-Cai/LastKV) explain the memory trade-off. A subject exiting and reappearing twice is a useful visual question for a long take. This handmade reference does **not** test model quality, speed or memory use. No model was run. The upstream research code needs its own inference environment.

[More motion exercises](https://github.com/Haihe2026/awesome-ai-motion-examples) · [MIT](LICENSE) covers this original artwork, code and film. No model weights, external footage or music are included.
