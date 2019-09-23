# EEC521/CIS634 Design Project Description


**Team Member Names/emails:**
- Kevin Rak | k.rak@vikes.csuohio.edu
- Eric Eilberg | eric.eilberg@gmail.com


**Project Title:**  Wireless Temperature and Humidity Sensor Network

**Project Objectives:** The objective of this project is to provide a web portal to view data recorded from multiple remote temperature and humidity sensors.

**Project Description:**
The project is to be comprised of multiple systems:
1. Remote Sensor Modules (RSMs) will be built using Commercial Off-The-Shelf (COTS) hardware, drivers, and operating systems as required. Each RSM will transmit its temperature and humidity sensor data over WiFi to a centralized message broker.
2. The message broker will be read by a Data Processing and Storage (DPS) application which will read the messages from the message broker, and store the desired data in a database.
3. Finally, a centralized web portal will provide a Graphical User Interface (GUI) allowing the end user to view glean actionable information from the data by showing many data points from multiple sensors together on a chart.

**Success Criteria:**
The project will be deemed successful when the following criteria are satisfied:
1. The message broker receives messages from multiple RSMs.
2. The DPS reads messages from the message broker, and stores timestamped temperature and humidity data in a central database.
3. The GUI displays a chart showing data from multiple temperature sensors over time.
4. The GUI displays a chart showing data from multiple humidity sensors over time.

**Assumptions / Risks / Obstacles:**
- Since this project spans multiple devices, the data being passed from one to the next will need to be serialized in a shared format to avoid mismatches in endianness, floating point representation, etc.
- Several COTS libraries will be utilized for drivers, messaging, databases, and GUI elements. Care will need to be taken to ensure proper usage of these libraries and avoid known incompatibilities between them.
- Since each RSM operates independently, there may be difficulties ensuring that the data from each is appropriately timestamped so that it can be displayed in a chart with data from the other RSMs.
- There may be intermittent connectivity, so each RSM should maintain an internal history of timestamped data, and send to Message Broker upon restoration of connectivity. 


