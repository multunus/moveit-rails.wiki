## Setup Environment on OS X for MoveIt Android Dev
**Install Node**   
`brew install node`

**Install Cordova**   
`npm install -g cordova`

**Install Android SDK**   
`brew install android-sdk`

**Add ANDROID path**   
Depending on which shell you are using, add to .zshrc or .bashrc_profile   
`export ANDROID_HOME=/usr/local/opt/android-sdk`

**Update SDK**   
```
android update sdk --no-ui --filter platform
android update sdk --no-ui --filter system-images
sudo android update sdk --no-ui --filter tool,platform-tool
```


Get list of updates here: `android list sdk`   
Make sure to install HAXM installer from the list. And Install it! [Find DMG and run]   
Find the DMG here:`$ANDROID_HOME/extras/intel/Hardware_Accelerated_Execution_Manager/`

**Make sure you have PG installed**   
`brew update && brew install postgresql`

 - - - 
## Repository Information
 - The application depends on three repositories  
  - [moveit-server](https://github.com/multunus/moveit.git)
  - [moveit-client](https://github.com/multunus/moveit-client)
  - [moveit-www](https://github.com/multunus/moveit-www)

### Steps to setup this repo on your machine:
 A. First, clone all the above repositories.

 B. In moveit-server repo, moveit-www repo is mounted as a subtree in public directory 
```
$ cd moveit/
$ git rm -r public/
$ git remote add public git@github.com:multunus/moveit-www.git
$ git commit -am "removing local public folder"
$ git subtree add —-prefix=public public master
```

 C. In moveit-client, moveit-www is mounted as git subtree in www directory.  
```
$ cd multunus_moveitclient/
$ git rm -r www
$ git remote add www git@github.com:multunus/moveit-www.git
$ git commit -am "removing local www folder"
$ git subtree add —-prefix=www www master
```

For further readings about git subtrees:  
 - http://git-scm.com/book/en/v1/Git-Tools-Subtree-Merging
 - https://lostechies.com/johnteague/2014/04/04/using-git-subtrees-to-split-a-repository/
 

## How to Setup moveit-client
The following section describes how to set this project up:  
 -   `sudo npm install -g cordova` installs cordova globally
 -    Install [android-linux-sdk](https://developer.android.com/sdk/installing/index.html?pkg=tools)
 -    Install [apache-ant](http://www.interior-dsgn.com/apache//ant/binaries/)
 -    Include the following to `.(bash|zsh)rc`:
   - export PATH=$PATH:/path/to/android-sdk/tools:/path/to/android-sdk/platform-tools
   - export PATH=$PATH:/path/to/apache-ant/bin

#### Helpful commands/tips with cordova
 - `cordova run android` to run application in debug mode
 - Run adb as root. This helps with certain devices. A full list of adb commands can be found [here](http://developer.android.com/tools/help/adb.html#commandsummary)

#### How to create production APK

From moveitclient folder run these commands:
```
$ cordova build --release android

$ jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore <PATH TO moveit.jks FILE> ./platforms/android/ant-build/.MainActivity-release-unsigned.apk MOVEIT_KEYS

$ zipalign  -v 4 platforms/android/ant-build/.MainActivity-release-unsigned.apk MoveItv**<VERSION NUMBER>**.apk 
```

[Link to moveit.jks keystore file](https://drive.google.com/open?id=0B2uHEKtggSy0LTFCazB0V1VvOFE&authuser=0): You need to login with your multunus google account to access this file. Login to play store and publish the APK with release notes.

## Feature List

TBD

## Technical Debts
 - There are lot of HTML duplication eg: menu bar is duplicated across pages.  
   - Use a single page app framework to add some structure and remove unnecessary duplication (preferrably: BackboneJs/Exoskeleton + Reactjs )
 - Extract out client side logic for nudge and bump to server. 

## Nice to Haves
 - The above setup of cordova can be done using `yeoman generators`. 
 - Use handy tools like livereload, grunt etc to automate mundane tasks.