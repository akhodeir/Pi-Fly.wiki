Initial OBAL requires to follow several steps to configure RPI linux kernel to: 
1. Enable I2C
2. Configure I2C speed -> 400KHz 
3. Enable UART
4. Enable SPI
5. Create linux service for Ardupilot
6. Isolate one or two cores for running Arudpilot

OBAL_V2 use a python script to automatize all above steps. You just run it and the magic happens.


To start, please transfer the install.py to RPI4 

    $ scp arducopter pi@192.168.178.93:/home/pi/
    $ scp install.py pi@192.168.178.93:/home/pi/

here I transfer arducopter executable and install.py to my RPI4. My RPI4 has ip address 192.168.178.93


and place the executable (arducopter, arduplane ,rover) in the same path of the python script.
Open terminal on RPI4 and run the following command : 

    $ cd /home/pi
    $ sudo python3 install.py --ip=1192.168.178.20 --app=arducopter

The above command will configure I2C, I2C speed, enable UART, enable SPI, create service for the executable to start with the system, create service for Pi Camera and isolate CPU3 for your executable. 

The "--ip" is the IP address of the Ground Station that will receive the telemetry.
The "--ip" is the name of executable.

