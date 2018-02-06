### Package `config` contains: 
* Just one class with the application configuration like the sensor-sampling-time, the output-folder for the captured data (same folder at the host-PC and at target-Smartphone), the “Simulation-Mode”-flag etc.


#### All Adjustments that have nothing to do with the scientific logik should remain in this package

```java
public class ConfigApp {

	/**
	 * This is the global sample time of the applications' state-machine in ms.
	 */
	public static Integer globalSampleTimeMs = 100;

	/** The delay of state machine timer task time in ms. */
	public static Integer delayStateMachineTimerTaskTimeMs = 10;

	/** Switch to simulation- or to real-mode. */
	/** real-mode == false */
	public static boolean isSimulation = false;

	/** The string of the target storage direction. */
	public static String targetStorageDir = "/RapidDisruption/Data";
	
	/** The string for the csv reader stimuli. */
	public static String csvReaderStimuli = "S01.csv";

}



``` 