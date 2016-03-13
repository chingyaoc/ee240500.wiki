**Lab5 Preview Report**
===================


**Topics**
------------

 - Accelerometers
 - Web framework like ruby on rails, django, etc.

**Accelerometers**
-------------
- **Introduction**  
An accelerometer is a device that measures proper acceleration ("g-force"). An accelerometer measures proper acceleration, which is the acceleration it experiences relative to freefall and is the acceleration felt by people and objects. So, what are accelerometers useful for? By measuring the amount of static acceleration due to gravity, we can find out the angle the device is tilted at with respect to the earth. By sensing the amount of dynamic acceleration, you can analyze the way the device is moving. For example, it can be used to detect earthquakes, and may by used in medical devices such as bionic limbs and other artificial body parts. Several devices, part of the quantified self movement, use accelerometers.
        
- **Related parts of our lab**   
We will need to capture data from a 3-axis accelerometer (FRDM-KL25Z) in this lab. Download the package to /mnt/rfs/www/pages which includes a C program to setup the USB serial interface and capture sensor data to files, a AJAX/HTML5 javascript to load sensor data file from server(Ubuntu PC) and plot dynamic charts and a RGraph library for plotting charts. Connect the OpenSDA port on the FRDM-KL25Z to the board with a USB cable. Cross-compile the C program prepared before, and execute executable on board. The program outputs will be showed on the sensor data on terminal screen.

- **Questions about the topic or our lab**   
In part 2.3, command ```/ell/test_recv_arm /dev/ttymxc0```, what is ```/dev/ttymxc0``` for?
    
**Web framework like ruby on rails, django, etc.**
-------------
- **Introduction**    

        
- **Related parts of our lab**        

- **Questions about the topic or our lab**    
Nothing speicial.
    