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
A web framework (WF) or web application framework (WAF) is a software framework that is designed to support the development of web applications including web services, web resources and web APIs. Web frameworks aim to alleviate the overhead associated with common activities performed in web development. Many frameworks follow the MVC architectural pattern to separate the data model with business rules from the user interface. This is generally considered a good practice as it modularizes code, promotes code reuse, and allows multiple interfaces to be applied. In web applications, this permits different views to be presented, such as web pages for humans, and web service interfaces for remote applications.

    1. **Ruby on Rails**   
Ruby on Rails, or simply Rails, is a web application framework written in Ruby under MIT License. Rails is a model–view–controller (MVC) framework, providing default structures for a database, a web service, and web pages. It encourages and facilitates the use of web standards such as JSON or XML for data transfer, and HTML, CSS and JavaScript for display and user interfacing.
    2. **Django**   
Django is a free and open-source web framework, written in Python, which follows the model–view–controller (MVC) architectural pattern. It is maintained by the Django Software Foundation (DSF), an independent organization established as a non-profit.
- **Related parts of our lab**        
We use html to construct our simple website. HTML stands for HyperText Markup Language, is the standard markup language used to create web pages. Along with CSS, and JavaScript, HTML is a cornerstone technology used to create web pages, as well as to create user interfaces for mobile and web applications. 
- **Questions about the topic or our lab**    
Nothing special
    