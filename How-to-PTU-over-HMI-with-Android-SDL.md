## **Run SDL Core**

First of all we need to change endpoint in sdl_preloaded_pt file. To do this in file `sdl_core/app/src/main/cpp/src/appMain/sdl_preloaded_pt.json` in `endpoints` section put appropriate local IP-address (not 'localhost') instead of predefined `x.x.x.x` for `0x07` service (e.g. `192.168.1.129`).

Then we need to build SDL core for Android under EXTERNAL_PROPRIETARY policy flow.
To do this we need following changes:
* Add argument "`-DEXTENDED_POLICY=EXTERNAL_PROPRIETARY`" to `sdl_core/app/build.gradle` file:

![gradle_external_flow](images/gradle_external_flow.png)

* Modify line 62 in `sdl_core/app/src/main/cpp/CmakeLists.txt`: `set (EXTENDED_POLICY "EXTERNAL_PROPRIETARY" CACHE STRING "Policy mode (PROPRIETARY, HTTP or EXTERNAL_PROPRIETARY)")`:

![cmake_external_flow](images/cmake_external_flow.png)

After this sync project with gradle files. After successful synchronization in file `app/src/main/cpp/src/appMain/build_config.txt` line "`EXTENDED_POLICY:STRING=PROPRIETARY`" will be replaced with line "`EXTENDED_POLICY:STRING=EXTERNAL_PROPRIETARY`".

And then [build](https://github.com/CustomSDL/sdl_core/wiki/How-to-build-SDL-for-Android) and [run](https://github.com/CustomSDL/sdl_core/wiki/How-to-run-SDL-on-Android-emulator) SDL on Android Emulator as usual.

## **Run HMI in insecure mode:**

**Note**: Emulator should already be started at this point

First of all, locate ADB tool which is by default in your SDK folder:

`Android/Sdk/platform-tools`

Run the following commands from terminal:

`./adb root` (_to allow `adb push` and `adb pull` commands, which are needed to transfer policy data from host machine to emulator_)

`./adb forward tcp:8087 tcp:8087`

This will redirect TCP port 8087 from your host machine to 8087 port of your emulated device.

Then go to `sdl_hmi` folder and run the next command from this folder:

`chromium --disable-web-security --user-data-dir=/tmp index.html`

On a start page switch on `External Policies` check-box and press `OK` button

![](https://raw.githubusercontent.com/wiki/CustomSDL/sdl_core/images/hmi_start_EX.jpg)

## **Run deploy server**

From the folder where your hmi is located open a terminal and run following:

`export PATH="< Directory with Andoid platform tools>/:$PATH"`

in my case it's:

`export PATH="/home/vadym/Android/Sdk/platform-tools/:$PATH"`

and then we need to run deploy server with "android" argument

`./deploy_server.sh android`


## **Run Policy Server**

In short how to build and run SDL Policy Server:

**Setup packages:**

_Yana: I cannot run  sudo apt-get install nodejs-legacy due to error (Package 'nodejs-legacy' has no installation candidate)_
* sudo apt-get install nodejs-legacy
* sudo apt-get install npm

**Setup Policy server**:
* Clone `https://github.com/smartdevicelink/sdl_server` repository
* Switch to `1.0.0` tag version
_Yana: I need to add sudo here (like "sudo npm install")_ or better try `npm install --allow-root` (to double-check)
* Build server by command `npm install`
* In `config/index.js` in line `63` define appropriate local IP-address (e.g. replace `undefined` with "192.168.1.129")
* Run SDL Policy Server by command `npm start`

## **Policy manager**

Run policy manager script ( path to android sdl sources.../sdl_core/app/src/main/cpp/src/appMain/sample_policy_manager.py) with --android argument:
_Yana:  + "pip3 install tornado"_
`python3 sample_policy_manager.py --pack_port 8088 --unpack_port 8089 --add_http_header --encryption --android`

## **Update policy tables**

On HMI 
open menu System Request and set on check-box "PTU using in-vehicle modem"

![](https://raw.githubusercontent.com/wiki/CustomSDL/sdl_core/images/hmi_systemRequest.jpg)

In settings->Policies click on UpdateSDL

![](https://raw.githubusercontent.com/wiki/CustomSDL/sdl_core/images/hmi_updatePT.jpg)

If everything is ok - HMI console should have messages like:
> Message received: {"method": "SavePTUToFileResponse", "params": {"success": true}}

> SettingsController.js:547 PTU: PTU has been saved!

> SettingsController.js:556 PTU: PTU saved successfully

> BasicCommunicationRPC.js:1234 FFW.SDL.OnReceivedPolicyUpdate

> RPCClient.js:323 HMI -> SDL [15:0:15:490]: {"jsonrpc":"2.0","method":"SDL.OnReceivedPolicyUpdate","params":{"policyfile":"/home/vadym/work/sdl_lux/sdl_hmi/IVSU/PTU_202156_15015.json"}}

> RPCSimpleClient.js:100 RPCSimpleClient: Connection is closed

> RPCClient.js:137 SDL -> HMI [15:0:15:579]: {"jsonrpc":"2.0","method":"SDL.OnStatusUpdate","params":{"status":"UP_TO_DATE"}}