### 1. Find the IP, username and password for your camera
> Note this is different from your eWeLink username and password.

This information can be found from the eWeLink application by going to the camera → Device Settings → More Settings → RTSP.

![RTSP Page Screenshot](https://user-images.githubusercontent.com/43026681/92367762-c10da100-f0ee-11ea-92a2-b3752908c303.PNG)

The username and password needed are referred to as "RTSP account" and "RTSP password" in the above screenshot. The password can be changed from this screen if you choose to do so.
> It is recommended to setup your camera with a static IP from your router.

### 2. Install `homebridge-camera-ffmpeg`
Since `homebridge-ewelink` does not natively support the camera (no need to reinvent the wheel), `homebridge-camera-ffmpeg` is required for camera streaming.

To install, please see the [homebridge-camera-ffmpeg readme](https://github.com/Sunoo/homebridge-camera-ffmpeg#readme).

### 3. Configure `homebridge-camera-ffmpeg` for your camera