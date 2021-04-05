### Preconditions
__Note__: now Android SDL supports x86_64 architecture, so make sure that you choose compatible Android emulator. Good choice may be Pixel C API 28 x86_64.
You also need to increase size of internal storage of this emulator up to 2 GB.
To do this open AVD Manager, choose `Edit this AVD` near device of interest:

![avd_menu](images/avd.png)

Then press `Show Advanced Settings` button:

![advanced_settings](images/avd_settings1.png)

In opened window scroll to "Memory and Storage" section and change size of internal storage:

![memory_and_storage](images/avd_settings2.png)

### How to run SDL on emulator

1. Once you have built full SDL bundle, click `Run` in Android Studio. This will upload your bundle to your emulator and start the application.

2. Once application is opened, you will see two paths shown in the main activity, Cache and External:

![main_activity](images/main_activity.png)

3. Cache folder stores temporary application data and there is no need to copy there anything. The main thing here is the external path.
In Android Studio, open Device File Explorer and navigate to external path folder (in this case - data/user/0/org.luxoft_sdl_core/files).

4. Right click on the `Files` folder and select `Upload`.
Upload from your host machine the following files:

`sdl_core/app/.cxx/cmake/debug/x86_64/src/appMain/androidSmartDeviceLink.ini`

`sdl_core/app/.cxx/cmake/debug/x86_64/src/appMain/audio.8bit.wav`

`sdl_core/app/.cxx/cmake/debug/x86_64/src/appMain/hmi_capabilities.json`

`sdl_core/app/.cxx/cmake/debug/x86_64/src/appMain/log4cxx.properties`

`sdl_core/app/.cxx/cmake/debug/x86_64/src/appMain/policy.ini`

`sdl_core/app/.cxx/cmake/debug/x86_64/src/appMain/sdl_preloaded_pt.json`

`sdl_core/app/.cxx/cmake/debug/x86_64/src/appMain/*.so`


5. After previous step you should see following files in external path folder:

![external_path_folder](images/external_path_folder.png)

6. Once all files uploaded, switch back to your emulator and click `Start SDL`

After this return to Android Studio and open `Run` or `Logcat` view at the bottom of the screen.

You should see SDL logs output after that:

![run_log](images/run_log.png)

