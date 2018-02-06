# Run on Simulation

For interpreting data and investigating the context you have recorded it is necessary to enable the Flag for Simulation

```java

	/** Switch to simulation- or to real-mode. */
	/** real-mode == false */
	public static boolean isSimulation = true;

```
## Step One A : Upload your realmode csv-file to the `Android Virtual Device` ##
Rename it as shown in the Java Snippet : 

```java
	/** The string for the csv reader stimuli. */
	public static String csvReaderStimuli = "S01.csv";
```

| ![](https://user-images.githubusercontent.com/22766714/35852258-b5f87012-0b2a-11e8-81c4-b0fcd79e85bb.png) | ![](https://user-images.githubusercontent.com/22766714/35852251-b586cd0e-0b2a-11e8-9679-4814347777cd.png) |
|:---:|:---:|



## Step One B : Launch the application on your `Android Virtual Device` ##

| ![](https://user-images.githubusercontent.com/22766714/35852249-b5591698-0b2a-11e8-8dfc-18bdcda96ef3.png) |
|:---:|


## Step Two: Start the Multimodal Mobility Analyser (MMA) by clicking on the Button ## 
At this point the System is only reading from the sensors. None of the data is displayed yet. Only the foundation it set up

| ![](https://user-images.githubusercontent.com/22766714/35852253-b59dc126-0b2a-11e8-817e-969e0f675819.png) | ![](https://user-images.githubusercontent.com/22766714/35852254-b5b353ba-0b2a-11e8-9866-bb19e58db898.png) |
|:---:|:---:|


## Step Three: Start the simulated recording of the data. ## 
By clicking the "Rec"-Button, a csv-file is opened on the hard disk : `/RapidDisruption/Data/S01.csv`. Also the actual statemachine handler starts and reads in a deterministic amount of time out of the csv-file. All Displayed by a toast if succeeded.

| ![simulation sensor selected](https://user-images.githubusercontent.com/22766714/35852259-b60f4ca6-0b2a-11e8-8847-5118c247c490.png) | 
|:---:|

## Step Four: Choose any sensor you want to monitor, you can switch between the sensors. ## 
To do so open the navigation view.

| ![](https://user-images.githubusercontent.com/22766714/35852258-b5f87012-0b2a-11e8-81c4-b0fcd79e85bb.png) | ![](https://user-images.githubusercontent.com/22766714/35852251-b586cd0e-0b2a-11e8-9679-4814347777cd.png) |
|:---:|:---:|

## Step Six: Stop the recording. ## 
If you are finished with the recording before your simulation data is done, simply press again the "Rec"-Button ("Rec..." now). The data stream will be closed. All Displayed by a toast.

| ![](https://user-images.githubusercontent.com/22766714/35852256-b5e04208-0b2a-11e8-9aa7-512a48d236c2.png) |   
|:---:|

## Step Seven: You can check the files via clicking on the folder icon. ## 
Also clicking on the `LIGHTNING STROKE / FLASH` you can see the diagram of each sensor
tbd
