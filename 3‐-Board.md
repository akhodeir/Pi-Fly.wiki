Initial OBAL use PPM as default receiver protocol. 

PPM is an analog protocol that uses multiple pins. This waste the RPI pins and add a lot of processing power for each pin to measure the PWM.

OBAL_V2 uses IBUS and SBUS which are digital protocol based on UART interface.