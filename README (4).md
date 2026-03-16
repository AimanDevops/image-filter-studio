https://colab.research.google.com/drive/1-HTICM6C3kJKDXi-JfXIP_mg6aRsbkEB?usp=sharing
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]
(https://colab.research.google.com/drive/1-HTICM6C3kJKDXi-JfXIP_mg6aRsbkEB)
# 👑 Image Filter Studio

> *Computer Vision — Complete Image Processing Pipeline*
>
> 💗 *Life in plastic, it's fantastic!* 💗

---

| | |
|---|---|
| **Platform** | Google Colab (Python 3.12) |
| **Language** | Python |
| **Libraries** | OpenCV, NumPy, Matplotlib, Gradio, Pillow |
| **Image** | bux bunny.webp (static) + Webcam (live) |
| **Theme** | Barbie Pink Edition 💗 |

---
![alt text](image.png)
## 📋 Overview

Image Filter Studio is a complete image processing pipeline built with OpenCV and Python. It is divided into two parts. Part 1 applies 9 core OpenCV operations on a static Bugs Bunny image to demonstrate fundamental computer vision concepts. Part 2 captures a live webcam photo and automatically runs 14 image processing operations plus a custom Barbie filter — all displayed through a Matplotlib poster and an interactive Gradio web app styled with a Barbie pink theme.

---

## 📦 Requirements

### Libraries

- `opencv-python` — core image processing
- `numpy` — array operations and noise generation
- `matplotlib` — image display and poster generation
- `gradio` — interactive web application
- `Pillow (PIL)` — image format conversion for Gradio
- `IPython` — JavaScript webcam injection in Colab

### Installation

```bash
# Run in Google Colab:
!pip install opencv-python numpy matplotlib gradio Pillow
```

---

## 🐰 Part 1 — Basic Image Processing

Part 1 applies 9 fundamental OpenCV operations on a static image (`bux bunny.webp`).

### Step 1 — Read & Display Image

Image loaded with `cv2.imread()`. Shape `(H × W × C)` and resolution `(W × H)` printed to console. Displayed using Matplotlib after BGR → RGB conversion.

```python
img = cv2.imread('/content/bux bunny.webp')
print('Shape:', img.shape)
```

### Step 2 — Pixel Access & Edit

BGR value at pixel `(50, 50)` is read then changed to red `[0, 0, 255]`. A 10×10 red square is painted at that position to make the change visible.

```python
img2[y, x] = [0, 0, 255]
img2[50:60, 50:60] = [0, 0, 255]
```

### Step 3 — Split RGB Channels

Image split into Blue, Green, and Red channels using `cv2.split()`. Each displayed individually in grayscale.

```python
b, g, r = cv2.split(img)
```

### Step 4 — Resize

Resized to 400×300 pixels using `cv2.resize()`. Original and new dimensions printed.

```python
resized = cv2.resize(img, (400, 300))
```

### Step 5 — Crop

Region extracted via NumPy array slicing — rows `10:350`, columns `50:450`.

```python
crop = img[10:350, 50:450]
```

### Step 6 — Rotate

Rotated at 45°, 90°, 180° using `getRotationMatrix2D()` and `warpAffine()`. All three shown side by side.

```python
M = cv2.getRotationMatrix2D(center, 45, 1.0)
rotated = cv2.warpAffine(img, M, (w, h))
```

### Step 7 — Flip

Three flip types applied: horizontal `(flip=1)`, vertical `(flip=0)`, both axes `(flip=-1)`.

```python
flip_h = cv2.flip(img,  1)
flip_v = cv2.flip(img,  0)
flip_b = cv2.flip(img, -1)
```

### Step 8 — Add Gaussian Noise

Gaussian noise (mean=0, σ=25) generated with `np.random.normal()` and added to the image. Result clipped to 0–255.

```python
noise = np.random.normal(0, 25, img.shape).astype(np.int16)
noisy = np.clip(img.astype(np.int16) + noise, 0, 255).astype(np.uint8)
```

### Step 9 — Blur / Smoothing Filters

Three blur types applied with 7×7 kernel: Average, Gaussian, and Median. All displayed together.

```python
avg_blur      = cv2.blur(img, (7, 7))
gaussian_blur = cv2.GaussianBlur(img, (7, 7), 0)
median_blur   = cv2.medianBlur(img, 7)
```

---

## 📷 Part 2 — Webcam Capture + 14 Operations

Part 2 captures a live photo from the webcam and automatically applies 14 image processing operations plus a Barbie filter, saving every result and generating a pipeline poster.

### Webcam UI

A custom Barbie-themed webcam interface is injected via `IPython.display.Javascript`. Pink gradient background, glowing video border, three styled buttons. A JavaScript Promise on `window._barbieCapture` resolves on Snap and returns the photo as base64 JPEG.

- **Start Camera** — activates the webcam stream
- **Snap** — captures the frame and auto-stops the stream
- **Stop Camera** — manually stops the stream before capture

### 14 Operations Applied

| # | Operation | Function | Technique |
|---|-----------|----------|-----------|
| 1 | Read + Resolution | `op_read_show()` | `img.shape` annotation overlay |
| 2 | Pixel Access & Edit | `op_pixel_edit()` | Direct array indexing `img[y,x]` |
| 3 | Split RGB Channels | `op_split_channels()` | `cv2.split()` — 3-panel display |
| 4 | Resize | `op_resize()` | `cv2.resize()` — thumbnail overlay |
| 5 | Crop | `op_crop()` | NumPy slicing `img[y1:y2, x1:x2]` |
| 6 | Rotate | `op_rotate()` | `getRotationMatrix2D` + `warpAffine` |
| 7 | Flip | `op_flip()` | `cv2.flip()` modes 1, 0, -1 |
| 8 | Add Noise | `op_noise()` | `np.random.normal()` sigma=25 |
| 9 | Blur Filters | `op_blur()` | Average, Gaussian, Median 7×7 |
| 10 | Edge Detection | `op_edges()` | `cv2.adaptiveThreshold` + `medianBlur` |
| 11 | Brightness/Contrast | `op_brightness()` | `cv2.convertScaleAbs(alpha, beta)` |
| 12 | Invert Colors | `op_invert()` | `cv2.bitwise_not()` |
| 13 | Saturation | `op_saturation()` | HSV space — S channel × factor |
| 14 | Draw Text & Shapes | `op_draw()` | `rectangle`, `circle`, `polylines`, `putText` |

---

## 💗 Barbie Filter

The Barbie filter processes the face through a multi-step pipeline to produce a glamorous, soft, pink-toned output with crown and sparkles.

| Step | Name | Description |
|------|------|-------------|
| 1 | Skin Smoothing | 4 passes of bilateral filtering — porcelain doll effect |
| 2 | Pink Colour Grade | R channel ×1.15+12, G reduced ×0.92, B lifted ×1.05+8 |
| 3 | Soft Glow | Gaussian blur blended at 18% for a glossy magazine look |
| 4 | Vignette | Gaussian kernel darkens edges while keeping centre bright |
| 5 | Face Detection | OpenCV Haar cascade with 6 sensitivity levels + centre fallback |
| 6 | Blush Cheeks | Semi-transparent pink ellipses with shimmer dots on cheekbones |
| 7 | Crown / Tiara | Gold polygon crown with coloured gem stones above forehead |
| 8 | Sparkle Stars | 4-pointed stars at 9 frame border positions |
| 9 | Final Pink Tint | Full-image overlay (200, 128, 255) at 8% opacity |

---

## 🎨 Gradio Web Application

A fully interactive Gradio web app lets users upload or capture images and apply any of the 16 operations in real time with live parameter controls.

### Features

- 📷 Image input via **file upload** or **live webcam capture**
- 📊 Auto-displays shape, resolution, channels, mean pixel, min/max on image load
- 🔘 **16 operations** selectable via radio buttons
- 🎚️ Parameter sliders: rotate angle (0–360°), blur kernel (3–21), brightness alpha/beta, noise sigma, saturation factor
- ↔️ Flip mode selector: horizontal, vertical, or both axes
- ✨ **Apply Operation** — runs the selected operation instantly
- 💗 **Apply ALL + Poster** — runs all 14 operations and generates the full pink poster
- 🌐 Public shareable URL via `share=True`

### How to Run

```python
# Step 1: Install Gradio
import subprocess
subprocess.run(['pip', 'install', 'gradio', '-q'], check=True)

# Step 2: Launch the app
demo.launch(share=True)

# Step 3: Open the printed public URL in any browser
```

---

## 💾 Output Files

| File | Description |
|------|-------------|
| `webcam_snapshot.jpg` | Original webcam capture |
| `webcam_01_original.jpg` … `webcam_14_draw.jpg` | Each of the 14 operation results |
| `webcam_15_barbie.jpg` | Barbie filter output |
| `webcam_channels.jpg` | RGB channel split figure |
| `webcam_rotate.jpg` | Rotation comparison figure |
| `webcam_flip.jpg` | Flip comparison figure |
| `webcam_noise.jpg` | Noise comparison figure |
| `webcam_blur.jpg` | Blur filters comparison figure |
| `webcam_barbie_final.jpg` | Final Barbie filter result |
| `barbie_complete_pipeline.jpg` | Master 5×3 grid poster of all 15 panels |

---

## 🚀 How to Run

### Part 1 — Static Image

1. Upload `bux bunny.webp` to your Colab `/content/` folder
2. Run the `show_img` definition cell first (Cell 0)
3. Run Part 1 cells in order — Steps 1 through 9 execute automatically
4. Each step prints output and displays the result

### Part 2 — Webcam

1. Run the webcam cell — the pink Barbie Cam UI appears
2. Click **Start Camera** to activate your webcam
3. Click **Snap** to capture your photo
4. All 14 operations + Barbie filter run automatically
5. Step-by-step displays and the master poster are generated

### Gradio App

1. Run the pip install cell first
2. Run the Gradio app cell — a public URL is printed
3. Open the URL in any browser
4. Upload a photo or use webcam, select an operation, click **Apply**

---

## 📚 Concepts Covered

| Concept | Description |
|---------|-------------|
| **Pixel** | Smallest unit of an image, stores 3 BGR channel values |
| **Resolution** | Image size expressed as width × height in pixels |
| **Colour Channels** | Blue, Green, Red — OpenCV stores images in BGR order |
| **Bilateral Filter** | Edge-preserving smoothing used for skin softening |
| **Gaussian Noise** | Random pixel perturbation from a normal distribution |
| **Adaptive Thresholding** | Local neighbourhood-based edge detection |
| **HSV Colour Space** | Hue, Saturation, Value model for colour manipulation |
| **Vignette Effect** | Gaussian kernel used as a per-pixel brightness multiplier |
| **Haar Cascade** | Pretrained XML classifier for frontal face detection |
| **cv2.warpAffine** | Applies 2×3 affine transformation matrices to images |
| **Gradio Blocks** | Python library for building interactive ML web applications |

---

*💅 Computer Vision | Barbie Edition | Python + OpenCV + Gradio 💅*
