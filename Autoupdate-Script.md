# Autoupdate Script

## Warning
**THIS IS CONSIDERED ALPHA AND HAS NOT BEEN WIDELY TESTED YET**

**RUN THIS AT YOUR OWN RISK**

**THE SCRIPT WILL OVERWRITE YOUR LOCAL WING COMMANDER WORKING SOURCE**


## Overview
The following outlines a Linux shell script that I have been using to help automate the update and re-installation of the **Wing Commander** Bot from source on GitHub.

Once I have conducted further testing of this script, I expect to add it to the official releases. For now, it will live here and those of you who want to use it - please feel free - but understand it may have issues (please report them if you find them - or contribute back fixes).

## What it does
The script will perform the following actions:
- Change directory to where the **Wing Commander** GitHub source is expected to be located.
- Perform a **HARD RESET** of your local working copy (source code). This is **DESTRUCTIVE** and any changes made in the local working folders will be lost!
- Pull the latest source from the **master** branch.
- Build and Install the application. This will place the newly built app into your `$GOPATH/bin` folder.
- Checks if an existing instance of **Wing Commander** is already running, and terminates it if found.
- Runs the newly built version of **Wing Commander** using the `-v` parameter to perform a version check. This is informational only.
- Runs the newly built version of **Wing Commander** as a background process.
- Reports on the success or failure of the upgrade attempt.

## Setup
You will need to log into your target machine using SSH. Use your preferred editor (such as `nano`) to create a new file (`wc-update.sh`) in your users home folder (should be the default folder when you login).

Copy the following script into your newly created `wc-update.sh` file and save.

### The Script
```sh
#!/bin/bash

echo "Updating Wing Commander..."
cd ${GOPATH}/src/github.com/BigOokie/skywire-wing-commander
git reset --hard
git pull origin master
go install -v  ./... 2>> /tmp/wingcommander_install_errors.log

echo "Checking for Wing Commander Process..."
cd ${GOPATH}/bin

WCPID=$(pgrep wcbot)

if [ "$WCPID" =  "" ]; then
    echo "Wing Commander does not appear to be running."
else
    echo "Wing Commander process identifed: $WCPID"
    echo "Terminating the process"
    kill  ${WCPID}
fi

echo ""
echo "Check Wing Commander Version."
./wcbot -v

echo "Starting Wing Commander (background)..."
nohup ./wcbot /dev/null 2>&1 & echo $! > wcbot.pid& > /dev/null

echo "Checking Wing Commander started..."
WCPID=$(pgrep wcbot)

if [ "$WCPID" = "" ]; then
    echo "Wing Commander does not appear to be running."
else
    echo "Wing Commander process identified: $WCPID"
    echo "Wing Commander updated and restarted"
fi
```

## Running the script
Use the following command line to run the upgrade script (assuming you are in the same folder as the script):
```sh
sh ./wc-update.sh
```