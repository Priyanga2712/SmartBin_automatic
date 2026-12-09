# SmartBin_automatic
# PROBLEM STATEMENT
In many campuses, waste bins are emptied according to fixed collection schedules. However, the amount of 
waste generated is not constant throughout the day. As a result, some bins may become full before the next 
scheduled collection.
Overflowing bins can cause unpleasant odour, attract insects and pests, and make the campus environment 
unhygienic. Waste may also be dropped or left on the floor around bins, making the surroundings untidy. 
Cleaning staff may not know which location needs immediate attention.
The problem addressed by SmartBin is to detect a full bin and waste in a monitored floor area, provide an 
immediate local warning, and support cleaner coordination through a web-based monitoring dashboard.
# OBJECTIVES
 To monitor the fill condition of a dustbin using an ultrasonic sensor.
 To detect waste present in a selected floor area near the bin using a second ultrasonic sensor.
 To use an Arduino UNO R4 Minima to process sensor readings and identify warning conditions.
 To activate a red LED and buzzer when the bin is full or waste is detected in the monitored floor area. SPARKSYNC | SmartBin Project Report
 To display a green LED when the monitored area is clear and the bin is not full.
 To provide a website dashboard concept through which cleaning staff can view bin status, alerts, and 
collection information.
 To provide a Collect Waste action in the website to represent the cleaner's collection update.
# PROPOSED SOLUTION
SmartBin is a sensor-based waste monitoring prototype designed for a smart campus. It uses two HC-SR04 
ultrasonic sensors connected to an Arduino UNO R4 Minima. One sensor is positioned to monitor the waste 
level inside the dustbin. The other sensor monitors a fixed floor area near the bin for waste lying outside.
The Arduino reads the distance values from both sensors and checks them against the programmed detection 
conditions. If the bin reaches the 80% full condition or waste is detected in the monitored floor area, the 
system switches on the red LED and buzzer. If neither warning condition is detected, the green LED indicates 
normal status.
A companion website named BinAlert is designed as a cleaner-facing dashboard. It presents bin number and 
status, alert controls, a Collect Waste action, collection history, and summary statistics. The current website 
includes a demonstration mode that simulates sensor values without physical hardware. Therefore, the website 
dashboard demonstrates the monitoring and collection workflow; live data transfer from the Arduino prototype
to the website is a future integration step.
# TECHNOLOGIES AND TOOLS USED
 Arduino UNO R4 Minima – microcontroller used to read sensor values and control the indicators.
 2 × HC-SR04 ultrasonic sensors – one for bin fill-level monitoring and one for floor-area waste detection.
 Red LED – indicates a warning condition.
 Green LED – indicates normal/clear status.
 Buzzer – provides an audible warning when a detection condition occurs.
 2N2222 transistor and 1 kΩ resistor – used to switch the buzzer safely through a transistor driver.
 220 Ω resistors – used with the LEDs to limit current.
 Breadboard and jumper wires – used to make prototype circuit connections.
 Arduino IDE – used for writing, uploading, and testing the microcontroller program.
 HTML, CSS and JavaScript-based web interface – used for the BinAlert dashboard demonstration.
5. METHODOLOGY / WORKFLOW
The system follows a sense–decide–alert workflow:
 Step 1 – Sensing: The two HC-SR04 sensors measure distance. The bin sensor checks the available space 
inside the dustbin, while the floor sensor checks the selected floor area.
 Step 2 – Processing: The Arduino UNO R4 Minima receives the sensor readings and compares them with 
the programmed threshold conditions.
 Step 3 – Decision: The program determines whether the bin is full, waste is present in the monitored floor 
area, or the area is in a normal condition.
 Step 4 – Alert: If either warning condition is detected, the red LED and buzzer are activated. Otherwise, 
the green LED remains ON.
 Step 5 – Website demonstration: The BinAlert dashboard displays sample bin conditions and provides a 
demonstration facility to simulate bin status changes. SPARKSYNC | SmartBin Project Report
 Step 6 – Collection update: The cleaner-facing interface provides a Collect Waste action to represent 
recording that a bin has been attended to. In the current demo, the website uses simulated dashboard data.
Prototype pin connections
Component Arduino connection
Floor sensor TRIG / ECHO D9 / D10
Bin sensor TRIG / ECHO D6 / D7
Red LED D3 (with 220 Ω resistor)
Green LED D2 (with 220 Ω resistor)
Buzzer driver D4 through 1 kΩ resistor and 2N2222 transistor
Sensor power VCC to 5V; GND to GND
# IMPLEMENTATION AND PROJECT OUTPUT
The hardware prototype is assembled using an Arduino UNO R4 Minima, two HC-SR04 sensors, two LEDs, a
buzzer, a 2N2222 transistor, resistors, a breadboard, and jumper wires. Both ultrasonic sensors share the 5V 
and GND supply connections. The trigger and echo pins are connected to the digital pins specified in the 
circuit plan.
The Arduino program reads the sensors and controls the output indicators. During demonstration, waste can be
placed in the monitored floor area to show the warning response. The bin-level condition can also be 
demonstrated by placing an object at the sensor's configured full-level distance. When a warning condition is 
detected, the red LED and buzzer turn ON. When the monitored conditions are clear, the green LED indicates 
normal status.
The BinAlert website is available at the following address:
Website: https://8000-sbx-f11448045c4e41b0863c.ea428.app.bluehost.ai
# RESULTS AND APPLICATIONS
The prototype demonstrates how ultrasonic sensing can be used to identify two campus cleanliness conditions:
a dustbin reaching its full level and waste being present in a selected floor area. The red LED and buzzer 
provide immediate local warning, while the green LED indicates that the monitored conditions are normal.
The website illustrates how bin information can be presented to cleaning staff in one place. Its collection 
action and history section show how a digital workflow could help staff record completed collection activities.
 Smart campuses and educational institutions.
 College canteens, libraries, hostel areas, corridors, and other shared spaces.
 Public buildings and office campuses.
 Shopping complexes, transport facilities, and other locations with multiple waste bins.
# FUTURE SCOPE
 Integrate the Arduino hardware with the BinAlert website
 Send live sensor readings and bin-full alerts to the website in real time.
 Add automatic notifications to cleaners' mobile phones when a bin needs attention.
 Connect each physical bin to a unique ID and actual campus location.
 Store real collection records with timestamps and cleaner updates. 
 Add role-based login for cleaning staff and campus administrators.
 Use historical data to identify frequently overflowing locations and improve collection schedules.
 Expand the system to monitor more bins across the campus.
# CONCLUSION
SmartBin presents a practical approach to improving campus cleanliness through sensor-based waste 
monitoring. The Arduino-based prototype uses two ultrasonic sensors to monitor bin fill level and waste in a 
selected floor area. It provides a red LED and buzzer warning when attention is required and a green LED 
indication during normal conditions.
The BinAlert website demonstrates how bin status, alerts, collection actions, and collection history can be 
organized for cleaning staff. Although the current website operates in demonstration mode with simulated 
sensor data, it provides a foundation for future live hardware integration. Overall, SmartBin supports the goal 
of a cleaner, smarter, and more responsive campus environment.

#  BinAlert – Smart campus bin monitoring dashboard demonstration. https://8000-sbx-
f11448045c4e41b0863c.ea428.app.bluehost.ai

