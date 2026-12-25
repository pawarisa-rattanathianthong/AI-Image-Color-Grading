# AI Image Color Grading

An AI-assisted image processing pipeline that uses YOLOv8 instance segmentation to separate the subject from its background, apply independent color grading, and composite the layers with creative photographic effects.

Developed as an Image Processing coursework project in Computer Science, Faculty of Science, Silpakorn University.

## Results

### Before and After

**Example 1 — Monitor lizard (main presentation example)**

![Monitor lizard before and after color grading](results/before-after.png)

**Example 2 — Dog (additional notebook example)**

![Dog before and after color grading](results/dog-before-after.png)

Both examples demonstrate independent subject and background grading, background blur, vignette, and chromatic aberration.

### Background Effects

**Example 1 — Monitor lizard**

![Monitor lizard background effects from the original presentation](results/background-effects.png)

**Example 2 — Dog**

![Dog background effects from the notebook](results/dog-background-effects.png)

### Independent Subject and Background Layers

**Example 1 — Monitor lizard**

![Monitor lizard subject and background layers](results/subject-background-layers.png)

**Example 2 — Dog**

![Dog subject and background layers](results/dog-subject-background-layers.png)

The monitor lizard figures are original results from the project presentation (slides 9, 12, and 13). The dog figures are original saved outputs of the included notebook. These figures illustrate visual effects on two example images rather than quantitative performance or image-quality benchmarks.

## Project Features

- DNG image decoding with RawPy, automatic white balance, and cropping
- Subject segmentation using a pretrained YOLOv8n-seg model
- Soft mask generation using resizing and Gaussian smoothing
- Independent brightness, contrast, saturation, and HSV adjustments
- Gaussian background blur and mask-based alpha compositing
- Vignette and simulated chromatic aberration
- Alternative background effects: blur, sepia, black and white, oil-painting stylization, stylized rendering, and pixelation
- Side-by-side image visualization and PNG output

## Processing Pipeline

```mermaid
flowchart TD
    A[DNG Input] --> B[RawPy Decode and Crop]
    B --> C[YOLOv8 Instance Segmentation]
    C --> D[Soft Subject Mask]
    B --> E[Independent Color Grading]
    E --> F[Subject Layer]
    E --> G[Background Layer]
    G --> H[Gaussian Blur]
    D --> I[Alpha Compositing]
    F --> I
    H --> I
    I --> J[Vignette and Chromatic Aberration]
    I --> K[Alternative Background Effects]
    J --> L[Final Output]
    K --> M[Effects Comparison]
```

## Technical Details

| Component | Implementation |
|---|---|
| Image input | DNG file, decoded using RawPy |
| Segmentation | Pretrained Ultralytics YOLOv8n-seg |
| Detection confidence threshold | 0.25 |
| Mask | First returned instance mask, resized and Gaussian-smoothed |
| Color adjustments | Pillow enhancement and OpenCV RGB/HSV conversion |
| Compositing | NumPy mask-weighted blending |
| Post-processing | Gaussian blur, vignette, channel shifts |
| Visualization | Matplotlib |

The segmentation model is used for inference; this project does not train a new YOLO model.

## Technologies

- Python (original notebook metadata: 3.11.9)
- Jupyter Notebook
- RawPy
- Ultralytics YOLOv8
- OpenCV
- NumPy
- Pillow
- Matplotlib

## Repository Structure

```text
AI-Image-Color-Grading/
├── ai_image_color_grading.ipynb
├── img/
│   └── dng/
│       └── README.md
├── results/
│   ├── before-after.png
│   ├── background-effects.png
│   ├── subject-background-layers.png
│   ├── dog-before-after.png
│   ├── dog-background-effects.png
│   └── dog-subject-background-layers.png
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/pawarisa-rattanathianthong/AI-Image-Color-Grading.git
cd AI-Image-Color-Grading
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

On Windows Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Dependencies are listed from the original imports; versions have not been pinned or verified in a fresh environment.

### 4. Prepare an input image

Place a compatible DNG image that you are authorized to use at:

```text
img/dng/dude.dng
```

Alternatively, update `INPUT_IMAGE_PATH` in the notebook configuration cell. Use an image tall enough for the configured top crop or adjust `TOP_CROP`.

The source DNG is not included in this public portfolio package. The notebook contains the original saved results. The pretrained model weights are not included; Ultralytics may require an internet connection to obtain the weights on first use.

### 5. Open and run the notebook

```bash
jupyter notebook ai_image_color_grading.ipynb
```

Run the cells sequentially from the repository root. A successful run should display the processed images and write the final RGB-to-BGR-converted PNG to `output2.png`.

## Limitations and Future Improvements

- Segmentation depends on the pretrained model's detections and may fail when no mask is returned; the original notebook does not handle that case.
- Only the first detected instance mask is used. Multiple subjects may require a different selection or mask-combination method.
- Image quality and output appearance depend on the input image, grading parameters, and mask boundaries.
- The original HSV hue wrap and intermediate JPEG export would benefit from a separate correctness review; the final example is exported explicitly using RGB-to-BGR conversion.
- This is an academic demonstration, not a production photo editor. No new runs or objective image-quality measurements were performed for this portfolio package.

## Project Credit

Image Processing coursework, Faculty of Science, Silpakorn University.

Portfolio contributor: **Pawarisa Rattanathianthong**

[GitHub Profile](https://github.com/pawarisa-rattanathianthong)
