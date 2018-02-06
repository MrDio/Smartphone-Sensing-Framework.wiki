## Hardware Factory - Factory Pattern

![hardwarefactory](https://user-images.githubusercontent.com/22766714/35861133-e9b86a3a-0b46-11e8-8868-48202aa43d56.png)


### Package `hardwareAdapter` contains: 
* The drivers for the smartphone sensors. These drivers are encapsulated in sub-spackages (see GPS, accelerometer, magnetometer, proximity, gyroscope, microphone), which contain the realisation of the hardware interface (see IGPS, IAccelerometer, IMicrophone,IMagneto, IGyroscope, IProximity). This realisation exists in two ways for each sub-package. One class contains the concrete realisation of the interface, with the corresponding functional access to the smartphone hardware (see Accelerometer, GPS, Microphone, Magneto, Gyro, Proximity). The other class simulates the hardware (see AccelerometerSim, GPSSim, MicrophoneSim, MagnetoSim, GyroSim, ProxiSim), with access to previous captured or edited data in a csv-file, by using the data-reader-class (see package `data`).
* A hardware-factory-class (see HardwareFactory), which detects at application-start, if the “Simulation-Mode” is active, and creates the driver or the simulation classes (e.g. GPS or GPSSim, both classes implement the same interface IGPS).