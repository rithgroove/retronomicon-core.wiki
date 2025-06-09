# 1. Retronomicon

The retronomicon namespace encapsulates a collection of C++ utilities and abstractions built on top of the SDL (Simple DirectMedia Layer) libraries, aimed at simplifying 2D game development with a retro aesthetic. It provides a streamlined, modular interface for handling window management, rendering, audio, input, and game loop logic—allowing developers to focus on gameplay and design rather than low-level implementation details.

Designed with a focus on clarity, portability, and nostalgia, retronomicon helps developers build classic-style games using modern C++ and the robust SDL2 ecosystem.

## 1.1 Lib

The retronomicon::lib namespace contains the core utility functions, base classes, and foundational components that support the higher-level systems within the retronomicon framework. This includes common data structures, math helpers, resource management tools, timing utilities, and general-purpose routines that are not tied directly to rendering, input, or audio—but are essential for building robust, SDL-based games.

By separating low-level logic into lib, this namespace promotes modularity and reuse across different parts of the engine, serving as the backbone of the retronomicon game development toolkit.

###  1.1.1 Asset 

The retronomicon::lib::asset namespace provides a unified interface for loading and managing game assets in memory. It currently supports PNG image loading via the RawImage class and TrueType font loading via the Font class, making it easy to integrate visual and textual resources to SDL Libraries.

Designed with extensibility in mind, this namespace will evolve to include support for additional asset types such as audio files and various image formats. The goal is to offer a clean, centralized system for asset handling that abstracts away file I/O and decoding complexity, enabling efficient resource usage and simplified game development workflows.

### 1.1.2 Graphic

The retronomicon::lib::graphic namespace contains components and utilities related to graphical rendering within the Retronomicon framework. It provides abstractions over SDL’s rendering pipeline, including surfaces, textures, sprites, and draw routines, helping developers manage and display 2D visual elements with ease.

This namespace serves as the visual backbone of the engine, bridging low-level SDL rendering with higher-level game graphics needs. Future expansions may include support for tilemaps, animation systems, shaders, and advanced batching techniques.

#### 1.1.2.1 Renderable

The retronomicon::lib::graphic::renderable namespace defines the core interface for all drawable objects in the Retronomicon engine. At its heart is the Renderable abstract class, which establishes a common contract for any entity that can be rendered to the screen.

This namespace promotes consistency in rendering workflows by allowing various drawable elements—such as sprites, UI elements, and potentially tilemaps or particle systems—to inherit from Renderable and integrate seamlessly with the rendering pipeline.
