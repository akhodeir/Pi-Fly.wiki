Initial OBAL requires to follow several steps to configure RPI linux kernel to: 
1. Enable I2C
2. Configure I2C speed -> 400KHz 
3. Enable UART
4. Enable SPI
5. Create linux service for Ardupilot
6. Isolate one or two cores for running Arudpilot


OBAL_V2 use a python script to automatize all above steps. You just run it and the magic happens.