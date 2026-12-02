
<img width="1672" height="941" alt="Houdini Camera Clip Splitter Tutorial Board" src="https://github.com/user-attachments/assets/9e3d4cd8-bbb4-443b-8fbe-e982756c718a" />

<img width="1344" height="756" alt="Houdini Camera Clip Splitter" src="https://github.com/user-attachments/assets/17bfad44-b6aa-43b6-a4a2-8ad848faecf8" />



# 🚀 Camera Clip Splitter – Houdini Solaris

**A Camera-Based FG / MG / BG Separation Tool for Efficient Rendering**

---

## 📌 Overview

In large-scale environment lighting and rendering workflows, separating Foreground (FG), Middle Ground (MG), and Background (BG) geometry into individual render layers is often necessary to achieve greater flexibility during compositing.

However, manually separating these regions can become a tedious and time-consuming process, especially when working with large environments containing thousands of USD primitives.

Traditionally, artists may need to manually select, prune, hide, or organize geometry based on its distance from the camera. This process becomes increasingly difficult as the environment grows in complexity.

There are several challenges with this approach:

- Manually identifying and separating FG, MG, and BG geometry takes time.
- Large environments can contain thousands of individual objects and nested USD hierarchies.
- Accidentally pruning required geometry can result in missing elements in the final render.
- Finding and restoring previously removed geometry can be difficult.
- Maintaining consistent separation across multiple shots and camera changes requires additional effort.
- Managing separate render layers becomes more complicated when the environment changes frequently.

To address these challenges, I developed **Camera Clip Splitter**, a custom Houdini Solaris tool designed to simplify camera-based depth separation for FG, MG, and BG rendering.

The tool uses camera clipping boundaries to establish depth regions, providing a visual and adjustable workflow for organizing the environment into separate rendering sections.

The goal is to reduce repetitive manual work, improve control over scene separation, and make large environment rendering workflows easier to manage.

---

## 🎯 Purpose of the Tool

The primary purpose of Camera Clip Splitter is to divide the camera's visible depth range into three logical regions:

### 🟢 FG – Foreground

The foreground region contains geometry closest to the camera.

This region can be rendered independently from the middle ground and background, allowing artists to manage foreground elements separately during lighting and compositing.

### 🟡 MG – Middle Ground

The middle-ground region contains geometry between the foreground and background clipping boundaries.

It helps isolate the primary environment elements that occupy the middle depth of the camera view.

### 🔵 BG – Background

The background region contains geometry located farther away from the camera.

Separating the background makes it easier to manage distant environments independently, particularly in large-scale scenes.

Each region can be handled as an individual rendering section, giving artists greater flexibility when preparing separate render outputs.

---

## ⚙️ How It Works

Camera Clip Splitter uses the selected USD camera as the reference for calculating depth-based clipping boundaries.

Instead of relying entirely on manual geometry selection, the workflow is based on camera-space depth distances.

### 1. Camera Selection

The artist specifies the USD camera prim path.

The tool reads the camera properties, including:

- Focal Length
- Horizontal Aperture
- Vertical Aperture
- World Transform
- Camera Clipping Range

These properties are used to calculate the camera frustum.

### 2. Camera Frustum Calculation

The tool calculates the camera frustum based on the selected camera's optical properties.

The frustum defines the visible camera volume and provides the reference for positioning the clipping boundaries.

The generated guide geometry helps artists understand where the FG and BG clipping planes are positioned relative to the camera.

### 3. FG / MG / BG Depth Separation

The clipping boundaries define the depth regions used for the FG / MG / BG workflow.

By adjusting the clipping distances, artists can control where one region ends and the next begins.

This provides a more structured approach to separating large environments for individual renders.

### 4. Independent Rendering

Once the depth regions are configured through the workflow, the corresponding FG, MG, and BG sections can be prepared for separate rendering.

This gives artists more flexibility to manage render outputs and make individual adjustments without unnecessarily rebuilding the entire environment separation manually.

---

## 🛠️ Main Features

### Camera-Based Clipping

Uses the selected USD camera to calculate clipping boundaries and establish depth-based separation.

### FG / MG / BG Workflow

Provides a dedicated interface for managing the three environment depth regions.

### Automatic Frustum Visualization

Generates camera frustum guide geometry based on the camera's focal length and aperture settings.

### Adjustable Clipping Boundaries

Allows artists to control the depth ranges used for separating environment regions.

### Frustum Lines ON / OFF

Enable or disable the frustum wireframe visualization depending on the artist's requirements.

### Frustum Size

Adjust the thickness of the generated frustum lines for better viewport visibility.

