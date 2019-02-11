# Configuring RPi3 (server) for DeepNNCar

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

Enabling SSH will give the user terminal access to the RPi3 from a remote desktop, and it will allow the user to run scripts on the RPi3. Follow the guide at https://www.raspberrypi.org/documentation/remote-access/ssh/ to enable SSH on RPi3. To SSH into RPi3, you will have to know the IP address of the device. This can be found by connecting RPi3 to a monitor and then typing the command **ifconfig** in a terminal which will return the IP address of the RPi3. Kindly make a note of the IP address of RPi3 as we require it to set up our server-client communication. Use the following installation command to ssh into the RPi3.

```
sudo ssh username@IP
```
It is recommended to use ubuntu xenial 16.04/ 18.04 for the remote desktop using ssh to connect to RPi3, however, you could also use putty on windows to connect to the RPi3. 

Now type in the above command in a remote desktop terminal using the appropriate username and IP address of the RPi3. By default, **username** is "pi". You should then be prompted to enter the password for the "pi" login. By default, this **password** is "raspberry"; however, for security reasons this password should be changed.

Instructions for other software installation can be found at [DeepNNCar Home](https://github.com/scope-lab-vu/deep-nn-car/wiki)

# Installations on the client

***Installing Ubuntu on Virtual Machine***

We require the client to have a windows installation with Virtual Machine (VM) running Ubuntu 18.04. To get the Virtual machine setup, first, download the VM from the link https://www.virtualbox.org/.

After downloading the VM, you need to download an image of Ubuntu 18.04 from the Ubuntu website using the following link https://www.ubuntu.com/download/desktop. Once you have the image downloaded, then you can follow the instructions in the link http://www.psychocats.net/ubuntu/virtualbox to setup the Ubuntu virtual environment required for the experiments.

***Installing other software packages***

Tensorflow, Keras, ZMQ and OpenCV packages have to be installed on the client. Tensorflow and keras are required for training and validating the CNN, OpenCV for pre-processing the images before training, ZMQ for communicating with the server (RPi3). It is also important to have the same versions of these libraries on both the server and the client.

***Starting DeepNNCar***

Once the proper peripheral devices are connected and the wiring is correct, connect the battery to the ESC XL5 via the high current wires. Then connect the RPi3 to its power supply. Within a few seconds, you should see a flashing GREEN light, indicating the RPi3 is booting. Then hold the button on the ESC XL5 for a few seconds until a flashing GREEN light appears. The TQ Top Qualifier Receiver should also display a solid RED light. 

After checking the hardware configuration and if you have followed the software installations as discussed above, then you are successfully ready to use DeepNNCar!


