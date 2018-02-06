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

| ![simu- upload](https://user-images.githubusercontent.com/22766714/35854521-d92224f6-0b30-11e8-8be0-ff448c9b338b.png) |
|:---:|



## Step One B : Launch the application on your `Android Virtual Device` ##

| ![simulation - start device](https://user-images.githubusercontent.com/22766714/35854523-d94f1574-0b30-11e8-8688-c022f41c47b4.png) | ![simulation - start app](https://user-images.githubusercontent.com/22766714/35854522-d93852b2-0b30-11e8-9413-f04b233fdbac.png) |
|:---:|:---:|


## Step Two: Start the Multimodal Mobility Analyser (MMA) by clicking on the Button ## 
At this point the System is only reading from the sensors. None of the data is displayed yet. Only the foundation it set up

| ![](https://user-images.githubusercontent.com/22766714/35852253-b59dc126-0b2a-11e8-817e-969e0f675819.png) | ![](https://user-images.githubusercontent.com/22766714/35852254-b5b353ba-0b2a-11e8-9866-bb19e58db898.png) |
|:---:|:---:|


## Step Three: Start the simulated recording of the data. ## 
By clicking the "Rec"-Button, a csv-file is opened on the hard disk : `/RapidDisruption/Data/S01.csv`. Also the actual statemachine handler starts and reads in a deterministic amount of time out of the csv-file. All Displayed by a toast if succeeded.

| ![simulation -rec started](https://user-images.githubusercontent.com/22766714/35854524-d966a270-0b30-11e8-9bfc-725a91905c68.png) | 
|:---:|

## Step Four: Choose any sensor you want to monitor, you can switch between the sensors. ## 
To do so open the navigation view.

| ![](https://user-images.githubusercontent.com/22766714/35852258-b5f87012-0b2a-11e8-81c4-b0fcd79e85bb.png) | ![](https://user-images.githubusercontent.com/22766714/35852251-b586cd0e-0b2a-11e8-9679-4814347777cd.png) |
|:---:|:---:|

## Step Six: Stop the recording. ## 
If you are finished with the recording before your simulation data is done, simply press again the "Rec"-Button ("Rec..." now). The data stream will be closed. All Displayed by a toast.

| ![simu rec done](https://user-images.githubusercontent.com/22766714/35854520-d90a4a34-0b30-11e8-9d3e-6118a708cfee.png) |   
|:---:|

## Step Seven: You can check the files via clicking on the folder icon. ## 
Also clicking on the `LIGHTNING STROKE / FLASH` you can see the diagram of each sensor
tbd