### Frustum Plane Visibility

Control the opacity of the clipping guide planes to make the depth boundaries easier to identify without obstructing the viewport.

### USD-Based Workflow

The tool generates its guide geometry directly within the Solaris USD stage using USD Mesh and BasisCurves primitives.

### Automatic Camera Clipping Update

Updates the selected USD camera's clipping range based on the configured near and far clipping values.

---

## 🎛️ Parameter Description

### 1. Group Name

Defines the root group name for the generated frustum and clipping geometry.

This keeps the generated USD hierarchy organized.

### 2. Add Camera

Specifies the USD camera prim path used for calculating the frustum and clipping boundaries.

Example:

`/cameras/rendercamera`

### 3. Split Type

Controls the FG / MG / BG split workflow.

### 4. FG – Foreground

Defines the foreground clipping distance.

### 5. MG – Middle Ground

Defines the middle-ground clipping boundary.

### 6. BG – Background

Defines the background clipping distance.

Together, these values provide control over the depth separation workflow.

### 7. Frustum Lines ON / OFF

Enables or disables the generated camera frustum wireframe.

### 8. Frustum Size

Controls the thickness of the frustum guide lines.

### 9. Frustum Plane Visibility

Controls the display opacity of the generated clipping planes.

Values range from 0 to 1.

### 10. Clip Offset

Provides additional control over clipping boundary adjustments.

### 11. Near Clip Fix (FG)

An advanced foreground clipping adjustment intended for situations where additional control over the near clipping boundary is required.

---

## ⚠️ Why Not Use Manual FG / MG / BG Separation?

Manual separation is a common approach, but it comes with several limitations when dealing with large environments.

**Problem 1 – Time-Consuming Workflow**

Artists need to manually identify, select, prune, and organize geometry into different depth regions.

As the environment becomes larger, this process takes more time.

**Problem 2 – Accidental Geometry Removal**

While manually pruning geometry, there is always a possibility of removing objects that are still required in another render region.

This can result in missing geometry and additional troubleshooting.

**Problem 3 – Difficult to Track and Restore Geometry**

When working with multiple FG, MG, and BG render setups, keeping track of which objects were removed or hidden can become complicated.

Restoring the original scene setup may require additional manual work.

**Problem 4 – Repetitive Work**

When camera positions or clipping requirements change, artists may need to revisit their geometry separation and update the individual render setups.

### The Goal of Camera Clip Splitter

Make the separation process more structured and controllable through camera-based clipping boundaries, reducing the dependency on repetitive manual geometry management.

---

## 🎬 Production Benefits

- Faster FG / MG / BG preparation.
- Reduced manual geometry pruning.
- Better organization of large environment scenes.
- More control over camera-based depth separation.
- Easier management of individual render sections.
- Greater flexibility during lighting iterations.
- Better control over separate render outputs.
- A more organized workflow for compositing.

---

## 💻 Technical Information

**Developed Using:**

- SideFX Houdini
- Houdini Solaris
- Python
- Pixar USD
- USD Geometry API
- Houdini Python API

**USD Modules:**

- `pxr.Usd`
- `pxr.UsdGeom`
- `pxr.Gf`
- `pxr.Sdf`

### Generated USD Hierarchy

Example output:

```text
/frustum_split
    /Frustum
    /FG_Clip
    /BG_Clip
```

**Frustum**
- Contains the generated camera frustum wireframe.
- Uses USD BasisCurves.

**FG_Clip**
- Contains the foreground clipping guide plane.
- Uses USD Mesh.

**BG_Clip**
- Contains the background clipping guide plane.
- Uses USD Mesh.

The generated guide geometry uses USD Guide purpose for viewport visualization.

### Validation

The Python implementation includes checks for:

- Valid USD camera paths.
- Camera focal length and aperture values.
- Valid near and far clipping distances.
- Frustum line width.
- Plane opacity.
- Houdini FPS and USD time-code settings.
- Valid output prim paths.
- Camera hierarchy conflicts.

---

## 📦 Requirements

- SideFX Houdini with Solaris support.
- Python.
- Pixar USD Python API.
- A valid USD Camera in the Solaris stage.

---

## 👨‍💻 About the Tool

Camera Clip Splitter was developed to address a practical challenge in environment lighting and rendering workflows.

The intention is to simplify FG / MG / BG separation, reduce repetitive manual operations, and provide a more controllable approach to rendering large environments.

**Specialization:** Lighting | Look Development | Rendering | Houdini Solaris | USD | Python | VFX Pipeline Development

---

*Always looking for ways to make lighting and rendering workflows smarter, more efficient, and artist-friendly.*
