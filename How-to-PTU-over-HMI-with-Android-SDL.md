**NOTE:** It is assumed that the previous steps were completed successfully:
> SDL core is builded and runing on the android emulator

> also sdl core from android emulator able to communicate with the hmi runnig on host machine.


_Yana: Suggest to remove this section_

## **Run SDL Core**

_Yana: suggest to add explanation how to build Core with EXTERNAL_PROPRIETARY_MODE (+ add screenshot with changes in gradle or cmake)_

_Yana: also this step may be needed: Make updates in sdl_preloaded_pt:_
_in file `sdl_preloaded_pt.json` in `endpoints` section put appropriate local IP-address (not 'localhost') instead of predefined `x.x.x.x` for `0x07` service (e.g. `192.168.1.129`)_


First of all we need to build SDL core for Android with EXTERNAL_PROPRIETARY_MODE
Yana: To do this we need 2 changes: `"-DEXTENDED_POLICY=EXTERNAL_PROPRIETARY"` in gradle (+ add screenshot) + `set (EXTENDED_POLICY "EXTERNAL_PROPRIETARY" CACHE STRING "Policy mode (PROPRIETARY, HTTP or EXTERNAL_PROPRIETARY)")` in sdl_core/app/src/main/cpp/CmakeLists.txt, line 62 (+ add screenshot)

And then run it on Android Emulator as mentioned [here](https://github.com/CustomSDL/sdl_core/wiki/How-to-run-SDL-on-Android-emulator)

From directory with Andoid platform tools (...Android/Sdk/platform-tools) open terminal and run the following commands: 
> `./adb root` 

_Yana: suggest to explain this step (why we need root)_

> `./adb forward tcp:8087 tcp:8087`



## **Run HMI in insecure mode:**
_Yana: suggest to go to sdl_hmi folder and run the next command from this folder:_

_chromium --disable-web-security --user-data-dir=/tmp index.html_

From terminal run following command, but change path to you hmi index.html file

chromium --disable-web-security --user-data-dir=/tmp file://< **path to you /sdl_hmi/index.html file** >

for example in my case it : 
> `chromium --disable-web-security --user-data-dir=/tmp file:///home/vadym/work/sdl_lux/sdl_hmi/index.html`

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
_Yana: just suggestion: "sudo apt-get install nodejs" + "npm config set registry http://registry.npmjs.org/" ???_ 
* sudo apt-get install nodejs-legacy
* sudo apt-get install npm

**Setup Policy server**:
* Clone `https://github.com/smartdevicelink/sdl_server` repository
* Switch to `1.0.0` tag version
_Yana: I need to add sudo here (like "sudo npm install")_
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