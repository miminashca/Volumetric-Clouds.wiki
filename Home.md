# **Volumetric Clouds Renderer for Unity URP**

<img width="945" height="528" alt="Снимок экрана 2025-08-14 в 22 59 05" src="https://github.com/user-attachments/assets/bb8f5320-a7f8-46cc-b17d-2e56f5d3a1fa" />
<img width="945" height="528" alt="Снимок экрана 2025-08-14 в 22 58 26" src="https://github.com/user-attachments/assets/5c818b8a-eef4-4973-b38b-9b22056fff88" />

This repository contains a complete, real-time volumetric cloud rendering system for Unity's Universal Render Pipeline (URP). The feature is built using a custom HLSL shader and a C# ScriptableRendererFeature, demonstrating an end-to-end workflow for advanced custom rendering.

## **Key Technical Features**

**Core Ray-Marching:** Renders volumetric clouds within a defined container.

**Physically-Based Lighting:** Implements a Henyey-Greenstein phase function for realistic light scattering and a light-march for accurate volumetric self-shadowing, beers law and powder effect.

**Advanced Shaping:** Uses multiple layers of 3D procedural noise to create complex, eroded cloud shapes with a high degree of artistic control.

**Flexible Artistic Controls:** Exposes parameters for color, shadow tint, density, coverage, edge softness, etc to allow for a wide range of cloud types and moods.

**Modern URP Integration:** Engineered specifically for Unity’s new Render Graph system, providing a robust example of how to implement custom rendering features in recent versions of the engine.

## **The Core Challenge**
This project was developed for Unity's modern Render Graph, which currently has limited public documentation. A significant part of the development involved debugging and architecting the C# ScriptableRendererFeature to communicate reliably with the HLSL shader. The resulting framework is a stable and insightful example of how to integrate custom full-screen effects into the latest URP architecture.

## **How to Use**
Clone or download this repository and open the project in a compatible version of Unity (Unity 6 recommended).
The core logic is contained within the VolumetricCloudsFeature.cs script and the VolumetricClouds.shader file.
To add the effect to a scene, you must add the VolumetricCloudsFeature to your project's active URP Renderer asset.
A VolumetricCloudsManager GameObject must be present in the scene, which holds a reference to a Transform that acts as the container defining the cloud volume's position and scale. All shader settings are controlled from the Inspector of the VolumetricCloudsFeature on the Renderer asset.
