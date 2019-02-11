In this section, we discuss some of the common problems that arise while using the DeepNNCar setup. 

# Hardware Issues
It is always advised to look for the hardware wiring onboard. It is also recommended to strictly follow the wiring as shown in the [rewiring section](https://github.com/scope-lab-vu/deep-nn-car/wiki/Components-and-Assembly) and most importantly the ground to the RPi3 has to be correctly connected or it could burn the RPi3.

**1) Issue**: Opto-Coupler is providing unexpected results (or none at all).

**Fix**: Check to ensure that the plastic piece attached to the back right wheel passes untouched through the IR sensor. If the RPi3 is on, the GREEN light on the IR speed sensor should turn off and then back on as the plastic piece occludes the receptor.

**2) Issue**: The car suddenly stops moving even after connecting it to the power supply.

**Fix**: As the battery runs low there is a voltage drop and it will not be able to run the Titan motor and the car remains unmoved even when it is connected to power supply and the correct PWM is applied. This is an indication that the battery has to be charged. At this point, we do not have any mechanism to indicate if the battery is running low.

# Software Issues
Try to perform regular Ubuntu updates and also upgrade packages using the following commands:
```
  sudo apt-get update
  sudo apt-get upgrade
```

**1) Issue**: Error "Address already in use".

**Fix**: This error occurs when a socket connection was not properly closed. To fix this issue, run the following command to find the Process ID (PID) and free the socket being used.
```
  sudo lsof -i TCP:PORT 
```

Replace PORT with the address's port (by default this port will be either 5001 or 5002). Then run

```
  sudo kill -9 pid
```

Replace pid with the id of the process that appeared in the previous command. 

This problem is even possible with ZMQ if you do not close the sockets correctly, then run 

```
ps
```
This will return all the running processes in the system and returns a PID. Make a note of the processes PID and use the kill command discussed previously.

**2) Issue**: Endless blocking by TCP upon connection loss

**Fix**: Sometimes TCP will endlessly block and never reconnect depending on the network you are connected to. The best solution to this problem is to use ZMQ, which has some functions that can be used to reconnect in case of lost connection.
Please look at the ZMQ manual to understand ZMQ http://zguide.zeromq.org/page:all
We are refactoring all of our scripts to use ZMQ.

**3) Issue**: SSH connection drops

**Fix**: It is possible to lose the ssh connection while running the scripts, there are some solutions available at https://sysadmincasts.com/episodes/39-cli-monday-how-to-keep-your-ssh-sessions-alive which can improve the ssh performance. However, we advocate running your scripts as systemd services. Tutorial on systemd service can be found at 
https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units

Any other issues, kindly reach out at 
```
shreyas.ramakrishna@vanderbilt.edu 
matthew.p.burruss@vanderbilt.edu
```