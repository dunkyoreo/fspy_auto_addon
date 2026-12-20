# [fspy_auto_addon](https://dunkyoreo.github.io/fspy_auto_addon/)

**Photo to matching Blender camera, automatically.**

fspy_auto_addon is a Blender add-on. Import a photo and it finds the straight lines and vanishing points in it, then sets up a camera that matches: focal length, rotation, the photo as a background image, the render size, and a floor grid on Z = 0. You can model on top of the photo right away. If the automatic result is wrong, you can drag the lines yourself in the viewport.

> **Not affiliated with fSpy.** fspy_auto_addon was inspired by [fSpy](https://fspy.io), the excellent open-source tool for matching cameras to photos by placing vanishing lines by hand. fspy_auto_addon is an independent project with its own code, and it is not made, endorsed or supported by the fSpy authors.

**Project page:** [https://dunkyoreo.github.io/fspy_auto_addon/](https://dunkyoreo.github.io/fspy_auto_addon/) 

## What it is for

Recreating something in 3D from a photo: a room, a street corner, a shop front, a piece of architecture. The first step is always a camera that sees the world the way the photographer's did. Doing this by hand takes a few minutes per photo. fspy_auto_addon does the line placing for you, so you start modelling straight away.

## Features

- One step from photo to camera: focal length, rotation, background image, render resolution.
- Floor grid (Z = 0) and world-origin axes, so you can see at once whether the fit is right.
- A **confidence rating** (High / Medium / Low) with notes on what was weak.
- **Edit Lines**: a viewport editor with draggable lines and a live camera update, for when automatic detection fails or you want to fine-tune.
- Uses EXIF focal length when the photo has it, and respects phone-photo orientation flags.
- Runs on what ships with Blender (numpy). Nothing else to install.
- Headless mode for scripting.

## Install

1. Download `fspy_auto_addon.zip` from this repository. Do not unzip it.
2. In Blender: **Edit > Preferences > Add-ons**, open the small arrow menu at the top right, choose **Install from Disk…** and pick the zip. (Blender 3.6 to 4.1: use the **Install…** button.)
3. Tick the add-on to enable it.

## Use

1. **File > Import > Photo to Camera**, or the add-on tab in the 3D View sidebar (press `N`).
2. Choose a photo. Optional settings: camera height, fallback focal length, use EXIF, remove default objects.
3. The viewport switches to the camera view. You get:
   - a camera with matching focal length and rotation, with the photo as its background image
   - a 20 m wire grid on the floor plane the photo implies
   - axes at the world origin (X red, Y green, Z up)
   - the render resolution set to the photo's size
4. Model on top of the photo. Everything lines up in the camera view.

### Headless

```
blender -b -P run_headless.py -- photo.jpg out.blend [camera_height_m]
```

Writes a .blend and prints the confidence. Exit code 2 means detection failed; the .blend still holds a camera ready for manual lines.

## Confidence levels

| Label | Score | Meaning |
|---|---|---|
| High | 70-100 | Many consistent lines in 2-3 directions and a stable fit. Usually good as is. |
| Medium | 50-69 | Plausible, but check the floor grid against the photo. Use Edit Lines if it drifts. |
| Low | 0-49 | Not trustworthy. The line editor opens automatically. |

The score combines how much of the detected line length is explained, the fit error, how many directions are supported, how stable the result is when the lines are resampled, and whether the focal length is plausible (and agrees with EXIF when present).

## Edit Lines (manual fallback)

Press **Edit Lines** in the panel. It opens by itself when detection fails or the result is Low.

- Red lines are one horizontal direction, green the other, blue vertical. Same colour means parallel in the real world.
- Drag line ends onto edges in the photo that run in that direction. The camera updates live.
- Two axes are enough. `Z` toggles the blue axis, `F` locks the current focal length, `R` resets, `Enter` accepts, `Esc` cancels.
- You can still zoom and pan the viewport as usual.

## Tips for good results

- Best: photos with clear straight edges in two or more directions (rooms, corridors, building corners, streets).
- Use an uncropped photo. Cropping breaks the assumption that the image centre is the optical centre.
- Correct strong lens distortion (phone ultra-wide, fisheye) first.
- Straight-on views (a corridor seen head-on, a flat facade) have only one vanishing point, so the focal length cannot be measured. fspy_auto_addon then uses EXIF or 35 mm and rates the result Medium. If you know the real focal length, type it into the panel and the rotation is re-solved.

## Limitations

Please read these before relying on it.

- **Tested Blender version:** 5.3 only, run headless. The add-on declares support for 3.6 and newer, but 3.6 to 4.x have not been run.
- **The interactive line editor has not been clicked through in a real Blender window.** Its logic is tested with simulated mouse and keyboard events, and the drawing code has not been seen on screen yet.
- Assumes the principal point is at the image centre, square pixels, no lens distortion, and a scene made mostly of perpendicular straight edges.
- Straight-on photos: focal length is a guess unless EXIF is present, and the pitch error can reach several degrees (up to about 8 degrees in a test with an 18 mm lens against a 35 mm guess).
- There is no scale in a photo. The camera sits at the height you set (default 1.6 m); scale the scene later against a known size.
- Cluttered natural scenes, vaults and curved architecture return an error or Low confidence rather than a guess.
- Not tested: fisheye and strongly distorted lenses, cropped photos, very noisy photos.
- On 25 real photos there is no ground truth. "Looks right" was judged by eye: 14 rated High, 9 Medium, 2 failed with a clear message.

## Credits

Inspired by [fSpy](https://fspy.io) by Per Gantelius and contributors. Not affiliated (see the note at the top). The detection approach draws on published vanishing-point and Manhattan-frame work.




