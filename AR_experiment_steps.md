# Two-Marker AR Distance Experiment

## Overview

This walkthrough explains how to run the `two_marker_experiment.html` demo that tracks two AR.js markers, draws a line between them, shows their separation distance, and animates a small sphere when they move close together.

## What You Need

1. A laptop with a webcam (built-in or USB).
2. A modern browser with WebXR/WebGL enabled (Chrome or Firefox work well).
3. Printed AR.js markers:
   - Hiro marker (included as `Hiro_marker_ARjs.png` in this folder or download from https://raw.githubusercontent.com/AR-js-org/AR.js/master/three.js/data/patt.hiro).
   - Kanji marker (download from https://raw.githubusercontent.com/AR-js-org/AR.js/master/three.js/data/patt.kanji.png).
4. Decent lighting and a flat surface for the markers.

## Prepare the Markers

1. Print both images on plain paper. Color is not required.
2. Cut around each marker so only the black border remains.
3. Mount the prints on stiff paper or cardboard if you want them to stay flat.
4. Label them (Hiro, Kanji) to avoid mixing them up during the experiment.

## Run the Demo

1. Open the project folder.
2. Double-click `two_marker_experiment.html` to open it in your browser.
3. When prompted, allow the browser to use the webcam.
4. Position the webcam so the working area is fully visible.

## Try It on a Phone

1. **Host the page locally.**  
   In the project folder, run a simple web server so your phone can reach the files.  
   - macOS / Linux terminal: `python3 -m http.server 8000`  
   - Windows PowerShell: `python -m http.server 8000`
2. **Find your laptop’s IP address.**
   - macOS: `ifconfig | grep "inet "` and note the Wi-Fi (`en0`) address (example: `192.168.1.42`).
   - Windows: open Command Prompt and run `ipconfig`. Under “Wireless LAN adapter Wi-Fi” copy the `IPv4 Address` line.
3. **Connect from the phone.**
   - Make sure the phone is on the same Wi-Fi network.
   - Open a mobile browser and navigate to `http://<laptop-ip>:8000/two_marker_experiment.html`. Replace `<laptop-ip>` with the value from step 2.
   - When prompted, grant camera access. Use the rear camera if your browser offers the option.
4. **Position the setup.**
   - Place both markers in front of the phone camera with enough room to see them simultaneously.
   - Adjust angle and lighting until the HUD shows both markers as “visible,” the connector line appears, and the sphere animation triggers when you bring them closer than 1.50 m.

**Troubleshooting on mobile**
- If the page fails to load, confirm both devices are on the same Wi-Fi and disable VPN/firewall rules that block port 8000.
- Some Android browsers need “Add to Home Screen” to go full screen and access the camera; try Chrome if another browser struggles.
- Refresh the page after re-enabling camera permissions or changing network settings.

## Try the Experiment

1. Place the Hiro and Kanji markers in view of the camera, roughly at the same height.
2. Observe the HUD in the top-left corner:
   - Each marker's visibility is updated in real time.
   - The distance readout shows `--` until both markers are detected.
3. Once both markers are visible:
   - A turquoise line connects them.
   - A floating label displays `Distance: X.XX m`, positioned midway between the markers.
4. Move the markers closer together. When the distance drops below **1.50 m**:
   - A yellow sphere appears and animates back and forth along the line.
5. Move the markers apart or hide one marker to confirm the line, label, and sphere disappear.

## Observations to Capture

- How smoothly the line follows marker movement.
- How quickly the distance text updates when you move the markers.
- Whether the sphere animation feels responsive as you cross the 1.50 m threshold.
- Any jitter or alignment issues when markers are tilted or partially occluded.

## Troubleshooting Tips

- If nothing appears, refresh the page and confirm webcam access is granted.
- Ensure the markers fill a reasonable portion of the camera view—move them closer if tracking cuts out.
- Avoid glare or reflections on the marker surface; matte finishes work best.
- If the text label is hard to read, try adjusting marker height so the line sits near the camera center.

## Ideas for Further Experiments

- Change the `threshold` value inside the script to see how the behavior changes.
- Replace the cube visuals with your own 3D models (e.g., `gltf-model` assets).
- Log distance data in the console to analyze motion over time.
- Add audio or visual effects when the markers intersect or cross the threshold repeatedly.


