# Camera-Clip-Splitter
Houdini Solaris tool for USD camera frustum visualization and clipping range management with adjustable FG/MG/BG Splitter


# Camera Clip Splitter – Houdini Solaris
### User Guide & Tutorial

**Created by Pramod G**

## 1. Introduction

Camera Clip Splitter is a custom Houdini Solaris tool designed to visualize and manage camera clipping distances using a camera frustum guide.

It provides a simple interface to define Foreground (FG), Middle Ground (MG), and Background (BG) clipping regions, allowing artists to visualize different depth ranges of a camera directly in the Solaris viewport.

This tutorial explains each parameter in the interface and demonstrates how to configure the tool.

---

## 2. Getting Started

1. Open Houdini and create or open a Solaris stage.
2. Make sure your scene contains a valid USD camera.
3. Create or load the Camera Clip Splitter HDA.
4. Connect it to your Solaris workflow.
5. Open the node parameters to access the controls.

## 3. Understanding the Parameters

### A. Camera Settings

**Group Name**

Defines the name of the generated USD group.

Example:
`frustum_split`

The generated geometry will be organized under this group.

**Add Camera**

Specify the USD camera prim path that you want to use for frustum generation.

Example:
`/cameras/rendercamera`

The tool reads the camera's focal length, horizontal aperture, vertical aperture, and world transform to calculate the frustum.

### B. Split Type

**Split Type**

Select the desired split type from the dropdown.

The interface provides the MG split option for working with the middle-ground clipping region.

### C. Clipping Distance Controls

The clipping controls define the camera's depth range.

**FG – Foreground**

Parameter: `near_clip`

Defines the near clipping distance of the camera.

Example:
`20`

This determines the foreground clipping boundary.

**MG – Middle Ground**

Defines the intermediate clipping distance used by the split workflow.

Example:
`40`

Use this value to define the middle-ground split position.

**BG – Background**

Parameter: `far_clip`

Defines the far clipping distance of the camera.

Example:
`1000`

This determines the background clipping boundary.

**Important:** Maintain the following clipping relationship:

`FG < MG < BG`

Example:

- FG = 20
- MG = 40
- BG = 1000

This establishes the foreground, middle-ground, and background depth ranges.

### D. Frustum Visualization

**Frustum Lines ON / OFF**

Enables or disables the camera frustum wireframe visualization.

- Enabled: Displays the camera frustum lines.
- Disabled: Hides the frustum wireframe.

Use this option whenever you need a cleaner viewport.

**Frustum Size**

Controls the thickness of the generated frustum lines.

Example:
`0.0271`

Increase or decrease the value depending on your viewport requirements.

**Frustum Plane Visibility**

Controls the visibility of the clipping guide planes through their display opacity.

Range:
`0.0 – 1.0`

Example:
`0.561`

- 0.0 – Fully transparent.
- 0.5 – Semi-transparent.
- 1.0 – Fully opaque.

Adjust this value to achieve a comfortable viewport display.

### E. Advanced Controls

These controls are intended for users who understand camera clipping behavior.

**Clip Offset**

Enables additional clipping offset control.

When enabled, the Clip Offset parameter becomes available for adjustment.

Example:
`0.5`

Use this control for fine-tuning clipping boundaries within the supported split workflow.

**Near Clip Fix (FG)**

Provides an additional foreground near-clipping adjustment option.

Enable this option when you need to apply the foreground clipping correction supported by the HDA.

**Note:** Avoid changing these advanced settings unless you understand how they affect your clipping setup.

---

## 4. Step-by-Step Workflow

### Step 1 – Select Your Camera

Enter the USD camera prim path in the Add Camera field.

Example:

`/cameras/rendercamera`

### Step 2 – Set the Group Name

Enter a name for your generated frustum group.

Example:

`frustum_split`

### Step 3 – Configure the Clipping Range

Set your desired clipping distances.

Example:

| Parameter | Value |
|---|---:|
| FG | 20 |
| MG | 40 |
| BG | 1000 |

Make sure the clipping distances follow the correct order.

### Step 4 – Enable Frustum Visualization

Enable **Frustum Lines ON / OFF** to display the camera frustum wireframe.

Adjust Frustum Size to control the line thickness.

### Step 5 – Adjust Plane Visibility

Use Frustum Plane Visibility to control the opacity of the clipping guide planes.

Adjust it until the planes are clearly visible without obstructing your scene.

### Step 6 – Fine-Tune Advanced Settings

If required, enable Clip Offset or Near Clip Fix (FG) and adjust the corresponding settings.

These options should be used carefully.

### Step 7 – Evaluate the Node

Evaluate the node to generate the camera frustum and clipping guide geometry in your Solaris stage.

You can now inspect the clipping boundaries directly in the viewport.

---

## 5. Generated USD Hierarchy

The tool generates the following USD structure:

    /frustum_split
        /Frustum
        /FG_Clip
        /BG_Clip

**Frustum**
- Contains the camera frustum wireframe.

**FG_Clip**
- Represents the foreground clipping plane.

**BG_Clip**
- Represents the background clipping plane.

The generated geometry uses USD Guide purpose for viewport visualization.

---

## 6. Tips & Best Practices

- Always use a valid USD camera prim path.
- Keep FG, MG, and BG values in the correct order.
- Adjust Frustum Size according to your scene scale.
- Use Plane Visibility to avoid obstructing the viewport.
- Disable Frustum Lines when they are not needed.
- Use advanced clipping controls carefully.
- Recheck the camera clipping range after making adjustments.

---

## 7. Technical Information

**Developed Using:**
- SideFX Houdini Solaris
- Python
- Pixar USD
- Houdini Python API
- USD Geometry API

**Main USD Components:**
- USD Xform
- USD BasisCurves
- USD Mesh
- USD Camera

**Author:** Pramod G

---

## 8. Credits

Camera Clip Splitter is a custom tool developed to simplify camera clipping visualization and improve camera depth management workflows in Houdini Solaris.

**Created by Pramod G**


