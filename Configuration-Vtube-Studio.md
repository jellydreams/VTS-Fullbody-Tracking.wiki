# How Configure Model in Vtube Studio

## Configure Input and Output Parameters
In the Model Parameter Settings panel, you need to set up which Live2D Model Parameters will be controlled by the Custom Parameter Tracking of the plugin.

- **Input**: The tracking parameter that will control the parameter of your Live2D model.
- **Ouput**: The Live2D model parameter that will be controlled.

![configuration-input-parameter](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/194a69b4-e3d6-4ccd-a024-9d38297d229f)

See Vtube Studio Documentation: [VTS-Model-Setting](https://github.com/DenchiSoft/VTubeStudio/wiki/VTS-Model-Settings#vts-parameter-setup)

**Note**: Parameters with physics cannot be controlled by the plugin due to [physics priority](https://github.com/DenchiSoft/VTubeStudio/wiki/Interaction-between-Animations%2C-Tracking%2C-Physics%2C-etc.)

## Configure Min/Max Input


# Pre-Configuration File

You can download the file `Fullbody_params.vtube.json` which is included with the [release](https://github.com/jellydreams/VTS-Fullbody-Tracking/releases) to pre-configure your model.<br> 
This file contains a list of all input parameters available with the plugin.

![configuration-list-resize](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/8310b3dc-da67-4fdc-93d0-ff435937ecba)

## How to use
- Download the Fullbody_Params.vtube.json file
### Method 1: If you have the Demo Model
- If you downloaded the Demo Model, place the `Fullbody_Params.json` file in the `Fullbody_v1` folder
- Open Vtube Studio. You should see a model named "Fullbody_Params"
### Method 2: If you don't have the [Demo Model](https://ko-fi.com/s/9ef919739b) or want to use it on your own model
- Copy the `Fullbody_Params.json`  file to the folder where your Live2D Model for Vtube Studio is located
- Open the `Fullbody_Params.json`  file (you can open it with notepad)
- In the line "Model" rename the "Fullbody_v1.model3.json" to match the name of your .model3.json file that is in the same folder
- Save the modifications and open Vtube Studio. You should see a model named "Fullbody_Params" using your model

![load_fullbody_configuration](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/024cf5b5-e047-44e6-a076-c63d9288d5e2)

### Copy Setup Method
After you imported configuration for one model in Vtube Studio, you can [copy the setup for your model in Vtube Studio](https://github.com/DenchiSoft/VTubeStudio/wiki/Copy-config-between-models). <br> 
Keep in mind that the "Copy Setup" method will ERASE the current configuration of your model ! 

## Additional Information
- The inputs are set to their maximum and minimum values; you will need to adjust the input parameters with your tracking.
- Red output parameters indicate that the parameter does not exist in the model. You can replace the output with a parameter that exists in your model or remove the configuration if it is not needed.

![configuration-parameter](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/b23b17eb-6291-4112-8ebc-98a34272cb79)