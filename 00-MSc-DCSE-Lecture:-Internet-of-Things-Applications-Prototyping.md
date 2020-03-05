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


