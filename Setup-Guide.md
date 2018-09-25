## Game Setup:
1. Execute the application in your simulator/mobile

**!!IMPORTANT!!**

**It is important for your game to initialize to the title screen before using the tool.**

**(The tool cannot handle the content downloading at the start of the screen, you will receive data error if you do the proxy first)**
![](https://user-images.githubusercontent.com/36194850/45989666-35400d00-c0af-11e8-9323-ce123d590ed1.PNG)

## Exveemon Setup: 
1. Extract the folder into a local location. 
2. Execute Exveemon.exe
3. If windows prompt you for permissions. Please accept. the tool launches a proxy server to listen to the game packets. 
4. Exveemon should initialize and display you the following screen: 

![](https://user-images.githubusercontent.com/36194850/45989661-34a77680-c0af-11e8-892b-f3ffd207f68b.PNG)
5. Press the "Capture user information" button to start the proxy server. 

![](https://user-images.githubusercontent.com/36194850/45989662-35400d00-c0af-11e8-9d92-95919b35e314.PNG)

## Mobile/Simulator Setup: 
1. Enable wifi/network of the device. 
2. Connect to the same network of desktop pc. (same router/wifi) 
3. Using the desktop PC's IP address (see appendix if you don't know how) as server and 2113 as port 

![](https://user-images.githubusercontent.com/36194850/45989667-35d8a380-c0af-11e8-9d6d-652307119ee2.PNG)

In my case: 
My PC's IP address is: 192.168.0.135
(Disable mobile data if enabled, to ensure packets passes the proxy server) 

# Executing the tool: 
1. While the proxy server is waiting for packets state. 
2. Tap the start of the game, it should start downloading your user information and the proxy server would be able to catch the information:
![](https://user-images.githubusercontent.com/36194850/45989668-35d8a380-c0af-11e8-81ae-32b3f74a9b06.png)
3. Once done, save your monster details if you wish to load it at a different time. 
4. You can now view your monster information by clicking the navigation bar on the left side of the screen

![](https://user-images.githubusercontent.com/36194850/45989665-35400d00-c0af-11e8-8053-3e8d10a80768.PNG)

**!!IMPORTANT!!!**
After capturing, turn-off the proxy in your mobile/simulator. I haven't tested if the game would run smoothly if the proxy is still enabled. (The proxy is not optimized for massive amounts of packets received) 


## Appendix: 
How to obtain your IP address:
1. open CMD (ctrl +r, type cmd and press enter) 
![](https://user-images.githubusercontent.com/36194850/45989671-36713a00-c0af-11e8-871f-d681ba47bb27.PNG)
2. execute "ipconfig" 
![](https://user-images.githubusercontent.com/36194850/45989670-35d8a380-c0af-11e8-9027-bf57d33125cb.PNG)




