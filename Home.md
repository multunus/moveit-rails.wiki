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
android update sdk --no-ui --filter system-image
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
  - [moveit-rails](https://github.com/multunus/moveit-rails)
  - [moveit-client](https://github.com/multunus/moveit-client)
  - [moveit-shared-client](https://github.com/multunus/moveit-shared-client)

### Steps to setup this repo on your machine:
 A. First, clone all the above repositories.

 B. In moveit-rails repo, moveit-shared-client repo is mounted as a subtree in public directory 
```
$ cd moveit-rails/
$ git rm -r public/
$ git remote add public git@github.com:multunus/moveit-shared-client.git
$ git commit -am "removing local public folder"
$ git subtree add --prefix=public public master
```

 C. In moveit-client, moveit-shared-client is mounted as git subtree in www directory.  
```
$ cd moveit-client/
$ git rm -r www
$ git remote add www git@github.com:multunus/moveit-shared-client.git
$ git commit -am "removing local www folder"
$ git subtree add --prefix=www www master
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

#### CI setup:

For rails server: [wercker](https://app.wercker.com/#applications/556c9c2d5245262c7e047fca)
For Android client: [Circle CI](https://circleci.com/gh/multunus/moveit-client)