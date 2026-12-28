# Deep Signal

![A brass diving robot follows a pink jellyfish with a searchlight. Two tiny jellyfish rise from the reef.](preview.gif)

[Watch the silent short](demo.mp4) · [中文说明](README.zh-CN.md) · [Shot prompts](prompts.md)

The jellyfish rises just as the diver loses its tracking signal. Can the lamp keep up without a new pose for 23 frames?

### Try both endings to the gap

1. Download the raw [index.html](index.html) file. Open it in a modern browser. Press **Play**. The six-second animation runs offline without a camera.
2. Freeze at **Lost track**. Switch from **Bridge gap** to **Hold pose**. At 2.80 s the light moves from the bell down toward the tentacles. The jellyfish stays in place.
3. Replay each mode from **Opening**. Both tracks have frames 53 and 77, and neither has frames 54 through 76. Hold repeats the last known angle until frame 77. Bridge draws a straight path between the two known angles. This requires the later sample, so it works for recorded motion.
4. Use **Sample JSON** to inspect the track, **Load JSON** to try your own, and **Reset** to return to the original. Rows are strictly increasing [zero-based frame, degrees clockwise] pairs at 25 fps. Use 2–150 rows, frames 0–149, angles from −30 to 30, and at most 64 KiB. Outside the supplied interval the nearest endpoint holds.

### Make the comparison

Choose **Save PNG** in each mode or download [held](before.png) and [bridged](after.png). Both show frame 70. In [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=deep_signal&utm_campaign=before-after-studio&utm_content=before-after-studio), load the two stills and choose **Side by side** with each whole image visible. Try the same idea with two photos of a desk lamp pointing at different parts of a fixed object. The online tool compares stills. Tracking playback and the animated reef are local to this file.

[Explore more motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples)

### Optional local input from GNM v4 Lite

The [independent Lite estimator](https://huggingface.co/sayakaaiart/gnm-v4-lite) reports joint rotations. Its [video writer](https://huggingface.co/sayakaaiart/gnm-v4-lite/blob/main/predict.py) skips undetected frames and preserves original indices. Keeping those indices lets this scene distinguish an absent sample from a stationary head.

If you already have a trusted local clip.npz from a 25 fps clip, this optional NumPy example uses the first six seconds. It composes neck and head rotations, projects the local horizontal axis and measures tilt relative to the first sample. This is a 2D puppet control. Start facing forward, avoid extreme turns, and invert the angle if your source is mirrored. Keep your footage and tracks private.

```python
import json
import numpy as np
from pathlib import Path

with np.load("clip.npz", allow_pickle=False) as z:
    frames = z["frame"]
    rot = z["rotations.rotmats"]
assert frames.ndim == 1 and rot.shape == (len(frames), 4, 3, 3)
keep = (frames >= 0) & (frames < 150)
f = frames[keep]
assert len(f) >= 2 and np.all(f[1:] > f[:-1])
head = rot[keep, 0] @ rot[keep, 1]
axis = head[:, :, 0]
assert np.all(np.hypot(axis[:, 0], axis[:, 1]) > 0.15)
roll = np.unwrap(np.arctan2(axis[:, 1], axis[:, 0]))
degrees = np.clip(np.rad2deg(roll - roll[0]), -30, 30)
rows = [[int(i), round(float(a), 3)] for i, a in zip(f, degrees)]
Path("lamp.json").write_text(json.dumps(rows, allow_nan=False), encoding="utf8")
```

Load lamp.json in the browser. Only frame numbers and angles are needed. The conversion was checked with synthetic rotations. No model inference or human footage was used. The shipped scene is drawn and animated in code with an invented motion track. Linear interpolation cannot recover unobserved turns. [MIT](LICENSE) applies to the original files here. The external estimator and its dependencies have their own terms.
