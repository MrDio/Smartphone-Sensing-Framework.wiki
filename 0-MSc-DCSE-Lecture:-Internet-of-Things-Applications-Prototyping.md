**School of Engineering & Design – Electronic & Computer Engineering**

**M.Sc. Course in**
**Distributed Computing Systems Engineering**

Workshop Embedded Systems

Internet of Things Applications Prototyping

Lecturer:     Dionysios Satikidis, M.Sc.    (dionysios.satikidis@gmail.com), Dimitrios Lagamtzis (given in your mail from Dio)

Date 2020:         2020/03/13 start 9am and 2020/03/14 start 8am

# 1. Aims and Objectives

This is the workshop part of the corresponding lecture “Embedded Systems Engineering”. It covers the design, implementation and emulating aspects of embedded sensor systems. Beside the aim of realising an application on an embedded sensor target and solving your own specified problem definition, this workshop targets to improve skills of scientific analysis and reporting. In context of this workshop, the word “Things” - from the term Internet of Things (short IoT) will be used as a collection of smartphones and other Things, which are connected to the prototyping development board particle photon.

The focus is set on the analysis of captured sensor data, and the iterative improvement of your application on the embedded sensor target. Therefore you should work out a selection of aspects that in your point of view are considered to be worth investigating. You should always give reasons for your decisions justifying your choices by discussion, and describing your expectations of corresponding results. Consider if your results are correlating to your conception.

# 2. Aspects of System Architecture
## 2.1 Background

Nowadays smartphones have secured a strong place in our society. We take them everywhere with us, even to bed as an alarm clock to wake up. Smartphones are already an extension of us, an important limb to our body. Furthermore they are open and programmable and come with a growing number of powerful embedded sensors, such as an accelerometer, digital compass, gyroscope, GPS, microphone, and camera, which are enabling new sensing applications across a wide variety of domains like social networks, mobile health, entertainment, education and traffic management.

The Internet of Things defines the interconnection of physical devices, vehicles, buildings, and further Things, which are connected with electronics, software, sensors, actuators, and network connectivity that enable these objects to collect and exchange data and information. IoT empowers objects to be sensed or controlled remotely across existing network infrastructure, creating opportunities resulting in improved efficiency, accuracy and economic benefit.


The sample applications Multimodal Mobility Analyser (short MMA) and Noise and Movement Detector (NMD) should serve as examples for the following aspects of architecture and process model. Based on these examples it should be monitored, how the background of different fields like digital signal processing, user interface design, object-oriented programming, real-time systems, IoT Ecosystems etc. can have an impact to the success and the invention of new applications.

## 2.2 A sample application (based on SSF) called Multimodal Mobility Analyser (MMA)

