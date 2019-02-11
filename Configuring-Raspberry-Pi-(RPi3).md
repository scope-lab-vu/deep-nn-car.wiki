# Configuring RPi3 for DeepNNCar

The following section may be skipped if the RPi3's SD card has already been configured to support the functionalities of DeepNNCar. However, for a new setup of RPi3, the following steps will have to be followed and it will require a mouse, computer, and a monitor.

***Installing Raspbian OS***
An instance of Raspbian must be downloaded and installed on the SD card. There are several interfaces available online. An image of the Raspbian Stretch Desktop is recommended. Follow the installation guide at  
https://www.raspberrypi.org/documentation/installation/installing-images/README.md

The initial boot will require the default username and password. To protect against attacks, it is highly advised to change the password. Follow the steps at https://www.raspberrypi.org/documentation/linux/usage/users.md  to properly sign in and change the password.

***Connecting to WPA-Enterprise***
There are two ways of connecting to the WiFi, (1) The Raspbian desktop version has a desktop option to connect to the WiFi, (2) However, if you do not have the desktop version or you do not have a monitor, then open **wpa_supplicant.conf** (/etc/wpa_supplicant/)} with admin privileges (sudo).
Then paste the following text with appropriate changes to the identity and password fields.
    
Network = {
    	ssid="University Wifi"\
    	proto=RSN\
    	key_mgmt=WPA-EAP\
    	pairwise=CCMP\
    	auth_alg=OPEN\
    	eap=PEAP\
    	identity="username"\
    	password="password"\
    	phase1="peaplabel=0"\
    	phase2="auth=MSCHAPV2"\
    	priority=1
    } 

Follow any one of the above steps to configure the WiFi on RPi3. 

***Enabling SSH***
Enabling SSH will give the user terminal access to the RPi3 from a remote desktop, and it will allow the user to run scripts on the RPi3. Follow the guide at https://www.raspberrypi.org/documentation/remote-access/ssh/ to enable SSH on RPi3. To SSH into RPi3, you will have to know the IP address of the device. This can be found by connecting RPi3 to a monitor and then typing the command **ifconfig** in a terminal which will return the IP address of the RPi3. Kindly make a note of the IP address of RPi3 as we require it to set up our server-client communication.
