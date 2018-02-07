## RapidDisruption - A Sensortoolbox with a sample application the can predict the way of "Movement"

![Rapid Disruption](https://user-images.githubusercontent.com/22766714/35744474-bf12d134-0840-11e8-9fb3-f29e45d1657a.png)

This application provides on the one hand a user friendly overview of the available sensors on an android device and on the other hand a statemachine driven Multimodal Mobility Analyzer (MMA).
The application called RapidDisruption serves as an example for an Sensortoolbox implementation. RapidDisruption with its MMA is based on the idea, to detect different states of movement (e.g. in for a use case as fall protection or Parking Floor detection etc.) of the environment the mobile phone is used. The application can switch between four states. Each state submits an event, which is displayed in a TextView on the application. It could also be consumed by a cloud-application, triggering a notification or a user defined process, like it is in an IoTPF.

### See here the statemachine of a sample application (based on IoTPF) called Noise and Movement Detector (NMD)

![ssf_mma_nmd](https://user-images.githubusercontent.com/22766714/35860431-4ba3b0ea-0b44-11e8-837b-64c15db27437.png)

### Here you can browse to through the Android Example:
#### Realdata vs. Simulation Mode

* [[Run on Realdata Mode|Run on Realdata Mode]]
* [[Run on Simulation|Run on Simulation]]