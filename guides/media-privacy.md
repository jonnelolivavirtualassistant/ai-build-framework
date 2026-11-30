# Media privacy pass

Client work is shown only after names and data are changed, blurred or removed.
These are the commands used for this framework's own portfolio. Tools: [FFmpeg](https://ffmpeg.org) and Python with Pillow.

## Videos (FFmpeg)

Strip the audio and make it start fast on the web:
```bash
ffmpeg -i input.mp4 -an -c:v libx264 -crf 23 -movflags +faststart output.mp4
```

Blur one rectangle (x, y, width, height in pixels). Set the blur radius explicitly so small areas work:
```bash
ffmpeg -i input.mp4 -an -filter_complex \
 "[0:v]crop=300:400:120:200,boxblur=luma_radius=12:chroma_radius=6[b];[0:v][b]overlay=120:200" \
 -movflags +faststart output.mp4
```

Crop off the bottom 80 px (for example a watermark or badge) and resize to 1600 px wide:
```bash
ffmpeg -i input.mp4 -an -vf "crop=iw:ih-80:0:0,scale=1600:-2" -movflags +faststart output.mp4
```

Grab a poster frame (PNG avoids color-range errors), then convert it to JPG if you need to:
```bash
ffmpeg -ss 1 -i output.mp4 -frames:v 1 poster.png
```

## Images (Python + Pillow)

```python
from PIL import Image, ImageFilter

img = Image.open("screenshot.png").convert("RGB")
for box in [(120, 200, 420, 600)]:          # (left, top, right, bottom) of each area to hide
    region = img.crop(box).filter(ImageFilter.GaussianBlur(14))
    img.paste(region, box)
img.save("screenshot-safe.jpg", quality=88)
```

## What to hide
- Client and vendor names, emails, phone numbers, addresses
- Account names and profile pictures (for example the signed-in Google account)
- Amounts that identify a real business
- Watermarks and "sample data" badges you don't want shown
