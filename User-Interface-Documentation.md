### Package `userInterface` contains: 
* The Android-related classes, like Activity-derived-classes, which control the overall application process like initialisation and control of the components. These Activity-derived-classes handle the applications context, defined in the res-folder of the application (especially the folders res/layout, res/menu, res/values).
* The handlers, which process the users input like the events, generated e.g. by clicking a button, and the corresponding logic to handle the input.
* An lightweight TextView structure, which allows updating the changed sensor-data in runtime
* An File Explorer Activity that shall enable interacting through different recorded data files for the simulation.

#### A brief preview of the structure of the User Interface

| ![ui layers 2](https://user-images.githubusercontent.com/22766714/35863190-3049d3d8-0b4e-11e8-9029-dd957d37039f.png) | 
![ui layers](https://user-images.githubusercontent.com/22766714/35863192-30d6883c-0b4e-11e8-898f-ba7d850542c6.png) |
|:---:|:---:|

As visible on the images above, the UI is kept as simple as possible to provide not only intuitive understandability but also an easily expantable User Interface


#### User Interface handling for different Sensors ####

###### Very simplified pseudo-code
```java
public boolean onNavigationItemSelected(@NonNull MenuItem item) {
        // Handle navigation view item clicks here.
            // CHECK Sensor CASE via Nav-View Id
            if (idOfNavObj == R.id.nav_acc) {
                onClickUI();
            }
            mDrawerLayout.closeDrawer(GravityCompat.START);
            return true;
        }

```
Thus it is easily possible to distinguish which Sensor is selected at the moment
