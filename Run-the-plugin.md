## Requirements
- OS: Window
- Software: VTube Studio
- Device: Camera

## Run the plugin

1. Download the executable from the [releases page](https://github.com/jellydreams/VTS-Fullbody-Tracking/releases)
1. Connect a camera
1. Open VTube Studio
2. Double-click on the executable file `VTS_Fullbody_Tracking.exe` to launch the plugin
3. A small settings window will appear. Select your camera. (API Port Should be the same as in Vtube Studio)
3. Click on the 'Start Tracking' button
4. Allow the plugin in VTube Studio
5. A window displaying a preview of pose tracking will appear
6. In your model's parameter settings, you can now choose body parts X, Y, Z coordinates, and visibility as inputs

If you dont know how plugin work in VTube Studio, you can find more infos in the official documentation: 
[Vtube Studio Documentation - How to use Plugin](https://github.com/DenchiSoft/VTubeStudio/wiki/Plugins#how-to-use-plugins)

In most cases, you cannot use one camera simultaneously with two software. You can try the following solutions:
- Configure a virtual camera.
- Use two cameras.
- Use plugin tracking for hands and face (limited functionality).

**note**: The executable may be flagged by antivirus software; It's a false positive. The executable is built with the PyInstaller library, and this issue is common with this library. 
If you prefer not to execute the .exe file, you can run the Python code from GitHub using the [instructions for developpers](https://github.com/jellydreams/VTS-Fullbody-Tracking?tab=readme-ov-file#development)

## Stop the Plugin

Press `q` or `ESC` in the Tracking Preview window to stop the plugin.

## Options Preview
- **Peview Camera**: Displays the image captured by the camera
- **Annotated Values**: Shows the X, Y, Z values for each body part

| default                                                  | Preview Camera                                                       | 
|----------------------------------------------------------|----------------------------------------------------------------------|
| ![exemple_preview.png](https://github.com/jellydreams/VTS-Fullbody-Tracking/blob/master/readme_img/exemple_preview.png) | ![exemple_camera_preview.png](https://github.com/jellydreams/VTS-Fullbody-Tracking/blob/master/readme_img/exemple_camera_preview.png) | 

**note**: You need to reload the plugin to switch settings.
