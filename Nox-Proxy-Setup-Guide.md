## Game Setup:
1. Execute the application in Nox

**!!IMPORTANT!!**

**It is important for your game to initialize to the title screen before using the tool.**

**(The tool cannot handle the content downloading at the start of the screen, you will receive data error if you do the proxy first)**

![1](https://user-images.githubusercontent.com/36194850/46192286-1b136280-c32d-11e8-8f16-07976a7f3b06.PNG)

## Nox Proxy Setup
1. While the game is running on the background, open the settings application
![1](https://user-images.githubusercontent.com/36194850/46192278-19499f00-c32d-11e8-83b1-46e78dd33d09.PNG)
2. Tap/Click Wifi Settings                                                    
![2](https://user-images.githubusercontent.com/36194850/46192279-19e23580-c32d-11e8-9cc4-7669dfd35961.PNG)
3. Tap/Click and hold WiredSSD until modify network is shown, and select Modify Network
![3](https://user-images.githubusercontent.com/36194850/46192282-19e23580-c32d-11e8-8037-f2c50e2cd160.PNG)
4. Show advanced options and put in the IP address of your PC, and the port 2113 as proxy. Do NOT set any bypass ( *!!IMPORTANT!!* This will redirect packets of the game to Exveemon)
![5](https://user-images.githubusercontent.com/36194850/46192284-19e23580-c32d-11e8-964e-26de65fe3a54.PNG)
5. Disable and Re-enable the wifi. This ensures that the proxy settings are set correctly. (Thanks @fahddzul)

![5 5](https://user-images.githubusercontent.com/36194850/46511753-f23a2280-c882-11e8-8ef8-550762c10ca4.png)


Finally, Go back to the DigimonLinks app and tap the start screen. It should start capturing your user information.
![6](https://user-images.githubusercontent.com/36194850/46192285-1a7acc00-c32d-11e8-9310-eba1ad2d5407.png)

Some Notes: 
* On my first run, the Wifi/Proxy settings didn't really apply/removed immediately. It seems that there is some delay with Nox, in order to check if the proxy is connected or disconnected do the following:

* Exveemon not running (not capturing) AND proxy is NOT set: Google can be accessed in the browser
* Exveemon running and capturing AND proxy is set: Google can be accessed in the browser
* Exveemon running AND proxy is NOT set: Google can be accessed in the browser (ignores Exveemon) 
* Exveemon running AND proxy is set: Google CANNOT be accessed. (Proxy is connected, but exveemon has not yet started capturing information) 