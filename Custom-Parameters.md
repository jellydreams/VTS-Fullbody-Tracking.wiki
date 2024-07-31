

The VTS Fullbody Tracking plugin allows you to control 23 body parts.

![](https://github.com/jellydreams/VTS-Fullbody-Tracking/blob/master/readme_img/list_bodyparts.png)

This plugin will create 92 new parameters in Vtube Studio, for each body part a parameter `_X`, `_Y`, `_Z` and `_VISIBILITY` will be available.

## Inputs Values

- **X**: Controls the left-to-right position.
- **Y**: Controls the top-to-bottom position.
- **Z**: Controls the backward-to-forward position.
- **VISIBILITY**: Controls the visibility, from visible to hidden (occluded by another body part).

| X: left-to-right position | Y: top-to-bottom position | Z: backward-to-forward position |
| --- | --- | --- |
| ![parameter_x](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/47b718da-f9b6-4406-b8a4-f700d65033e0) | ![parameter_y](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/ebf8b406-2c69-47ff-ac1f-0706e96a7791) | ![parameter_z](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/612bd725-9a4f-49f9-8ee3-a740d3c070c4) |

Each body part uses another body part as its center.

- When the value is 0.0, it aligns with the center.
- Values between 0 and -10: positions below or to the right of the center.
- Values between 0 and 10: positions above or to the left of the center.

## List of Parameters

| Bodypart           | Vtube Studio Parameters                                                                      | Bodypart center       |
|--------------------|----------------------------------------------------------------------------------------------|-----------------------|
| **Clavicles**      | `CLAVICLES_X` `CLAVICLES_Y` `CLAVICLES_Z` `CLAVICLES_VISIBILITY`                             | Left Hip              |
| **Left Shoulder**  | `LEFT_SHOULDER_X` `LEFT_SHOULDER_Y` `LEFT_SHOULDER_Z` `LEFT_SHOULDER_VISIBILITY`             | Right Shoulder        |
| **Right Shoulder** | `RIGHT_SHOULDER_X` `RIGHT_SHOULDER_Y` `RIGHT_SHOULDER_Z` `RIGHT_SHOULDER_VISIBILITY`         | Left Shoulder         |
| **Left Elbow**     | `LEFT_ELBOW_X` `LEFT_ELBOW_Y` `LEFT_ELBOW_Z` `LEFT_ELBOW_VISIBILITY`                         | Left Shoulder         |
| **Right Elbow**    | `RIGHT_ELBOW_X` `RIGHT_ELBOW_Y` `RIGHT_ELBOW_Z` `RIGHT_ELBOW_VISIBILITY`                     | Right Shoulder        |
| **Left Wrist**     | `LEFT_WRIST_X` `LEFT_WRIST_Y` `LEFT_WRIST_Z` `LEFT_WRIST_VISIBILITY`                         | Left Elbow            |
| **Right Wrist**    | `RIGHT_WRIST_X` `RIGHT_WRIST_Y` `RIGHT_WRIST_Z` `RIGHT_WRIST_VISIBILITY`                     | Right Elbow           |
| **Left Pinky**     | `LEFT_PINKY_X` `LEFT_PINKY_Y` `LEFT_PINKY_Z` `LEFT_PINKY_VISIBILITY`                         | Left Wrist            |
| **Right Pinky**    | `RIGHT_PINKY_X` `RIGHT_PINKY_Y` `RIGHT_PINKY_Z` `RIGHT_PINKY_VISIBILITY`                     | Right Wrist           |
| **Left Index**     | `LEFT_INDEX_X` `LEFT_INDEX_Y` `LEFT_INDEX_Z` `LEFT_INDEX_VISIBILITY`                         | Left Wrist            |
| **Right Index**    | `RIGHT_INDEX_X` `RIGHT_INDEX_Y` `RIGHT_INDEX_Z` `RIGHT_INDEX_VISIBILITY`                     | Right Wrist           |
| **Left Thumb**     | `LEFT_THUMB_X` `LEFT_THUMB_Y` `LEFT_THUMB_Z` `LEFT_THUMB_VISIBILITY`                         | Left Wrist            |
| **Right Thumb**    | `RIGHT_THUMB_X` `RIGHT_THUMB_Y` `RIGHT_THUMB_Z` `RIGHT_THUMB_VISIBILITY`                     | Right Wrist           |
| **Hips Rotation**  | `HIPS_ROTATION_X` `HIPS_ROTATION_Y` `HIPS_ROTATION_Z` `HIPS_ROTATION_VISIBILITY`             | Right Hip             |
| **Hips Position**  | `HIPS_POSITION_X` `HIPS_POSITION_Y` `HIPS_POSITION_Z` `HIPS_POSITION_VISIBILITY`             | Body Center           |
| **Left Knee**      | `LEFT_KNEE_X` `LEFT_KNEE_Y` `LEFT_KNEE_Z` `LEFT_KNEE_VISIBILITY`                             | Left Hip              |
| **Right Knee**     | `RIGHT_KNEE_X` `RIGHT_KNEE_Y` `RIGHT_KNEE_Z` `RIGHT_KNEE_VISIBILITY`                         | Right Hip             |
| **Left Ankle**     | `LEFT_ANKLE_X` `LEFT_ANKLE_Y` `LEFT_ANKLE_Z` `LEFT_ANKLE_VISIBILITY`                         | Left Knee             |
| **Right Ankle**    | `RIGHT_ANKLE_X` `RIGHT_ANKLE_Y` `RIGHT_ANKLE_Z` `RIGHT_ANKLE_VISIBILITY`                     | Right Knee            |
| **Left Heel**      | `LEFT_HEEL_X` `LEFT_HEEL_Y` `LEFT_HEEL_Z` `LEFT_HEEL_VISIBILITY`                             | Left Ankle            |
| **Right Heel**     | `RIGHT_HEEL_X` `RIGHT_HEEL_Y` `RIGHT_HEEL_Z` `RIGHT_HEEL_VISIBILITY`                         | Right Ankle           |
| **Left Foot**      | `LEFT_FOOT_INDEX_X` `LEFT_FOOT_INDEX_Y` `LEFT_FOOT_INDEX_Z` `LEFT_FOOT_INDEX_VISIBILITY`     | Left Heel             |
| **Right Foot**     | `RIGHT_FOOT_INDEX_X` `RIGHT_FOOT_INDEX_Y` `RIGHT_FOOT_INDEX_Z` `RIGHT_FOOT_INDEX_VISIBILITY` | Right Foot            |
| **Body**           | `BODY_X` `BODY_Y` `BODY_Z` `BODY_VISIBILITY`                                                 | Hip coordinates in the image |

Exemple Left wrist where the elbow is the center.

![parameter_wrist](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/daface8b-0d9d-4374-bd2d-51f46c2e6fec)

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

### Body

Use these positions to configure Hips Position

| Body X minimum | Body X maximum | Body Y minimum | Body Y maximum |
| ------ | ------ | ------ | ------ |
| ![Body X minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/78c46de2-c93e-41e1-9f1a-143796e51267) | ![Body X maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/eabb3205-56b8-4ae6-bc0e-5141228fe445) | ![Body y minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/022179c8-0933-4466-9edf-41abddbf64d3) | ![Body y maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/971fdf18-2be6-40c1-8121-390c77825f10)

### Hips

Use these positions to configure Hips Rotation

| Hips Rotation X minimum | Hips Rotation X maximum | Hips Rotation Y minimum | Hips Rotation Y maximum |
| ------ | ------ | ------ | ------ |
| | | ![Hips Rotation X minimum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/4526ee3a-601b-4e5b-a2a8-a9b61eff45f7) | ![Hips Rotation X maximum](https://github.com/jellydreams/VTS-Fullbody-Tracking/assets/151779294/6a2ad8ab-dd50-45db-972c-e08cc1567c42) |





