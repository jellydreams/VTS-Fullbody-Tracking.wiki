## List of Parameters

The VTS Fullbody Tracking plugin allows you to control 25 body parts.

![](https://github.com/jellydreams/VTS-Fullbody-Tracking/blob/master/readme_img/list_bodyparts.png)

This plugin will create 100 new parameters in Vtube Studio, for each body part a parameter `_X`, `_Y`, `_Z` and `_VISIBILITY` will be available.

|               | Vtube Studio Parameters |
|---------------|-------------------------|
| **Shoulders** | `LEFT_SHOULDER_X` `LEFT_SHOULDER_Y` `LEFT_SHOULDER_Z` `LEFT_SHOULDER_VISIBILITY` `RIGHT_SHOULDER_X` `RIGHT_SHOULDER_Y` `RIGHT_SHOULDER_Z` `RIGHT_SHOULDER_VISIBILITY` |
| **Elbows**    | `LEFT_ELBOW_X` `LEFT_ELBOW_Y` `LEFT_ELBOW_Z` `LEFT_ELBOW_VISIBILITY` `RIGHT_ELBOW_X` `RIGHT_ELBOW_Y` `RIGHT_ELBOW_Z` `RIGHT_ELBOW_VISIBILITY` |
| **Wrists**  | `LEFT_WRIST_X` `LEFT_WRIST_Y` `LEFT_WRIST_Z` `LEFT_WRIST_VISIBILITY` `RIGHT_WRIST_X` `RIGHT_WRIST_Y` `RIGHT_WRIST_Z` `RIGHT_WRIST_VISIBILITY` |
| **Pinkies**    | `LEFT_PINKY_X` `LEFT_PINKY_Y` `LEFT_PINKY_Z` `LEFT_PINKY_VISIBILITY` `RIGHT_PINKY_X` `RIGHT_PINKY_Y` `RIGHT_PINKY_Z` `RIGHT_PINKY_VISIBILITY`  |
| **Indexs**    | `LEFT_INDEX_X` `LEFT_INDEX_Y` `LEFT_INDEX_Z` `LEFT_INDEX_VISIBILITY` `RIGHT_INDEX_X` `RIGHT_INDEX_Y` `RIGHT_INDEX_Z` `RIGHT_INDEX_VISIBILITY` |
| **Thumbs**    | `LEFT_THUMB_X` `LEFT_THUMB_Y` `LEFT_THUMB_Z` `LEFT_THUMB_VISIBILITY` `RIGHT_THUMB_X` `RIGHT_THUMB_Y` `RIGHT_THUMB_Z` `RIGHT_THUMB_VISIBILITY` |
| **Hips**  | `LEFT_HIP_X` `LEFT_HIP_Y` `LEFT_HIP_Z` `LEFT_HIP_VISIBILITY` `RIGHT_HIP_X` `RIGHT_HIP_Y` `RIGHT_HIP_Z` `RIGHT_HIP_VISIBILITY` |
| **Knees**     | `LEFT_KNEE_X` `LEFT_KNEE_Y` `LEFT_KNEE_Z` `LEFT_KNEE_VISIBILITY` `RIGHT_KNEE_X` `RIGHT_KNEE_Y` `RIGHT_KNEE_Z` `RIGHT_KNEE_VISIBILITY`   |
| **Ankles**    | `LEFT_ANKLE_X` `LEFT_ANKLE_Y` `LEFT_ANKLE_Z` `LEFT_ANKLE_VISIBILITY` `RIGHT_ANKLE_X` `RIGHT_ANKLE_Y` `RIGHT_ANKLE_Z` `RIGHT_ANKLE_VISIBILITY` |
| **Heels** | `LEFT_HEEL_X` `LEFT_HEEL_Y` `LEFT_HEEL_Z` `LEFT_HEEL_VISIBILITY` `RIGHT_HEEL_X` `RIGHT_HEEL_Y` `RIGHT_HEEL_Z` `RIGHT_HEEL_VISIBILITY`|
| **Feet** | `LEFT_FOOT_INDEX_X` `LEFT_FOOT_INDEX_Y` `LEFT_FOOT_INDEX_Z` `LEFT_FOOT_INDEX_VISIBILITY` `RIGHT_FOOT_INDEX_X` `RIGHT_FOOT_INDEX_Y` `RIGHT_FOOT_INDEX_Z` `RIGHT_FOOT_INDEX_VISIBILITY` |
| **Nose** | `NOSE_X` `NOSE_Y` `NOSE_Z` `NOSE_VISIBILITY` 
| **Ears** | `LEFT_EAR_X` `LEFT_EAR_Y` `LEFT_EAR_Z` `LEFT_EAR_VISIBILITY` `RIGHT_EAR_X` `RIGHT_EAR_Y` `RIGHT_EAR_Z` `RIGHT_EAR_VISIBILITY`|


## Inputs Values

- **X**: Controls the left-to-right position.
- **Y**: Controls the top-to-bottom position.
- **Z**: Controls the backward-to-forward position.
- **VISIBILITY**: Controls the visibility, from visible to hidden.

| X: left-to-right position | Y: top-to-bottom position | Z: backward-to-forward position |
| --- | --- | --- |
| ![parameter_x](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/47b718da-f9b6-4406-b8a4-f700d65033e0) | ![parameter_y](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/ebf8b406-2c69-47ff-ac1f-0706e96a7791) | ![parameter_z](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/612bd725-9a4f-49f9-8ee3-a740d3c070c4) |

Each body part uses another body part as its center.

- When the value is 0.0, it aligns with the center.
- Values between 0 and -10: positions below or to the right of the center.
- Values between 0 and 10: positions above or to the left of the center.

For wrist: the elbow is the center.

![parameter_wrist](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/daface8b-0d9d-4374-bd2d-51f46c2e6fec)

For Elbow: the Shoulder is the center. <br>
For Shoulder: the Hip is the center. <br>
For Knee: the Hip is the center. <br>
For Ankle: the Knee is the center. <br>
For Heel: the Ankle is the center. <br>
For Foot Index: the Ankle is the center. <br>
For Knuckle: the Wrist is the center.

## Configuration Positions

### Arms

Use these positions to configure elbows, wrists, pinkies, index fingers, and thumbs.

| X minimum | X maximum | Y minimum | Y maximum |
| ------ | ------ | ------ | ------ |
| ![Left Arm X minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/9f29a8d7-64ea-4044-b0fd-7b85a1e681a0) | ![Left Arm X maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/4bb40c5a-ab76-4f80-af68-7315d572c062) | ![Left Arm Y minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/cfcd6510-7534-4371-8320-7a996579b9c3) | ![Left Arm X maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/2b65c6ff-188f-486b-b92d-9add5bff2804)

### Legs

Use these positions to configure knees, ankles, heels, and feet.

| X minimum | X maximum | Y minimum | Y maximum |
| ------ | ------ | ------ | ------ |
| ![left Leg X minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/10e98b43-facd-4326-b1eb-77458371ce63) | ![left Leg X maximmum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/bfaccd03-56d7-4684-9e79-a640724d26a0) | ![left Leg Y minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/beb58468-4e89-4790-8b13-207abbb8f175) | ![left Leg Y maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/a9288b32-1a40-4226-8438-a968e84876c8)

### Hips

Use these positions to configure Right Hip

| Right Hip X minimum | Right Hip X maximum | Right Hip Y minimum | Right Hip Y maximum |
| ------ | ------ | ------ | ------ |
| ![right hip X minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/78c46de2-c93e-41e1-9f1a-143796e51267) | ![right hip X maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/eabb3205-56b8-4ae6-bc0e-5141228fe445) | ![right hip y minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/022179c8-0933-4466-9edf-41abddbf64d3) | ![right hip y maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/971fdf18-2be6-40c1-8121-390c77825f10)


Use these positions to configure Left Hip


| Left Hip X minimum | Left Hip X maximum | Left Hip Y minimum | Left Hip Y maximum |
| ------ | ------ | ------ | ------ |
| | | ![left hip X minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/4526ee3a-601b-4e5b-a2a8-a9b61eff45f7) | ![left hip X maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/6a2ad8ab-dd50-45db-972c-e08cc1567c42) |





