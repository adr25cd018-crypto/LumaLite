# 🌌 LumaLite v1.0.0

### Minecraft Java Edition Shader Pack

**Six Quality Modes. From Integrated Graphics to Cinematic Visuals.**

LumaLite is a Minecraft Java Edition shader pack focused on visual quality, configurable graphics, lighting improvements and performance-conscious rendering.

Whether you're using integrated graphics or a dedicated GPU, LumaLite aims to offer a suitable graphical experience through six different quality presets.

---

## 👋 A Note About This Project

**LumaLite is my first shader-pack project.**

I'm still learning, experimenting and improving my understanding of shader development and graphics programming.

As this is my first release, some features may contain bugs, errors, incomplete implementations or compatibility issues. I cannot guarantee that everything will work perfectly on every system.

I will continue working on LumaLite, investigating reported problems, fixing issues and improving its features in future updates.

**Your feedback, suggestions and bug reports are genuinely appreciated.** They will help me learn and make LumaLite better.

Thank you for checking out my project!

---

## ✨ Features

- Six configurable graphics quality presets.
- Dedicated Potato Mode for low-end systems.
- Experimental Light Propagation Volumes (LPV).
- Adaptive LPV Quality system.
- Configurable lighting and shadows.
- PBR material support.
- Ambient occlusion and reflections.
- Performance-conscious graphics configurations.

## 🎮 Quality Modes

| Mode | Description | Target Hardware |
|---|---|---|
| 🥔 Potato | Minimal graphical workload | Low-end integrated graphics |
| Normal | Basic visual enhancements | Entry-level systems |
| Medium | Balanced visual quality and performance | Mainstream systems |
| High | Enhanced lighting and shadows | Mid-range GPUs |
| Ultra | Advanced graphical effects | High-end GPUs |
| 🔥 Absolute | Maximum available visual quality | Powerful GPUs |

### 🥔 Potato Mode

Potato Mode is designed for low-end computers, particularly systems without a dedicated graphics card.

It aims to reduce GPU workload by disabling or reducing demanding effects, such as:

- Global illumination and LPV.
- Advanced shadow effects.
- PBR and parallax mapping.
- Screen-space reflections.
- SSAO and SSGI.
- Volumetric clouds.
- Bloom and god rays.

**Note:** Potato Mode does not guarantee compatibility or smooth performance on every integrated GPU. Results depend on GPU capabilities, graphics drivers and system configuration.

### Normal Mode
A lightweight configuration providing basic visual enhancements without enabling the most demanding effects.

### Medium Mode
A balanced configuration combining selected graphical improvements with performance-conscious settings.

### High Mode
A higher-quality configuration with enhanced lighting, shadows and material effects.

### Ultra Mode
Designed for more capable GPUs, offering more demanding graphical effects and higher-quality rendering settings.

### Absolute Mode
The highest-quality configuration available in this release. It is intended for powerful hardware and may have a substantial performance cost.

---

## 💡 Lighting Technology

### Light Propagation Volumes (LPV)

LumaLite includes an experimental LPV-based global illumination system.

Light Propagation Volumes are a technique for approximating indirect lighting by propagating lighting information through a three-dimensional grid.

The system aims to provide:

- Approximate indirect illumination.
- Coloured light propagation.
- Improved lighting interaction.
- Configurable propagation quality.
- Adaptive LPV workload management.

**Experimental status:** LPV is still under development and requires additional visual, compatibility and runtime testing.

---

## 🖥️ Compatibility

| Component | Target / Status |
|---|---|
| Minecraft | Java Edition |
| Shader Loader | Iris Shaders |
| Mod Loader | Fabric |
| Performance Mod | Sodium |
| Primary Graphics API | OpenGL |
| Vulkan | Native backend not confirmed |

### Graphics API information

LumaLite primarily targets the **OpenGL shader-rendering environment** used by its intended Minecraft shader setup.

**Native Vulkan support is not currently confirmed or claimed for this release.**

