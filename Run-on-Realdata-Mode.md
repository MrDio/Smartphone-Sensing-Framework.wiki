# Run on Realdata-Mode

For collecting data and investigating the context you find yourself in it is necessary to disable the Flag for Simulation

```java

	/** Switch to simulation- or to real-mode. */
	/** real-mode == false */
	public static boolean isSimulation = false;

```

#### Step One: Launch the application on your Android device #### 
![](https://user-images.githubusercontent.com/22766714/35852249-b5591698-0b2a-11e8-8dfc-18bdcda96ef3.png)
#### Step Two: Start the Multimodal Mobility Analyser (MMA) by clicking on the Button #### 
At this point the System is only reading from the sensors. None of the data is store yet

#### Step Three: Choose any sensor you want to monitor, you can switch between the sensors. #### 
To do so open the navigation view.

#### Step Four: Start the actual recording of the data. #### 
By clicking the "Rec"-Button, a csv-file is created on the hard disk : `/RapidDisruption/Data`. Also the actual statemachine handler starts and writes in a deterministic amount of time into the csv-file and the microphone capture will also start. Its maximum amplitude will also be saved in the csv-file. Its audio stream will be saved seperately in the root directory of the app : `/RapidDisruption`. All Displayed by a toast if succeeded.
    

#### Step Five: Add your own event. #### 
In addition to version 1 of the SSF, you can now manually add an event during your recording that will appear in your collected data. Enter your event descrition and press "event start"

#### Step Six: Stop the recording. #### 
If you are done recording simply press again the "Rec"-Button ("Rec..." now). The data stream and audio stream will be closed. Displayed by a toast.

#### Step Seven: You can check the files via clicking on the folder icon. tbd #### 