The MMA is based on the idea, to detect the transportation mode (e.g. walking, biking, train, car, bus, subway etc.) of the smartphone owner by using the acceleration and GPS-Sensors (see C.Ratti et.al.). Future and innovative smartphone-applications should use this functionality to assist users in making smarter individual transportation choices to collectively reduce carbon emissions in cities. Scientific realisations of this idea also focus the usability (e.g. application can work without a specific orientation of the smartphone) and aspects of social media (e.g. users can share low carbon routes in a community) as success factors and enablers for such an invention. [See C.Ratti, K. Kloeckl, CO2GO, MIT SENSEable City Lab, http://senseable.mit.edu/co2go/].

### In context of this workshop, the following aspects should be investigated related to their activities:

* Sensing Idea and Concept of Things (smartphone and/or particle photon):
* How could your idea improve or simplify a real-world problem, 
perhaps in the society where you live?
* In which way could your application become popular?
* Is it possible to combine your application idea, with megatrends like social media, social networks, globalisation, urbanisation, individualisation, silver-society, new work, female shift etc.?
* Which is/are the unique selling point(s) of your idea?
* Which smartphone sensors are you going to use and in which way?
* The project leader of the project have to create a blog-entry on hackster.io to promote that idea.

### State machine design and implementation:
* Describe the essence of your idea, which should be covered in the application-logic?
* How could this essence be represented in states and transitions?
* Do you have covered each case in each state (are all transitions identified)?
* Could you minimise or simplify your state machine?
* How could you test your state machine?
* Make a concept of the data, which should be captured and/or used as stimuli for testing your application.
* Realise the state machine by considering the implementation architectures presented in SSF.

### User interface design and implementation:
* Tell an overall story about your final application. How it will cover your idea and your concept?
* Use mock-ups to visualise and design your application interface.
* Think about usability aspects, regardless if you will implement these.
* Decide which interface you are going to implement, and which one will just described in this design phase.
* If you are going to use IFTTT or Losant, you can create a short prototype.
* Design the interface to the other application components, as demonstrated in SSF.
* Which data should be visualised, and which data should be captured?
* Realise the user interface by considering the implementation architectures presented in SSF.

### Hardware adapter design and implementation:
* Which data should be captured?
* How could the smartphone or Particle Photon target sensors capture the desired data?
* How correlate the real-world processes to your sensors?
* Does the quality and format of the sensor data reflect your requirements for your application?
* Which drivers should be implemented?
* Which should be an optimal sampling rate for the sensors?

Design a robust software-interface to access the smartphone hardware and a simulation class, both behind one interface and integrated to SSF (see HardwareFactory).
Realise additional hardware drivers, by considering the implementation architectures presented in SSF.
There are a lot of frameworks and APIs. These could help you with advanced signal processing (e.g. TensorFlow). Just dare to use these, if you have an innovative idea.

### Capture Data in real-world scenarios, analyse and improve your state machine:
* Design scenarios which cover the essence of your application.
* Try to capture and analyse sufficient data, for improving the quality of your application.
* Analyse the captured data to find out patterns and characteristics, which could help you to realise your application.
* Improve your algorithms, filters and predictors.
* Use concepts of digital signal processing. Perform a literature review if necessary.
* Improve the SSF method with test script automation if necessary.
* Compare your improvements of each iteration step, with the last version of your application-logic. How the detection-quality has changed?
* Visualise your data to demonstrate the quality of your application and to make your application more tangible.

# 3. The Project

## 3.1 Experimental and Investigative Methods

Your analysis should be reflected by the measured results. All expectations made in advance and the results derived from the analysis should be discussed. Sophisticated discussion is the key point to a successful scientific report. You should visualise your results in tables, charts and figures and discuss these. Evaluate your results and keep in mind your conception and how both correlate. This is crucial to identify possible erroneous measurements. Keep this in mind while designing your application and test environment.

### Reminder:
Finally the most important activity in context of this workshop is the evolutionary improvement of your state machine, and the robust detection of signals and events using real-world captured data. This real-world data should be captured in different scenarios, which are important to demonstrate the quality of your application.

## 3.2 Additional Motivation
The workshop results of all teams will be relased as Open Source via LinkedIn, as candidate-topic for further contact. With this option the workshop of the course Embedded Systems could be regarded as opportunity to present your assignment-work through a worldwide known platform. One team is going to be the winner team, which will be in particular called within an IoT article, as well as within an abstract and hackster.io-post of the realised and researched application-idea. This article could be the base for further interests and publicity for the winner-team.

## 3.3 Project organisation

You can work in teams of 2 - 5 students, when planning and implementing your application.

### The following team rolls should exist in each team:

### Project leader (one team-member)
* Is responsible for the intern and extern team-communication 
* (Meetings, Presentations, Discussions)
* Is responsible for the Project-Promotion at hackster.io
* Coordinates the activities of the project
* Creates and traces the work-breakdown structure
* Is responsible for the documentation structure
* Decides which idea should be realised
* Has the responsibility to deliver the assignment, the attachments, the smartphone, the particle board with all components to the lecturer before closing date.

### Developer
* Sets up the development environment
* Designs the architecture and implements the application
* Decides the technology stack to be used
* Executes and evaluates tests
* Discusses points of improvements
* Decides which algorithms, filters, pattern recognizers should be used
* Delegates parts of the technical review to the team-members

### Data-Analyst
* Sets up the data- and analysis-environment
* Analyses the output data and creates the test-data (also called stimuli-data)
* Specifies and evaluates tests together with the other team-members
* Trains Neuronal Networks in case of using TensorFlow
* Discusses points of improvements in the team (quality of the results, algorithms etc.)
* Visualises the data (charts, diagrams, virtual environments e.g. Google-Earth)

### Documentation-Manager
* Is responsible for the project documentation and the quality of this
* Specifies unique documentation and visualisation templates
* Discusses the data to visualise with the data-analyst
* Integrates the different parts of the documentation to a clearly structured assignment
* Is responsible to select the interesting contents for the assignment, and the less interesting for the appendix

## 3.4 Time Schedule for the two Days
## Day 1:
1. Come together and introduction to the workshop    Dionysios and Dimi 9.00 am
2. Find Teams (Assignment of team roles)             All students     09:30 am
3. Brainstorming: Smartphone Sensing Idea            Each Team     09:45 am
4. Presentation of your idea (5 min. per Team)       Each Team     11:30 am
5. Project work                        Each Team     11:40 am – 6:00 pm

5.1 How-to organise and work with Github-Repo        1:30 pm - 2:00 pm

## Day 2:
1. Project work                        Each Team     8.00 am
2. Presentation of your concept (15 min. per Team)   Each Team     11:00 am
    Team photo shoot for blog-article (optional)
3. Project work                        Each Team     12:00 am – 5:00 pm

3.5 Deliverables and Outcomes
It is very important to discuss and analyse your experimental work. If you fail to obtain satisfactory results, sophisticated discussion on these results and the reasons for failure may still be worth credit. Think over extensive implementation work, such as GUI frontends and architectural oversize, as this will not improve heavily the rating of your assignment. However, designing a modular, clear and reusable architecture will help you and your team-members to extend and improve your software until a final satisfactory state.

Each Team will receive:
-One particle photon board
-One Electronic Kit Bundle with Breadboard, Cable, Resistor, Capacitor, LED, Potentiometer
-One Microphone Adafruit MAX4466 Brakout Board
-One 9DOF Acceleration / Gyro / Mag Sensor Adafruit LSM9DS1
-One SD-Card Breakout and one Micro-SD card
-One LiPo Battery 3,7 v 2000 mAh
-One USB-Cable for the particle photon board
-One USB LiPo Adafruit Battery Charger Jack
-The NDM based on IoTPF as code in the Particle Photon IDE

-One smartphone – Huawei P8 with on-board sensors and android
-One USB-Cable for the smartphone
-The MMA based on SSF as code in the student support package (also stored on SD-Card).
-One Plug for power-socket and Boxes
-One account for Losant.com
-One account for Particle.io IDE
-One account for Gmail and Google Drive
-One account for IFTTT.com
-One account for Hackster.io

### The deliverables for each Team are:
## One bound report on paper:
* The assignment report with approximately 5 to 10 pages (This will be delivered to the TAE until the deadline).
* The report should contain a one-page abstract
* The report should contain the teaa-login credentials (Login, Password) of IFTTT, Losant, Gmail, Google Drive, Hackster, Particle Photon IDE, Google Drive etc. if these cloud-services are used and changed.
* The deadline will be presented in the workshop

### Contents on CD and Github:
* A copy of the assignment report as PDF.
* The source code of the android software (project folder (android studio)
* with all dependencies)
* The executable of the software (APK-package)
* The application source code of the Particle Photon as .ino file(s) with included libraries description
* The Jupyter, python and C++ / Java source code of the created Neuronal Network in the project folder
* The files containing the measurement and/or training data collected.
* PLEASE DONT COMMIT YOUR TEAM-LOGIN CREDENTIALS TO GITHB!

3. Sensing apps that have been explored in the past workshops

In context of this workshop, it is not allowed to implement and research equal topics as presented in the past workshops. [Here some of the past projects](https://github.com/MrDio/Smartphone-Sensing-Framework#here-some-of-the-past-projects)




