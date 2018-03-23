# Requirements

Linux Distribution / Windows / Mac with:
* Android SDK with Emulator! (Careful when working on Mac)
* Git
* Dependencies of the Android Project itself

# Run MMA@SSF2.0 on your device #

## SSF 2.0 ##
Source: https://github.com/MrDio/Smartphone-Sensing-Framework

### Run the existing project ###
```bash
git clone https://github.com/MrDio/Smartphone-Sensing-Framework.git
cd  Smartphone-Sensing-Framework/
git checkout MMA@SSF2.0_AndroidStudio_2018
```

### Create your own version of existing project ###

SOURCE: https://help.github.com/articles/fork-a-repo/

#### Fork an example repository
1. On GitHub, navigate to the MrDio/Smartphone-Sensing-Framework repository.
2. In the top-right corner of the page, click Fork.![](https://help.github.com/assets/images/help/repository/fork_button.jpg)

#### Follow the steps you need, e.g. if you want your fork to be up to date ..

3. git clone https://github.com/YOURNAME/Smartphone-Sensing-Framework.git

4. git checkout --track origin/MMA@SSF2.0_AndroidStudio_2018

5. git checkout -b mybranch

#### YOU ARE ACTUALLY DEVELOPING HERE

6. git push --set-upstream origin mybranch

7. "New Pull Request" --> base fork = MrDio/Smartphone-Sensing-Framework ; base = "BRANCH OF GROUP"
		head fork = YOURNAME/Smartphone-Sensing-Framework ; base = mybranch

## Building with Gradle ##

tbd
