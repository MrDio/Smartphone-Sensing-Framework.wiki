### Package `data` contains: 
* A data-writer-class, which allows serialising the captured data into a csv-file. Thereby one row of the csv-file represents one sampling step of the implemented application, with the related timestamp, tick and the sampled sensor-data.
* A data-reader-class, which allows reading-out previous captured, or edited data of a csv-file. In this case the data-values in the csv-file are used as stimulation for the application logic. In this case the application should run in the “Simulation-Mode” (see config.ConfigApp.isSimulation).
* Data buffer-classes (e.g. the CurTickData-class which contains the values of the current tick).
* A class (MathCalculations )that is responsible for the mathematical calculations or conversions of different data formats

#### UML Diagrams of the utility classes
##### Used by direct call of `class method` or `class attributte`:

| ![currenttickdata](https://user-images.githubusercontent.com/22766714/35862029-7d2cb778-0b4a-11e8-80f1-7ed48daa9f35.png)  | ![mathcalculations](https://user-images.githubusercontent.com/22766714/35862031-7d56e282-0b4a-11e8-82b0-dd6c1c29ad38.png)  |
|:---:|:---:|
