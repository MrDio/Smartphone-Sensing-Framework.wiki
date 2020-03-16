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


#### YOU ARE ACTUALLY DEVELOPING HERE


4. git push --set-upstream origin mybranch

5. **New Pull Request**: 
   * Open your Forked Repository
   * `Compare & pull request`
   * `Create Pull Request`

---

### Keep in mind:
##### The base fork is: **MrDio/Smartphone-Sensing-Framework** ; base **equals** your branch (groupname@SSF2.x...)
##### The head fork is: **YOURNAME/Smartphone-Sensing-Framework** ; base = mybranch [, does not need to be same as later on base fork but can also be **equals** your branch (groupname@SSF2.x...)]

---

In case you seek for an alternative explanation on [how-to-fork-pull-request](https://reflectoring.io/github-fork-and-pull/)