Welcome to the Yun-Wan_ECE_387_clock wiki!
Introduction:
	The real time clock is used to keep record off time and to displays time. It is very useful for our daily life, so I decided to design a LCD digital clock by using the LCD, clock chip and Arduino UNO. 


The microcontroller for my project is Ardunio UNO. The operating voltage for the Arduino UNO is 5V, which is enough for my clock module and LCD. It has 14 digital I/O pins and 6 analog input pins. The DC current per I/O pin is 20 mA. I use Ardunio UNO to control my clock chip and LCD. 


The clock module I use is called DS 1307. Ds 1307 is IC for real time clock and it can counts seconds, minutes, hours, date of the month, day of the week, and year with leap-year. This module can adjust the day automatically. For example there are 31 days in January 30 days in April and 28 days in February in leap year. This clock module use I2C include SCL and SDA (can send and receive data), which communicate with Ardunio. 

My clock module has DS 1370 and AT24C32. I will choose this module because it already has the resistance and the capacitors on this board. I don’t need to use AT24C32 so I will just use the left side of this module. There are two ways to use this module. The first way is use this module without battery. We connect the clock module to the computer; the clock module will show the same time as the computer showed. If we add a battery to this clock module, the clock will work by itself without connect power supply. I am using the first way. I connected the vcc to 5V and ground to ground. I also connect SCL and SDA to analog input 4 and 5.  This is the picture for wiring diagram and module.




I use LCD 1602 as my output. This LCD has a parallel interface. It has a register pin, a Red/White pin, an enable pin, 8 data pins, a display contrast pin, a power supply pin and LED backlight pin (+ and -). The code is very simply and easy to use. Here is the wiring diagram and the LCD Board. 


The add value for my project is buzzer. I add a buzzer for my real time clock to realize people the sharp time. For example o’clock sharp. 
https://github.com/Arduino_circuit_11_01.png
This is my code. In the beginning, I set the digital I/O input 12,11,5,4,3 and 2 for ICD and use 8 for buzzer. In my first if loop, I said if the clock module doesn’t work, the LCD will show “RTC is not running!” Then I use icd.print to transfer the time and data to the LCD screen. In my last part of the code, I said if the minutes and seconds both equal 0, then the buzzer will start work for 1 second. 

The cost for all the staffs is $56. I bought a kit and I think this kit is valuable. This kit includes breadboard, several chips, wires, LCD and pushbuttons. I learned a lot by doing this project and I think digital clock is using a lot now. We will use digital clock in computer, phone and anyplace you need track the time. There are two big benefits to use digital clock. First one is digital clock is easier to read. The second one is digital clock chip can work by itself without the power supply because itself has a battery which can supply 5V to this chip. 