Vulkan compatibility requires an appropriate rendering runtime and shader integration. Adding Vulkan-related configuration alone does not provide a native Vulkan backend.

Compatibility may vary depending on Minecraft, Iris, GPU drivers and hardware.

---

## 📥 Installation

### Requirements

- Minecraft Java Edition.
- Fabric Loader.
- Iris Shaders.
- Sodium (recommended for the Fabric setup).

### Installation Steps

1. Install Minecraft Java Edition.
2. Install Fabric Loader for your Minecraft version.
3. Install Iris Shaders.
4. Install Sodium if required by your setup.
5. Download the LumaLite ZIP release.
6. Open your Minecraft `shaderpacks` folder.
7. Place the LumaLite ZIP file inside that folder.
8. Launch Minecraft.
9. Navigate to **Options → Video Settings → Shader Packs**.
10. Select LumaLite and choose your preferred quality mode.

**Important:** Do not extract the shader ZIP unless the release instructions specifically require it.

---

## ⚙️ Recommended Quality Presets

These are starting recommendations, not guaranteed performance results.

| Hardware Category | Suggested Preset |
|---|---|
| Older integrated graphics | Potato |
| Modern integrated graphics | Potato / Normal |
| Entry-level dedicated GPU | Normal / Medium |
| Mid-range GPU | Medium / High |
| High-end GPU | Ultra |
| Powerful enthusiast GPU | Absolute |

---

## 🧪 Validation and Testing Status

The following validation information is based on the development checks reported for this release.

| Validation | Status |
|---|---|
| Shader source structure checks | Reported passed |
| Include references | 48/48 reported resolved |
| Quality configurations | 6 |
| ZIP integrity | Reported passed |
| GLSL compilation | Not verified |
| Minecraft runtime testing | Not verified |
| GPU performance benchmarks | Not verified |
| Integrated GPU testing | Not verified |
| Native Vulkan testing | Not verified |

I intend to expand testing and improve compatibility as development continues.

If you encounter an issue, please include your Minecraft version, Iris version, GPU model, driver version and relevant logs when reporting it.

---

## ⚠️ Known Limitations

- Performance depends on hardware and scene complexity.
- LPV is experimental.
- Potato Mode cannot overcome unsupported GPU features or graphics drivers.
- Native Vulkan support is not established.
- Runtime compatibility has not been fully verified.
- Absolute Mode may significantly reduce performance on weaker hardware.

---

## 🛠️ Future Development

Some areas I would like to improve in future releases include:

- LPV accuracy and stability.
- Temporal lighting stability.
- GPU resource and memory optimization.
- PBR material compatibility.
- Adaptive quality management.
- Integrated graphics support.
- Compatibility across different GPU vendors.
- Shader compilation and runtime validation.
- Overall visual quality and performance.

These are development goals, not promises that every feature will be included in the next release.

---

## 👨‍💻 Development Approach

LumaLite is developed through shader experimentation, source-code review, implementation, optimization and testing.

AI-assisted tools may be used as part of the development process. However, generated code and suggested improvements should be reviewed, understood and tested rather than accepted without verification.

My goal is to keep learning about shader development, understand the rendering techniques I implement, identify mistakes and gradually improve the project.

---

## 📜 License and Attribution

A license has not yet been specified for this project.

A suitable open-source license should be selected and added through a `LICENSE` file before granting others permission to reuse, modify or redistribute the project.

Any third-party code, assets or borrowed implementations must retain their applicable licenses and attribution requirements.

---

## ⭐ Feedback and Contributions

LumaLite is an evolving project, and constructive feedback is welcome.

If you try LumaLite, you can help by:

- ⭐ Starring the repository.
- 🐛 Reporting reproducible bugs.
- 💡 Suggesting improvements.
- 🧪 Sharing compatibility results.
- 📸 Sharing screenshots and performance observations.

Thank you for taking the time to explore LumaLite!

---

**LumaLite v1.0.0**

*One shader pack. Six quality levels. Different hardware, one experience.*