# Run on Realdata-Mode

For collecting data and investigating the context you find yourself in it is necessary to disable the Flag for Simulation

```java

	/** Switch to simulation- or to real-mode. */
	/** real-mode == false */
	public static boolean isSimulation = false;

```

## Step One: Launch the application on your Android device ##
| ![](https://user-images.githubusercontent.com/22766714/35852249-b5591698-0b2a-11e8-8dfc-18bdcda96ef3.png) |
|:---:|
## Step Two: Start the Multimodal Mobility Analyser (MMA) by clicking on the Button ## 
At this point the System is only reading from the sensors. None of the data is store yet

| ![](https://user-images.githubusercontent.com/22766714/35852253-b59dc126-0b2a-11e8-817e-969e0f675819.png) | ![](https://user-images.githubusercontent.com/22766714/35852254-b5b353ba-0b2a-11e8-9866-bb19e58db898.png) |
|:---:|:---:|
## Step Three: Choose any sensor you want to monitor, you can switch between the sensors. ## 
To do so open the navigation view.

| ![](https://user-images.githubusercontent.com/22766714/35852258-b5f87012-0b2a-11e8-81c4-b0fcd79e85bb.png) | ![](https://user-images.githubusercontent.com/22766714/35852251-b586cd0e-0b2a-11e8-9679-4814347777cd.png) |
|:---:|:---:|


## Step Four: Start the actual recording of the data. ## 
By clicking the "Rec"-Button, a csv-file is created on the hard disk : `/RapidDisruption/Data`. Also the actual statemachine handler starts and writes in a deterministic amount of time into the csv-file and the microphone capture will also start. Its maximum amplitude will also be saved in the csv-file. Its audio stream will be saved seperately in the root directory of the app : `/RapidDisruption`. All Displayed by a toast if succeeded.

| ![](https://user-images.githubusercontent.com/22766714/35852255-b5c8d0be-0b2a-11e8-99b7-27274dd1818a.png =300x300) | 
|:---:|

## Step Five: Add your own event. ## 
In addition to version 1 of the SSF, you can now manually add an event during your recording that will appear in your collected data. Enter your event descrition and press "event start"

| ![](https://user-images.githubusercontent.com/22766714/35852250-b57054f2-0b2a-11e8-808c-3a11a65c10bf.png) |
|:---:|
## Step Six: Stop the recording. ## 
If you are done recording simply press again the "Rec"-Button ("Rec..." now). The data stream and audio stream will be closed. Displayed by a toast.

| ![](https://user-images.githubusercontent.com/22766714/35852256-b5e04208-0b2a-11e8-9aa7-512a48d236c2.png) |   
|:---:|
## Step Seven: You can check the files via clicking on the folder icon. ## 
Also clicking on the `LIGHTNING STROKE / FLASH` you can see the diagram of each sensor
tbd
