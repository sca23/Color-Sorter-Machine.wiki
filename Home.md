Welcome to the Color-Sorter-Machine wiki!

1.4 Brief Description of the Project 

  
                                                            Figure 1: Circuit Block Diagram


Components used in the project are as follows.

- Servo Motor

A servo motor is an electrical device which can push or rotate an object with great precision. If you want to rotate and object at some specific angles or distance, then you use servo motor. It is just made up of simple motor which run through servo mechanism. If motor is used is DC powered then it is called DC servo motor, and if it is AC powered motor then it is called AC servo motor. We can get a very high torque servo motor in a small and light weight packages. 
Due to these features they are being used in many applications like toy car, RC helicopters and planes, Robotics, Machine etc.

Servo motor works on PWM (Pulse width modulation) principle, means its angle of rotation is controlled by the duration of applied pulse to its Control PIN. Basically, servo motor is made up of DC motor which is controlled by a variable resistor (potentiometer) and some gears. High speed force of DC motor is converted into torque by Gears. 

We know that WORK= FORCE X DISTANCE, in DC motor Force is less and distance (speed) is high and in Servo, force is High and distance is less. Potentiometer is connected to the output shaft of the Servo, to calculate the angle and stop the DC motor on required angle.
 
                                                     Figure 2: PWM principle of motor

Servo motor can be rotated from 0 to 180 degree, but it can go up to 210 degree, depending on the manufacturing. This degree of rotation can be controlled by applying the Electrical Pulse of proper width, to its Control pin. Servo checks the pulse in every 20 milliseconds. Pulse of 1ms (1 millisecond) width can rotate servo to 0 degree, 1.5ms can rotate to 90 degree (neutral position) and 2ms pulse can rotate it to 180 degree. 
All servo motors work directly with your +5V supply rails but we have to be careful on the amount of current the motor would consume.

-  Color Sensor 

Here we have made a sensor which is a combination of OPT101 photodiode IC and piranha LED’s.
The OPT101 is a monolithic photodiode with on-chip transimpedance amplifier. The integrated combination of photodiode and transimpedance amplifier on a single chip eliminates the problems commonly encountered in discrete designs, such as leakage current errors, noise pick-up, and gain peaking as a result of stray capacitance. Output voltage increases linearly with light intensity. The amplifier is designed for single or dual power-supply operation.

                  

                  Figure 3: Circuit of OPT101                                    Figure 4: Schematic of Piranha LED


-STM32 CortexM-3
 
                                         Figure 5: Pin Configuration of entire STM32F103XX

In order to control the motors and the sensor we used the STM32F103C8 of STM32F103xx family. Following are the features of the controller:
The STM32F103xx medium-density performance line family incorporates the high-performance ARM® Cortex®-M3 32-bit RISC core operating at a 72 MHz frequency, high-speed embedded memories (Flash memory up to 128 Kbytes and SRAM up to 20 Kbytes), and an extensive range of enhanced I/O’s and peripherals connected to two APB buses. All devices offer two 12-bit ADCs, three general purpose 16-bit timers plus one PWM timer, as well as standard and advanced communication interfaces: up to two I2Cs and SPIs, three USARTs, an USB and a CAN. The devices operate from a 2.0 to 3.6 V power supply.                                                                                                                                                                               
                                      
                                                      Figure 6: Pins of STM32F103C8

These features make the STM32F103xx medium-density performance line microcontroller family suitable for a wide range of applications such as motor drives, application control, medical and handheld equipment, PC and gaming peripherals, GPS platforms, industrial applications, PLCs, inverters, printers, scanners, alarm systems, video intercoms, and HVACs.

2. Working


2.1 Interfacing Diagram

 

				Figure 7: Interfacing of each component


- When a supply of 5V is given to the system the sensor gets the supply and it activates. And    correspondingly the two servo motors are also activated in order to control the movement of the guide on which the product is placed. Firstly, through the inlet pipe the product (i.e. marbles in our case) is taken by the first servo motor which is specified with different angles mentioned in the program in order to rotate it and position it below the sensor and after detection of the color it is brought to the inlet pipe of second servo motor .

-When the light falls on the product it is reflected back to the color sensor. Because, color sensor OPT101 senses the color in the form of reading, which is opted by the select pin of STM32 i.e. PA1 in our case. The value of the color is in the form of 12-bit ADC. So, for different colors we have measured the range of values for which the product comes under it. Therefore, using the switch case and ‘if- else if’ loop the second stage of our system is selected by the program saved in the microcontroller. 





- After the color detection, the second servo motor gets in contact with another guide, on which the containers are placed. The containers are been divided into three sections: 1st section for Green (Left side), 2nd section for White (Center), and 3rd section for Black (Right side). According to the color, the servo motor 2 will be rotated in forward or backward direction by the inclined guide. The product will finally fall to the corresponding sections in the container.



2.2 Flowchart

 

					Figure 8: Data flow of sorting











2.3 Design and Construction
                                                                                                                                                                                                                               
          
            Figure 9: Testing of lower servo                                       Figure 10: Testing of upper servo
 
                   

Figure 11: Assembling of guide, sensor and µC                                 Figure 12: Final Design

