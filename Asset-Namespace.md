# 1. Description 

The retronomicon::lib::asset namespace provides a unified interface for loading and managing game assets in memory. It currently supports PNG image loading via the RawImage class and TrueType font loading via the Font class, making it easy to integrate visual and textual resources into SDL-based games.

Designed with extensibility in mind, this namespace will evolve to include support for additional asset types such as audio files and various image formats. The goal is to offer a clean, centralized system for asset handling that abstracts away file I/O and decoding complexity, enabling efficient resource usage and simplified game development workflows.

# 2.Classes

## 2.1 AssetManager

The AssetManager class provides centralized management of game assets such as images and fonts within the retronomicon::lib::asset namespace. Its primary purpose is to handle asset loading efficiently by minimizing redundant disk I/O and memory usage.

Key Features:
- **Asset Caching:** Once an asset (e.g., a PNG image or a TrueType font) is loaded from disk, it is stored internally in a dictionary (std::unordered_map) keyed by a user-defined name.
- **Reusability:** Subsequent requests for the same asset name will return a reference to the already-loaded object from memory instead of reloading it from disk.
- **Supported Types:**
    - RawImage – for raster images (currently supporting PNG).
    - Font – for font resources using TrueType files.

Future Plans:
- **Sound and Music Support:** AssetManager is planned to support loading and caching of audio assets (e.g., sound effects, background music) in upcoming versions, further unifying asset handling under a single management interface.

## 2.2 RawImage

The RawImage class in the retronomicon::lib::asset namespace is responsible for loading image files and preparing them as GPU-ready textures using SDL. Unlike traditional approaches that rely on SDL_Surface, RawImage directly wraps image data into an SDL_Texture, optimizing it for real-time rendering.

Key Features:
- **Texture-Oriented Design:** RawImage skips the intermediate SDL_Surface step and creates SDL_Texture objects directly. This ensures better performance and compatibility with SDL’s hardware-accelerated rendering pipeline.
- **Renderer-Aware:** Since SDL_Texture requires an SDL renderer context, RawImage depends on an existing SDL_Renderer during construction or loading. This makes it tightly integrated with the engine’s graphics pipeline.
- **Integration with Sprites and UI:** Other components, such as sprite classes or UI elements, use RawImage to retrieve preloaded textures instead of handling image loading themselves. This ensures consistency and centralized control over image resources.

## 2.3 Font

The Font class in the retronomicon::lib::asset namespace is designed to simplify text rendering in SDL-based games. It handles both the loading of TrueType font files and the rendering of text strings into GPU-ready SDL_Texture objects for efficient display. 

Key Features:
- **Font Loading:** Loads a TrueType font (TTF) file into memory using SDL_ttf and stores it as a reusable font object.
- **Text Rendering:** Provides functionality to render strings as SDL_Texture objects. This allows for easy integration with the engine’s rendering pipeline, enabling on-screen text such as UI labels, scores, messages, and menus.
- **Flexible Styling (Planned):** While basic rendering is supported, future versions may include styling options like color, alignment, wrapping, and font effects.