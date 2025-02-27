# How Configure Model in Vtube Studio

## Configure Input and Output Parameters
In the Model Parameter Settings panel, you need to set up which Live2D Model Parameters will be controlled by the Custom Parameter Tracking of the plugin.

- **Input**: The tracking parameter that will control the parameter of your Live2D model.
- **Ouput**: The Live2D model parameter that will be controlled.

![configuration-input-parameter](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/194a69b4-e3d6-4ccd-a024-9d38297d229f)

See Vtube Studio Documentation: [VTS-Model-Setting](https://github.com/DenchiSoft/VTubeStudio/wiki/VTS-Model-Settings#vts-parameter-setup)

**Note**: Parameters with physics cannot be controlled due to [priority system](https://github.com/DenchiSoft/VTubeStudio/wiki/Interaction-between-Animations%2C-Tracking%2C-Physics%2C-etc.)

## Configure Min/Max Input

## Additional Information
- The inputs are set to their maximum and minimum values; you will need to adjust the input parameters with your tracking.
- Red output parameters indicate that the parameter does not exist in the model. You can replace the output with a parameter that exists in your model or remove the configuration if it is not needed.

![configuration-parameter](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/b23b17eb-6291-4112-8ebc-98a34272cb79)