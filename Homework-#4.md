# 1. Project objective:


* The objective of this project is to access Raspberry Pi through a computer using putty(SSH) and logging into the root and installing MQTT broker on the Raspberry Pi.


***



# 2. Components:


* The assembled Raspberry Pi 
* Serial to USB cable
* Micro SD card

**Software & Download link**
* Putty :  http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html


***


# 3. Setup Procedure

* Link your Raspberry Pi to your computer by using a Serial to USB cable
* Right click on the start menu and then Device Manager to find your COM port
* Open the putty and type your COM port and the speed, the speed is 115200
* Open a terminal window and login by using the username: pi, and the password: raspberry.
* Then type command “ifconfig” to find your IP address.
* Open the putty and type your IP address, then open another terminal window and login.
* Copy and paste the following command to your terminal window one by one:

  mkdir mosquitto
  
  cd mosquitto

  wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key

  sudo apt-key add mosquitto-repo.gpg.key

  cd /etc/apt/sources.list.d/
 
  sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list

  sudo apt-get install mosquitto git python-pip

  service mosquitto status

  sudo pip install paho-mqtt

  cd /home/pi/mosquitto

  git clone https://github.com/pradeesi/MQTT_Broker_On_Raspberry_Pi

  cd MQTT_Broker_On_Raspberry_Pi

  nano  publisher.py OR nano subscriber.py
* Click the link https://github.com/mqtt/mqtt.github.io/wiki/public_brokers, and copy the address "iot.eclipse.org" to your terminal window
* Then use command "python subscriber.py" or "python  publisher.py"


***

# 4. Summary:

* After successfully doing all the steps, the user will install MQTT broker on the Raspberry Pi and the publisher can send message to the subscribers through MQTT.