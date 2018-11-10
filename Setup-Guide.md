## Exveemon Setup: 
1. Extract the zip file to a local location
2. Execute Exveemon.exe
3. If windows prompts you for permissions. Click Allow Access
![](https://user-images.githubusercontent.com/36194850/48299096-2bf5ed00-e503-11e8-8cbf-052b6add8605.PNG)
4. Exveemon should initialize and display you the following screen: 
![](https://user-images.githubusercontent.com/36194850/48301059-5f943f80-e522-11e8-94e3-6d976cbee7a8.png)
5. Press the "Capture DigimonLinkz(EN)" button to start capturing packets
![](https://user-images.githubusercontent.com/36194850/48301058-5f943f80-e522-11e8-9405-234da0e11664.png)

## Mobile/Simulator Setup: 
1. Enable wifi/network of the device. 
2. Connect to the same network of desktop pc. (same router/wifi) 
3. Exveemon should display the IP Address and the port you need to set in your phone/emulator

Exveemon:

![](https://user-images.githubusercontent.com/36194850/48301058-5f943f80-e522-11e8-9405-234da0e11664.png)

Mobile/Emulator Proxy Settings:
 
![07](https://user-images.githubusercontent.com/36194850/48301131-a2a2e280-e523-11e8-885b-bc0d00c58fe3.png)

In my case: 
My PC's IP address is: 192.168.0.105
(Disable mobile data if enabled, to ensure packets passes the proxy server) 

# Executing the tool: 
1. While the proxy server is waiting for packets state. Try to visit www.google.com in your mobile/emulator's browser if the URL (https://www.google.com/) would show up in exveemon, this would mean that the proxy has been setup correctly.
2. Tap the start of the game, it should start downloading your user information and the proxy server would be able to catch the information:
![](https://user-images.githubusercontent.com/36194850/45989668-35d8a380-c0af-11e8-81ae-32b3f74a9b06.png)
3. Once done, save your monster details if you wish to load it at a different time. 
![01](https://user-images.githubusercontent.com/36194850/48301060-602cd600-e522-11e8-8b24-cc2acbb02480.png)
4. You can now view your monster information by clicking the navigation bar on the left side of the screen
![02](https://user-images.githubusercontent.com/36194850/48301061-602cd600-e522-11e8-8d6c-e2e0728e7027.png)

Notes:
Do not use exveemon during gameplay, as the game sends fragments your monster list. These fragments would overwrite what the exveemon initially captured.

## Appendix: 
How to obtain your IP address:
1. open CMD (ctrl +r, type cmd and press enter) 
![](https://user-images.githubusercontent.com/36194850/45989671-36713a00-c0af-11e8-871f-d681ba47bb27.PNG)
2. execute "ipconfig" 
![](https://user-images.githubusercontent.com/36194850/45989670-35d8a380-c0af-11e8-9027-bf57d33125cb.PNG)




