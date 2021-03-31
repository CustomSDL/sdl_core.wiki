**Note**: Emulator should already be started at this point. HMI should be started and connected according to [guide](https://github.com/CustomSDL/sdl_core/wiki/How-to-connect-HMI-from-host-machine-to-Android-SDL) at this step.

1. First of all, locate ADB tool which is by default in your SDK folder:

Android/Sdk/platform-tools

2. Run the following command from terminal:

./adb forward tcp:2020 tcp:2020

This will redirect TCP port 2020 from your host machine to 2020 port of your emulated device.

3. Open your WebHMI, go to apps menu and click App Store. Click on `Hello WebEngine` app in the list:

4. Set `"enabled"` property to `true`:

5. Return to app list menu, click on `Hello WebEngine` app which should be highlighted with yellow font on the menu:

6. In the popup window, just click Activate App:

7. Application should be launched at this point:
