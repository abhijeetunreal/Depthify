# Depthify - AI Depth Map Generator

## Overview

**Depthify** is a simple web-based application that converts any image into a detailed depth map using artificial intelligence. Everything runs locally in your browser—no data is uploaded, processed on external servers, or shared with anyone. Your images and results are completely private and never leave your device.

## Key Features

✨ **Image to Depth Map Conversion** - Upload an image and instantly generate a highly detailed depth map using advanced AI.

🔒 **100% Local Processing** - All computation happens in your browser. Your data never leaves your device.

📥 **Multiple Download Formats**
- Grayscale depth map (normalized 8-bit)
- Colored depth map with Magma colormap for enhanced visualization

🎨 **Multiple Visualization Modes**
- **Original View** - See your uploaded image
- **Depth Map View** - View the generated depth map with optional colormap
- **3D Parallax View** - Interactive 3D visualization with mouse controls for immersive depth inspection

🎚️ **Interactive 3D Controls** - Adjust displacement scale in real-time to control the depth extrusion in 3D view.

## How It Works

### Architecture

The application uses a modern web architecture combining multiple technologies:

1. **Frontend UI** - Built with HTML5, Tailwind CSS, and Lucide icons for a clean, responsive interface
2. **Neural Network** - Uses the **Xenova/depth-anything-small-hf** model for depth estimation
3. **Web Worker** - Runs the AI model in a background thread to prevent UI blocking
4. **Three.js** - Renders 3D visualization with texture displacement

### Implementation Details

#### 1. **Image Upload & Processing**
- Users upload images via drag-and-drop or file selector
- Images are automatically resized to max 1024x1024 pixels for optimal performance
- Supported formats: JPEG, PNG, WebP
- Resized images are converted to JPEG with 0.8 quality for efficient processing

#### 2. **AI Model & Background Worker**
- The depth estimation model runs in a Web Worker (separate thread) using the Hugging Face Transformers.js library
- **WebGPU** is used as the primary backend for GPU acceleration (if available)
- **WASM (WebAssembly)** is used as fallback for compatibility
- Model is loaded once on application startup (~100-200MB depending on backend)
- First run may take a few moments as the model is downloaded and cached

#### 3. **Depth Map Generation**
The AI model analyzes the input image and produces depth values for each pixel:
- Depth data is normalized (min-max scaling) to 0-255 range
- Output can be rendered as:
  - **Grayscale**: Direct pixel-value representation (dark = near, bright = far)
  - **Colored**: Magma colormap applied (purple = near, yellow = far)

#### 4. **Visualization Modes**

**Depth Map View:**
- Displays the processed depth map on an HTML5 canvas
- Toggle between grayscale and Magma colormap with a checkbox

**3D Parallax View:**
- Uses Three.js to create an interactive 3D model
- The original image is mapped as texture onto a plane mesh
- Depth map is applied as a displacement map to create 3D geometry
- Adjustable displacement scale slider changes extrusion height
- Mouse movement controls camera rotation (parallax effect)
- Lighting (ambient + directional) enhances 3D perception

#### 5. **Export & Download**
- Downloads are generated client-side using Canvas `toDataURL()`
- Two export options:
  - Grayscale PNG (smaller file size, for analysis)
  - Colored PNG (Magma colormap, for visualization)
- Files are automatically named (`depth_grayscale.png`, `depth_colored.png`)

### Technology Stack

| Component | Technology |
|-----------|-----------|
| **UI Framework** | HTML5 + Tailwind CSS |
| **Icons** | Lucide Icons |
| **AI Model** | Hugging Face Transformers.js |
| **Depth Estimation** | Xenova/depth-anything-small-hf |
| **Compute Backends** | WebGPU + WASM (fallback) |
| **Concurrency** | Web Workers |
| **3D Graphics** | Three.js |
| **Export** | HTML5 Canvas API |

## Usage

### Getting Started

1. **Open the Application** - Simply open `index.html` in a modern web browser
2. **Wait for Model Load** - The first time you open the app, the AI model will load (this may take a minute)
3. **Upload an Image** - Click the upload area or drag & drop an image
4. **Generate Depth Map** - Click the "Generate Depth Map" button
5. **Explore Results** - Switch between Original, Depth Map, and 3D Parallax views
6. **Download** - Use the export buttons to download your depth maps

### Tips for Best Results

- **Image Quality**: High-resolution, well-lit images produce better depth maps
- **Scene Complexity**: Images with varied depth (not flat) produce more interesting results
- **File Size**: Larger images are auto-resized to 1024x1024 for performance
- **3D View**: Use the displacement scale slider to emphasize or downplay depth

## Browser Requirements

- **WebGPU Support** (fastest) - Chrome/Edge 113+, Firefox 129+
- **WebAssembly Support** (fallback) - All modern browsers

For best performance, use a browser supporting WebGPU.

## Privacy & Security

✅ **Zero Data Collection** - No analytics, tracking, or telemetry  
✅ **No Network Uploads** - Everything processes locally  
✅ **No Cookies** - No cookies are stored  
✅ **Open Source Logic** - All code is visible in `index.html`  

Your images are:
- Never sent to any server
- Never stored anywhere except your device memory
- Lost when you refresh or close the page (by design)

## Performance Notes

- **First Run**: 1-2 minutes (model download + compilation)
- **Subsequent Runs**: 30-60 seconds per image (depends on your hardware)
- **Model Size**: ~100-200MB (WebGPU is faster, WASM is more compatible)
- **Memory Usage**: ~500MB-1GB during processing

## Helpful Tips

**Improving Performance:**
- Use a recent Chrome/Edge browser for WebGPU support
- Close unnecessary browser tabs to free up memory
- Use reasonably-sized images (don't upload 4K+ images)

**Getting Better Results:**
- Photos with clear foreground/background separation work best
- Avoid very dark or very washed-out images
- Scenes with multiple depth layers produce richer depth maps

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Model stuck loading | Refresh the page and wait; model may be downloading |
| Processing takes too long | Your browser may be using WASM instead of WebGPU; try Chrome/Edge |
| Out of memory error | Close other tabs and refresh; your device may not have enough RAM |
| 3D view not rendering | Ensure your browser supports WebGL (most modern browsers do) |

## File Structure

```
DepthMapCreator/
├── index.html          # Single-file application
└── README.md          # This file
```

The entire application is self-contained in `index.html` with no external dependencies (all libraries are loaded via CDN).

## License

This project uses:
- **Transformers.js** - Apache 2.0
- **Three.js** - MIT
- **Tailwind CSS** - MIT
- **Lucide Icons** - ISC
- **Depth Anything Model** - Attribution required (see model card)

---

**Summary**: Depthify is a privacy-first, completely local web application for converting images to depth maps. No installation, no uploads, no tracking—just open and use.
