**Welcome to the Color-Sorter-Machine wiki!**

**Brief Description of the Project **
![image](https://user-images.githubusercontent.com/37892206/172302102-bc84120d-ef90-48b6-bfa8-3030eb0f9942.png)

  
                                             _ Figure 1: Circuit Block Diagram_


**- ****Servo Motor**

A servo motor is an electrical device which can push or rotate an object with great precision. If you want to rotate an object at some specific angles or distance, then you use servo motor. It is just made up of a simple motor which runs through a servo mechanism. If motor is used is DC powered then it is called DC servo motor, and if it is AC powered motor then it is called AC servo motor. We can get a very high torque servo motor in a small and lightweight packages. Due to these features, they are being used in many applications like a toy car, RC helicopters and planes, Robotics, machines etc.
Servo motor works on PWM (Pulse width modulation) principle, means its angle of rotation is controlled by the duration of applied pulse to its Control PIN. Basically, servo motor is made up of DC motor which is controlled by a variable resistor (potentiometer) and some gears. High-speed force of DC motor is converted into torque by Gears. We know that WORK= FORCE X DISTANCE, in DC motor Force is less and distance (speed) is high and in Servo, force is High and distance is less. A potentiometer is connected to the output shaft of the Servo, to calculate the angle and stop the DC motor on required angle.
 
![image](https://user-images.githubusercontent.com/37892206/172302728-40d28ee9-aedb-46da-be4f-775458547359.png)

                                                    _ Figure 2: PWM principle of motor_

Servo motor can be rotated from 0 to 180 degree, but it can go up to 210 degree, depending on the manufacturing. This degree of rotation can be controlled by applying the Electrical Pulse of proper width, to its Control pin. Servo checks the pulse in every 20 milliseconds. Pulse of 1ms (1 millisecond) width can rotate servo to 0 degree, 1.5ms can rotate to 90 degree (neutral position) and 2ms pulse can rotate it to 180 degree. 
All servo motors work directly with your +5V supply rails but we have to be careful on the amount of current the motor would consume.

**- ** **Color Sensor** 

Here we have made a sensor which is a combination of OPT101 photodiode IC and piranha LED’s.
The OPT101 is a monolithic photodiode with on-chip transimpedance amplifier. The integrated combination of photodiode and transimpedance amplifier on a single chip eliminates the problems commonly encountered in discrete designs, such as leakage current errors, noise pick-up, and gain peaking as a result of stray capacitance. Output voltage increases linearly with light intensity. The amplifier is designed for single or dual power-supply operation.
![image](https://user-images.githubusercontent.com/37892206/172302813-bdf04631-1b5a-452e-bde6-dd8d1e74963b.png)
               
 _ Figure 3: Circuit of OPT101    _        



![image](https://user-images.githubusercontent.com/37892206/172302828-5fd72ca3-3acc-430e-a30e-8f206d4fca51.png)                      
 _ Figure 4: Schematic of Piranha LED_

**-STM32 CortexM-3**
![image](https://user-images.githubusercontent.com/37892206/172303005-57d8ad59-20ee-46a3-81a5-621b7a4d869c.png)

 
                                        _ Figure 5: Pin Configuration of entire STM32F103XX_

In order to control the motors and the sensor we used the STM32F103C8 of STM32F103xx family. Following are the features of the controller:
The STM32F103xx medium-density performance line family incorporates the high-performance ARM® Cortex®-M3 32-bit RISC core operating at a 72 MHz frequency, high-speed embedded memories (Flash memory up to 128 Kbytes and SRAM up to 20 Kbytes), and an extensive range of enhanced I/O’s and peripherals connected to two APB buses. All devices offer two 12-bit ADCs, three general purpose 16-bit timers plus one PWM timer, as well as standard and advanced communication interfaces: up to two I2Cs and SPIs, three USARTs, an USB and a CAN. The devices operate from a 2.0 to 3.6 V power supply.                                                                                                                                                                               
                                      
![image](https://user-images.githubusercontent.com/37892206/172303040-13e24d62-f1dd-42d8-88f1-afa9c366b2da.png)

                                                     _ Figure 6: Pins of STM32F103C8_

These features make the STM32F103xx medium-density performance line microcontroller family suitable for a wide range of applications such as motor drives, application control, medical and handheld equipment, PC and gaming peripherals, GPS platforms, industrial applications, PLCs, inverters, printers, scanners, alarm systems, video intercoms, and HVACs.

_**Working**_

**2.1 Interfacing Diagram**

 
![image](https://user-images.githubusercontent.com/37892206/172303281-5ad17135-f4af-4c49-9004-d14e152a4afb.png)


				_Figure 7: Interfacing of each component_


* - When a supply of 5V is given to the system the sensor gets the supply and it activates. And    correspondingly the two servo motors are also activated in order to control the movement of the guide on which the product is placed. Firstly, through the inlet pipe the product (i.e. marbles in our case) is taken by the first servo motor which is specified with different angles mentioned in the program in order to rotate it and position it below the sensor and after detection of the color it is brought to the inlet pipe of second servo motor .

* -When the light falls on the product it is reflected back to the color sensor. Because, color sensor OPT101 senses the color in the form of reading, which is opted by the select pin of STM32 i.e. PA1 in our case. The value of the color is in the form of 12-bit ADC. So, for different colors we have measured the range of values for which the product comes under it. Therefore, using the switch case and ‘if- else if’ loop the second stage of our system is selected by the program saved in the microcontroller. 

* - After the color detection, the second servo motor gets in contact with another guide, on which the containers are placed. The containers are been divided into three sections: 1st section for Green (Left side), 2nd section for White (Center), and 3rd section for Black (Right side). According to the color, the servo motor 2 will be rotated in forward or backward direction by the inclined guide. The product will finally fall to the corresponding sections in the container.

**2.2 Flowchart**

 
![image](https://user-images.githubusercontent.com/37892206/172303456-5aa8a88c-5d01-46dd-9156-b1e447e69ce3.png)


					_Figure 8: Data flow of sorting_


2.3 Design and Construction
                                                                                                                                                                                                                               
 
![image](https://user-images.githubusercontent.com/37892206/172303610-a52c2889-18d0-4f76-9114-a7fdde0afe5e.png)
         
            
_Figure 9: Testing of lower servo  _                                     
![image](https://user-images.githubusercontent.com/37892206/172303631-7129c0ef-4d4c-409a-9e1f-0c1ac94a7d18.png)

_Figure 10: Testing of upper servo_ 

_Figure 11: Assembling of guide, sensor and µC  _                             

``_Figure 12: Final Design_``

