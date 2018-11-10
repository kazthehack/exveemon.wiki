## Exveemon Setup: 
1. Extract the zip file to a local location
2. Execute Exveemon.exe
3. If windows prompts you for permissions. Click Allow Access
![](https://user-images.githubusercontent.com/36194850/48299096-2bf5ed00-e503-11e8-8cbf-052b6add8605.PNG)
4. Exveemon should initialize and display you the following screen: 
![01](https://user-images.githubusercontent.com/36194850/48301427-2d3a1080-e529-11e8-9390-5fe891400db9.png)
5. Generate a Root Certificate for Exveemon by clicking "Generate Certificate". (This would allow for exveemon to listen to DigimonLinkz's HTTPS traffic). The button will turn green once the certificate has been created. 
![02](https://user-images.githubusercontent.com/36194850/48301428-2d3a1080-e529-11e8-9869-491f06ddef68.png)
6. Press the "Capture DigimonLinkz(JP)" button to start capturing packets
![03](https://user-images.githubusercontent.com/36194850/48301429-2dd2a700-e529-11e8-8a7e-9b697670c40e.png)
7. Download the Root Certificate of Exveemon into the device/emulator by accessing the certificate url displayed in exveemon. (For me it is http://192.168.0.105:2114/fetchCrtFile) 
![04](https://user-images.githubusercontent.com/36194850/48301430-2dd2a700-e529-11e8-8a36-2e9157656b2a.png)
8. Once the download is complete, your device/emulator would now prompt istallation of the certificate. 

![05](https://user-images.githubusercontent.com/36194850/48301431-2e6b3d80-e529-11e8-801b-baeca5182152.png)

Once installed, You are done! You can now continue using Exveemon. You only need to generate and install the certificate ONCE.


## Mobile/Simulator Setup: 
1. Enable wifi/network of the device. 
2. Connect to the same network of desktop pc. (same router/wifi) 
3. Exveemon should display the IP Address and the port you need to set in your phone/emulator

Exveemon:

![03](https://user-images.githubusercontent.com/36194850/48301429-2dd2a700-e529-11e8-8a7e-9b697670c40e.png)

Mobile/Emulator Proxy Settings:
 
![07](https://user-images.githubusercontent.com/36194850/48301131-a2a2e280-e523-11e8-885b-bc0d00c58fe3.png)

In my case: 
My PC's IP address is: 192.168.0.105
(Disable mobile data if enabled, to ensure packets passes the proxy server) 

# Executing the tool: 
1. While the proxy server is waiting for packets state. Try to visit www.google.com in your mobile/emulator's browser if the URL (https://www.google.com/) would show up in exveemon, this would mean that the proxy has been setup correctly.
2. Tap the start of the game, it should start downloading your user information and the proxy server would be able to catch the information:
![07](https://user-images.githubusercontent.com/36194850/48301433-2f03d400-e529-11e8-958a-9dcc7b551c3e.png)
3. Once done, save your monster details if you wish to load it at a different time. 
4. You can now view your monster information by clicking the navigation bar on the left side of the screen
![08](https://user-images.githubusercontent.com/36194850/48301434-2f03d400-e529-11e8-8213-2fddd64f9fbf.png)

Notes:
Do not use exveemon during gameplay, as the game sends fragments your monster list. These fragments would overwrite what the exveemon initially captured.

## Appendix: 
How to obtain your IP address:
1. open CMD (ctrl +r, type cmd and press enter) 
![](https://user-images.githubusercontent.com/36194850/45989671-36713a00-c0af-11e8-871f-d681ba47bb27.PNG)
2. execute "ipconfig" 
![](https://user-images.githubusercontent.com/36194850/45989670-35d8a380-c0af-11e8-9027-bf57d33125cb.PNG)




